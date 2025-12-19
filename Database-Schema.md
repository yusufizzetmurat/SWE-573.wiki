This document describes the relational database structure powering The Hive platform. The schema runs on PostgreSQL with the PostGIS extension for geospatial queries.

## Table of Contents

1. Users
2. Services
3. Tags
4. Service_Tags
5. Service_Media
6. Handshakes
7. Chat_Messages
8. Chat_Rooms
9. Public_Chat_Messages
10. Reputation_Reps
11. Negative_Reps
12. Comments
13. Notifications
14. Transaction_History
15. Reports
16. Badges
17. User_Badges
18. Forum_Categories
19. Forum_Topics
20. Forum_Posts

---
## 1. `Users` Table

Central table for all user accounts. Extends Django's AbstractUser with TimeBank fields.

| Column Name | Data Type | Constraints / Notes |
| :--- | :--- | :--- |
| **`id`** | `UUID` | **Primary Key.** Auto-generated. |
| `email` | `VARCHAR(254)` | `NOT NULL`, `UNIQUE`. Login identifier. |
| `password` | `VARCHAR(128)` | `NOT NULL`. Django's hashed password field. |
| `first_name` | `VARCHAR(150)` | `NOT NULL`. |
| `last_name` | `VARCHAR(150)` | `NOT NULL`. |
| `bio` | `TEXT` | `NULL`. Profile description. |
| `avatar_url` | `TEXT` | `NULL`. Profile picture (data URL or external URL). |
| `banner_url` | `TEXT` | `NULL`. Profile banner image. |
| `timebank_balance` | `DECIMAL(10, 2)` | `NOT NULL`, `DEFAULT 3.00`. Check: `>= -10.00`. |
| `karma_score` | `INTEGER` | `NOT NULL`, `DEFAULT 0`. |
| `role` | `VARCHAR(20)` | `NOT NULL`, `DEFAULT 'member'`. Values: `member`, `admin`. |
| `featured_achievement_id` | `VARCHAR(200)` | `NULL`. Badge ID displayed on profile. |
| `video_intro_url` | `TEXT` | `NULL`. External video URL (YouTube, Vimeo). |
| `video_intro_file` | `VARCHAR(100)` | `NULL`. Path to uploaded video file. |
| `portfolio_images` | `JSONB` | `NOT NULL`, `DEFAULT []`. Array of image URLs (max 5). |
| `show_history` | `BOOLEAN` | `NOT NULL`, `DEFAULT true`. Public transaction visibility. |
| `failed_login_attempts` | `INTEGER` | `NOT NULL`, `DEFAULT 0`. |
| `locked_until` | `TIMESTAMP` | `NULL`. Account lockout expiry. |
| `is_staff` | `BOOLEAN` | `NOT NULL`, `DEFAULT false`. Django admin access. |
| `is_superuser` | `BOOLEAN` | `NOT NULL`, `DEFAULT false`. |
| `is_active` | `BOOLEAN` | `NOT NULL`, `DEFAULT true`. |
| `last_login` | `TIMESTAMP` | `NULL`. |
| `date_joined` | `TIMESTAMP` | `NOT NULL`, auto-set on creation. |

**Indexes:** `email`, `timebank_balance`

---
## 2. `Services` Table

Stores all service listings (both Offers and Needs).

| Column Name | Data Type | Constraints / Notes |
| :--- | :--- | :--- |
| **`id`** | `UUID` | **Primary Key.** |
| **`user_id`** | `UUID` | **FK** → `Users(id)`. Creator of the listing. |
| `title` | `VARCHAR(200)` | `NOT NULL`. |
| `description` | `TEXT` | `NOT NULL`. |
| `type` | `VARCHAR(10)` | `NOT NULL`. Values: `Offer`, `Need`. |
| `duration` | `DECIMAL(5, 2)` | `NOT NULL`. Hours. Check: `> 0`. |
| `location_type` | `VARCHAR(10)` | `NOT NULL`. Values: `In-Person`, `Online`. |
| `location_area` | `VARCHAR(100)` | `NULL`. General area name (e.g., "Beşiktaş"). |
| `location_lat` | `DECIMAL(9, 6)` | `NULL`. Latitude. |
| `location_lng` | `DECIMAL(9, 6)` | `NULL`. Longitude. |
| `location` | `GEOGRAPHY(POINT, 4326)` | `NULL`. PostGIS point for spatial queries. |
| `status` | `VARCHAR(10)` | `NOT NULL`, `DEFAULT 'Active'`. Values: `Active`, `Completed`, `Cancelled`. |
| `max_participants` | `INTEGER` | `NOT NULL`, `DEFAULT 1`. Check: `> 0`. |
| `schedule_type` | `VARCHAR(10)` | `NOT NULL`. Values: `One-Time`, `Recurrent`. |
| `schedule_details` | `TEXT` | `NULL`. Schedule description or timestamp. |
| `hot_score` | `FLOAT` | `NOT NULL`, `DEFAULT 0.0`. Ranking score for trending. |
| `is_visible` | `BOOLEAN` | `NOT NULL`, `DEFAULT true`. Admin moderation flag. |
| `created_at` | `TIMESTAMP` | `NOT NULL`, auto-set. |
| `updated_at` | `TIMESTAMP` | `NOT NULL`, auto-updated. |

**Indexes:** `(user, status)`, `(type, status)`, `(status, created_at)`, `(status, type, created_at)`, `(location_type, location_area)`, `(status, -hot_score)`, `hot_score`

---
## 3. `Tags` Table

Master list of Wikidata tags used across services.

| Column Name | Data Type | Constraints / Notes |
| :--- | :--- | :--- |
| **`id`** | `VARCHAR(200)` | **Primary Key.** Wikidata ID (e.g., `Q8476`). |
| `name` | `VARCHAR(100)` | `NOT NULL`, `UNIQUE`. Human-readable label. |

**Indexes:** `name`

---
## 4. `Service_Tags` (Join Table)

Links services to their tags. Many-to-many relationship.

| Column Name | Data Type | Constraints / Notes |
| :--- | :--- | :--- |
| **`id`** | `INTEGER` | **Primary Key.** Auto-increment. |
| **`service_id`** | `UUID` | **FK** → `Services(id)`. |
| **`tag_id`** | `VARCHAR(200)` | **FK** → `Tags(id)`. |

**Constraints:** Unique on `(service_id, tag_id)`

---
## 5. `Service_Media` Table

Images and videos attached to service listings.

| Column Name | Data Type | Constraints / Notes |
| :--- | :--- | :--- |
| **`id`** | `UUID` | **Primary Key.** |
| **`service_id`** | `UUID` | **FK** → `Services(id)`. |
| `media_type` | `VARCHAR(10)` | `NOT NULL`, `DEFAULT 'image'`. Values: `image`, `video`. |
| `file_url` | `TEXT` | `NULL`. Data URL or external URL. |
| `file` | `VARCHAR(100)` | `NULL`. Path to uploaded file. |
| `display_order` | `INTEGER` | `NOT NULL`, `DEFAULT 0`. Lower values first. |
| `created_at` | `TIMESTAMP` | `NOT NULL`, auto-set. |

**Indexes:** `(service, display_order)`, `(service, media_type)`

---
## 6. `Handshakes` Table

Core transaction table. Tracks service agreements between users.

| Column Name | Data Type | Constraints / Notes |
| :--- | :--- | :--- |
| **`id`** | `UUID` | **Primary Key.** |
| **`service_id`** | `UUID` | **FK** → `Services(id)`. |
| **`requester_id`** | `UUID` | **FK** → `Users(id)`. User who applied. |
| `status` | `VARCHAR(10)` | `NOT NULL`, `DEFAULT 'pending'`. Values: `pending`, `accepted`, `denied`, `cancelled`, `completed`, `reported`, `paused`. |
| `provisioned_hours` | `DECIMAL(5, 2)` | `NOT NULL`. Escrowed amount. Check: `> 0`. |
| `provider_confirmed_complete` | `BOOLEAN` | `NOT NULL`, `DEFAULT false`. |
| `receiver_confirmed_complete` | `BOOLEAN` | `NOT NULL`, `DEFAULT false`. |
| `exact_location` | `VARCHAR(255)` | `NULL`. Agreed meeting location. |
| `exact_duration` | `DECIMAL(5, 2)` | `NULL`. Agreed duration. |
| `scheduled_time` | `TIMESTAMP` | `NULL`. When service will happen. |
| `provider_initiated` | `BOOLEAN` | `NOT NULL`, `DEFAULT false`. |
| `requester_initiated` | `BOOLEAN` | `NOT NULL`, `DEFAULT false`. |
| `created_at` | `TIMESTAMP` | `NOT NULL`, auto-set. |
| `updated_at` | `TIMESTAMP` | `NOT NULL`, auto-updated. |

**Indexes:** `(service, status)`, `(requester, status)`, `(status, scheduled_time)`

---
## 7. `Chat_Messages` Table

Private messages within a handshake conversation.

| Column Name | Data Type | Constraints / Notes |
| :--- | :--- | :--- |
| **`id`** | `UUID` | **Primary Key.** |
| **`handshake_id`** | `UUID` | **FK** → `Handshakes(id)`. |
| **`sender_id`** | `UUID` | **FK** → `Users(id)`. |
| `body` | `TEXT` | `NOT NULL`. Message content. |
| `created_at` | `TIMESTAMP` | `NOT NULL`, auto-set. |

**Indexes:** `(handshake, created_at)`, `sender`

---
## 8. `Chat_Rooms` Table

Public chat rooms for service lobbies.

| Column Name | Data Type | Constraints / Notes |
| :--- | :--- | :--- |
| **`id`** | `UUID` | **Primary Key.** |
| `name` | `VARCHAR(200)` | `NOT NULL`. |
| `type` | `VARCHAR(10)` | `NOT NULL`, `DEFAULT 'public'`. Values: `public`, `private`. |
| **`related_service_id`** | `UUID` | **FK** → `Services(id)`. `UNIQUE`, `NULL`. One room per service. |
| `created_at` | `TIMESTAMP` | `NOT NULL`, auto-set. |

**Indexes:** `type`, `related_service`

---
## 9. `Public_Chat_Messages` Table

Messages in public chat rooms.

| Column Name | Data Type | Constraints / Notes |
| :--- | :--- | :--- |
| **`id`** | `UUID` | **Primary Key.** |
| **`room_id`** | `UUID` | **FK** → `Chat_Rooms(id)`. |
| **`sender_id`** | `UUID` | **FK** → `Users(id)`. |
| `body` | `TEXT` | `NOT NULL`. |
| `created_at` | `TIMESTAMP` | `NOT NULL`, auto-set. |

**Indexes:** `(room, created_at)`, `sender`

---
## 10. `Reputation_Reps` Table

Positive feedback after completed handshakes.

| Column Name | Data Type | Constraints / Notes |
| :--- | :--- | :--- |
| **`id`** | `UUID` | **Primary Key.** |
| **`handshake_id`** | `UUID` | **FK** → `Handshakes(id)`. |
| **`giver_id`** | `UUID` | **FK** → `Users(id)`. |
| **`receiver_id`** | `UUID` | **FK** → `Users(id)`. |
| `is_punctual` | `BOOLEAN` | `NOT NULL`, `DEFAULT false`. |
| `is_helpful` | `BOOLEAN` | `NOT NULL`, `DEFAULT false`. |
| `is_kind` | `BOOLEAN` | `NOT NULL`, `DEFAULT false`. |
| `comment` | `TEXT` | `NULL`. Optional feedback text. |
| `created_at` | `TIMESTAMP` | `NOT NULL`, auto-set. |

**Constraints:** Unique on `(handshake, giver)`  
**Indexes:** `(receiver, created_at)`, `(giver, created_at)`, `handshake`

---
## 11. `Negative_Reps` Table

Negative feedback for completed handshakes.

| Column Name | Data Type | Constraints / Notes |
| :--- | :--- | :--- |
| **`id`** | `UUID` | **Primary Key.** |
| **`handshake_id`** | `UUID` | **FK** → `Handshakes(id)`. |
| **`giver_id`** | `UUID` | **FK** → `Users(id)`. |
| **`receiver_id`** | `UUID` | **FK** → `Users(id)`. |
| `is_late` | `BOOLEAN` | `NOT NULL`, `DEFAULT false`. Late or no-show. |
| `is_unhelpful` | `BOOLEAN` | `NOT NULL`, `DEFAULT false`. |
| `is_rude` | `BOOLEAN` | `NOT NULL`, `DEFAULT false`. |
| `comment` | `TEXT` | `NULL`. |
| `created_at` | `TIMESTAMP` | `NOT NULL`, auto-set. |

**Constraints:** Unique on `(handshake, giver)`  
**Indexes:** `(receiver, created_at)`, `(giver, created_at)`, `handshake`

---
## 12. `Comments` Table

Comments and reviews on services. Supports single-level threading.

| Column Name | Data Type | Constraints / Notes |
| :--- | :--- | :--- |
| **`id`** | `UUID` | **Primary Key.** |
| **`service_id`** | `UUID` | **FK** → `Services(id)`. |
| **`user_id`** | `UUID` | **FK** → `Users(id)`. |
| **`parent_id`** | `UUID` | **FK** → `Comments(id)`. `NULL` for top-level. |
| `body` | `TEXT` | `NOT NULL`. Max 2000 characters. |
| `is_deleted` | `BOOLEAN` | `NOT NULL`, `DEFAULT false`. Soft delete. |
| `is_verified_review` | `BOOLEAN` | `NOT NULL`, `DEFAULT false`. Post-completion review. |
| **`related_handshake_id`** | `UUID` | **FK** → `Handshakes(id)`. `NULL`. For verified reviews. |
| `created_at` | `TIMESTAMP` | `NOT NULL`, auto-set. |
| `updated_at` | `TIMESTAMP` | `NOT NULL`, auto-updated. |

**Constraints:** Unique on `(related_handshake, user)` where `is_verified_review=true` and `is_deleted=false`  
**Indexes:** `(service, created_at)`, `(user, created_at)`, `parent`, `(service, is_deleted, created_at)`, `related_handshake`, `(service, is_verified_review)`

---
## 13. `Notifications` Table

User notifications for system events.

| Column Name | Data Type | Constraints / Notes |
| :--- | :--- | :--- |
| **`id`** | `UUID` | **Primary Key.** |
| **`user_id`** | `UUID` | **FK** → `Users(id)`. |
| `type` | `VARCHAR(50)` | `NOT NULL`. Notification category. |
| `title` | `VARCHAR(200)` | `NOT NULL`. |
| `message` | `TEXT` | `NOT NULL`. |
| `is_read` | `BOOLEAN` | `NOT NULL`, `DEFAULT false`. |
| **`related_handshake_id`** | `UUID` | **FK** → `Handshakes(id)`. `NULL`. |
| **`related_service_id`** | `UUID` | **FK** → `Services(id)`. `NULL`. |
| `created_at` | `TIMESTAMP` | `NOT NULL`, auto-set. |

**Indexes:** `(user, is_read, created_at)`, `related_handshake`, `related_service`

---
## 14. `Transaction_History` Table

Audit log for all TimeBank balance changes.

| Column Name | Data Type | Constraints / Notes |
| :--- | :--- | :--- |
| **`id`** | `UUID` | **Primary Key.** |
| **`user_id`** | `UUID` | **FK** → `Users(id)`. |
| `transaction_type` | `VARCHAR(20)` | `NOT NULL`. Values: `provision`, `transfer`, `refund`, `adjustment`. |
| `amount` | `DECIMAL(10, 2)` | `NOT NULL`. Positive for credits, negative for debits. |
| `balance_after` | `DECIMAL(10, 2)` | `NOT NULL`. Balance after transaction. |
| **`handshake_id`** | `UUID` | **FK** → `Handshakes(id)`. `NULL`. |
| `description` | `TEXT` | `NOT NULL`. Human-readable explanation. |
| `created_at` | `TIMESTAMP` | `NOT NULL`, auto-set. |

**Indexes:** `(user, created_at)`, `(transaction_type, created_at)`, `(user, transaction_type, created_at)`, `handshake`

---
## 15. `Reports` Table

User-submitted reports for disputes and moderation.

| Column Name | Data Type | Constraints / Notes |
| :--- | :--- | :--- |
| **`id`** | `UUID` | **Primary Key.** |
| **`reporter_id`** | `UUID` | **FK** → `Users(id)`. |
| **`reported_user_id`** | `UUID` | **FK** → `Users(id)`. `NULL`. |
| **`reported_service_id`** | `UUID` | **FK** → `Services(id)`. `NULL`. |
| **`related_handshake_id`** | `UUID` | **FK** → `Handshakes(id)`. `NULL`. |
| `type` | `VARCHAR(25)` | `NOT NULL`. Values: `no_show`, `inappropriate_content`, `service_issue`, `spam`, `scam`, `harassment`, `other`. |
| `status` | `VARCHAR(10)` | `NOT NULL`, `DEFAULT 'pending'`. Values: `pending`, `resolved`, `dismissed`. |
| `description` | `TEXT` | `NOT NULL`. |
| `admin_notes` | `TEXT` | `NULL`. Internal notes. |
| `created_at` | `TIMESTAMP` | `NOT NULL`, auto-set. |
| `resolved_at` | `TIMESTAMP` | `NULL`. |
| **`resolved_by_id`** | `UUID` | **FK** → `Users(id)`. `NULL`. Admin who resolved. |

**Indexes:** `reporter`, `reported_user`, `reported_service`, `related_handshake`, `resolved_by`, `(status, created_at)`

---

## 16. `Badges` Table

Master list of achievement badges.

| Column Name | Data Type | Constraints / Notes |
| :--- | :--- | :--- |
| **`id`** | `VARCHAR(200)` | **Primary Key.** Badge code (e.g., `FIRST_SERVICE`). |
| `name` | `VARCHAR(100)` | `NOT NULL`. Display name. |
| `description` | `TEXT` | Blank allowed. |
| `icon_url` | `VARCHAR(200)` | `NULL`. Badge image URL. |

---

## 17. `User_Badges` (Join Table)

Tracks which users have earned which badges.

| Column Name | Data Type | Constraints / Notes |
| :--- | :--- | :--- |
| **`id`** | `UUID` | **Primary Key.** |
| **`user_id`** | `UUID` | **FK** → `Users(id)`. |
| **`badge_id`** | `VARCHAR(200)` | **FK** → `Badges(id)`. |
| `earned_at` | `TIMESTAMP` | `NOT NULL`, auto-set. |

**Constraints:** Unique on `(user, badge)`  
**Indexes:** `(user, badge)`

---

## 18. `Forum_Categories` Table

Categories for organizing forum discussions.

| Column Name | Data Type | Constraints / Notes |
| :--- | :--- | :--- |
| **`id`** | `UUID` | **Primary Key.** |
| `name` | `VARCHAR(100)` | `NOT NULL`, `UNIQUE`. |
| `description` | `TEXT` | Blank allowed. |
| `slug` | `VARCHAR(100)` | `NOT NULL`, `UNIQUE`. URL-friendly identifier. |
| `icon` | `VARCHAR(50)` | `NOT NULL`, `DEFAULT 'message-square'`. Lucide icon name. |
| `color` | `VARCHAR(20)` | `NOT NULL`, `DEFAULT 'blue'`. Values: `blue`, `green`, `purple`, `amber`, `orange`, `pink`, `red`, `teal`. |
| `display_order` | `INTEGER` | `NOT NULL`, `DEFAULT 0`. Lower values first. |
| `is_active` | `BOOLEAN` | `NOT NULL`, `DEFAULT true`. |
| `created_at` | `TIMESTAMP` | `NOT NULL`, auto-set. |
| `updated_at` | `TIMESTAMP` | `NOT NULL`, auto-updated. |

**Indexes:** `slug`, `(is_active, display_order)`

---

## 19. `Forum_Topics` Table

Discussion threads within forum categories.

| Column Name | Data Type | Constraints / Notes |
| :--- | :--- | :--- |
| **`id`** | `UUID` | **Primary Key.** |
| **`category_id`** | `UUID` | **FK** → `Forum_Categories(id)`. |
| **`author_id`** | `UUID` | **FK** → `Users(id)`. |
| `title` | `VARCHAR(200)` | `NOT NULL`. |
| `body` | `TEXT` | `NOT NULL`. Max 10000 characters. |
| `is_pinned` | `BOOLEAN` | `NOT NULL`, `DEFAULT false`. Sticky at top. |
| `is_locked` | `BOOLEAN` | `NOT NULL`, `DEFAULT false`. No new replies. |
| `view_count` | `INTEGER` | `NOT NULL`, `DEFAULT 0`. |
| `created_at` | `TIMESTAMP` | `NOT NULL`, auto-set. |
| `updated_at` | `TIMESTAMP` | `NOT NULL`, auto-updated. |

**Indexes:** `(category, -is_pinned, -created_at)`, `(author, created_at)`, `(category, is_pinned)`

---

## 20. `Forum_Posts` Table

Replies within forum topics.

| Column Name | Data Type | Constraints / Notes |
| :--- | :--- | :--- |
| **`id`** | `UUID` | **Primary Key.** |
| **`topic_id`** | `UUID` | **FK** → `Forum_Topics(id)`. |
| **`author_id`** | `UUID` | **FK** → `Users(id)`. |
| `body` | `TEXT` | `NOT NULL`. Max 5000 characters. |
| `is_deleted` | `BOOLEAN` | `NOT NULL`, `DEFAULT false`. Soft delete. |
| `created_at` | `TIMESTAMP` | `NOT NULL`, auto-set. |
| `updated_at` | `TIMESTAMP` | `NOT NULL`, auto-updated. |

**Indexes:** `(topic, created_at)`, `(author, created_at)`, `(topic, is_deleted, created_at)`