# The Hive: Database Schema

This document outlines the relational database schema for The Hive platform, designed for MySQL/PostgreSQL. The schema is normalized to ensure data integrity and query efficiency.

---

## Table of Contents

1.  [Users](#1-users-table)
2.  [Services](#2-services-table)
3.  [Tags](#3-tags-table)
4.  [Service_Tags (Join Table)](#4-service_tags-join-table)
5.  [Handshakes](#5-handshakes-table)
6.  [Chat_Messages](#6-chat_messages-table)
7.  [Reputation_Reps](#7-reputation_reps-table)
8.  [Badges](#8-badges-table)
9.  [User_Badges (Join Table)](#9-user_badges-join-table)

---

## 1. `Users` Table

This is the central table for storing all user information.

| Column Name | Data Type | Constraints / Notes |
| :--- | :--- | :--- |
| **`id`** | `UUID` | **Primary Key.** A unique identifier for the user. |
| `name` | `VARCHAR(255)`| `NOT NULL`. The user's public display name. |
| `email` | `VARCHAR(255)`| `NOT NULL`, `UNIQUE`. Used for login. |
| `password_hash` | `VARCHAR(255)`| `NOT NULL`. Stored as a secure hash (e.g., bcrypt). |
| `bio` | `TEXT` | `NULL`. The user's profile biography. |
| `avatar_url` | `VARCHAR(255)`| `NULL`. A link to their profile picture. |
| `banner_url` | `VARCHAR(255)`| `NULL`. A link to their profile banner. |
| `timebank_balance`| `DECIMAL(10, 2)`| `NOT NULL`, `DEFAULT 1.00`. (Using DECIMAL avoids float errors). |
| `karma_score` | `INTEGER` | `NOT NULL`, `DEFAULT 0`. |
| `role` | `ENUM('member', 'admin')`| `NOT NULL`, `DEFAULT 'member'`. For admin panel access. |
| `created_at` | `TIMESTAMP` | `NOT NULL`, `DEFAULT CURRENT_TIMESTAMP`. |

---

## 2. `Services` Table

This table stores all the "Offers" and "Needs" created by users.

| Column Name | Data Type | Constraints / Notes |
| :--- | :--- | :--- |
| **`id`** | `UUID` | **Primary Key.** A unique identifier for the service post. |
| **`user_id`** | `UUID` | **Foreign Key** `REFERENCES Users(id)`. The user who created this post. |
| `title` | `VARCHAR(255)`| `NOT NULL`. |
| `description` | `TEXT` | `NOT NULL`. |
| `type` | `ENUM('Offer', 'Need')` | `NOT NULL`. Specifies if this is a "Give" or a "Take". |
| `duration` | `DECIMAL(5, 2)` | `NOT NULL`. The number of hours (e.g., 1.5 for 90 mins). |
| `location_type` | `ENUM('In-Person', 'Online')`| `NOT NULL`. |
| `status` | `ENUM('Active', 'Completed', 'Cancelled')`| `NOT NULL`, `DEFAULT 'Active'`. |
| `max_participants`| `INTEGER` | `NOT NULL`, `DEFAULT 1`. |
| `schedule_type` | `ENUM('One-Time', 'Recurrent')`| `NOT NULL`. |
| `schedule_details`| `VARCHAR(255)`| `NULL`. Stores "Every Mon at 19:00" or an ISO 8601 timestamp. |
| `created_at` | `TIMESTAMP` | `NOT NULL`, `DEFAULT CURRENT_TIMESTAMP`. |

---

## 3. `Tags` Table

This table stores a master list of all (Wikidata) tags ever used.

| Column Name | Data Type | Constraints / Notes |
| :--- | :--- | :--- |
| **`id`** | `VARCHAR(255)`| **Primary Key.** The Wikidata ID (e.g., "Q8476"). |
| `name` | `VARCHAR(255)`| `NOT NULL`, `UNIQUE`. The human-readable name (e.g., "Cooking"). |

---

## 4. `Service_Tags` (Join Table)

This "many-to-many" table links services to their tags.

| Column Name | Data Type | Constraints / Notes |
| :--- | :--- | :--- |
| **`service_id`** | `UUID` | **Foreign Key** `REFERENCES Services(id)`. |
| **`tag_id`** | `VARCHAR(255)`| **Foreign Key** `REFERENCES Tags(id)`. |
| **(Composite Key)**| `(service_id, tag_id)` | **Primary Key.** Prevents duplicate tags on a service. |

---

## 5. `Handshakes` Table

This is the core "transaction" table. It links a `Service` to a "requester" (the user applying for it) and tracks the status of the agreement from `pending` to `completed`.

| Column Name | Data Type | Constraints / Notes |
| :--- | :--- | :--- |
| **`id`** | `UUID` | **Primary Key.** A unique identifier for the agreement. |
| **`service_id`** | `UUID` | **Foreign Key** `REFERENCES Services(id)`. The service post. |
| **`requester_id`** | `UUID` | **Foreign Key** `REFERENCES Users(id)`. The user who applied for the service. |
| `status` | `ENUM(...)` | `NOT NULL`. (`pending`, `accepted`, `denied`, `cancelled`, `completed`, `reported`) |
| `provisioned_hours`| `DECIMAL(5, 2)`| `NOT NULL`. The "escrowed" hour amount, copied from the service. |
| `provider_confirmed_complete`| `BOOLEAN` | `NOT NULL`, `DEFAULT false`. |
| `receiver_confirmed_complete`| `BOOLEAN` | `NOT NULL`, `DEFAULT false`. |
| `created_at` | `TIMESTAMP` | `NOT NULL`, `DEFAULT CURRENT_TIMESTAMP`. |
| `updated_at` | `TIMESTAMP` | `NOT NULL`, `DEFAULT CURRENT_TIMESTAMP` (on update). |

---

## 6. `Chat_Messages` Table

This table stores all chat messages, linking them to a specific `Handshake`.

| Column Name | Data Type | Constraints / Notes |
| :--- | :--- | :--- |
| **`id`** | `UUID` | **Primary Key.** |
| **`handshake_id`**| `UUID` | **Foreign Key** `REFERENCES Handshakes(id)`. The conversation this belongs to. |
| **`sender_id`** | `UUID` | **Foreign Key** `REFERENCES Users(id)`. The user who sent the message. |
| `body` | `TEXT` | `NOT NULL`. The content of the message. |
| `created_at` | `TIMESTAMP` | `NOT NULL`, `DEFAULT CURRENT_TIMESTAMP`. |

---

## 7. `Reputation_Reps` Table

This table stores the "Positive Reps" given after a completed handshake.

| Column Name | Data Type | Constraints / Notes |
| :--- | :--- | :--- |
| **`id`** | `UUID` | **Primary Key.** |
| **`handshake_id`**| `UUID` | **Foreign Key** `REFERENCES Handshakes(id)`. The completed service. |
| **`giver_id`** | `UUID` | **Foreign Key** `REFERENCES Users(id)`. The user giving the rep. |
| **`receiver_id`** | `UUID` | **Foreign Key** `REFERENCES Users(id)`. The user receiving the rep. |
| `is_punctual` | `BOOLEAN` | `NOT NULL`, `DEFAULT false`. |
| `is_helpful` | `BOOLEAN` | `NOT NULL`, `DEFAULT false`. |
| `is_kind` | `BOOLEAN` | `NOT NULL`, `DEFAULT false`. |
| `created_at` | `TIMESTAMP` | `NOT NULL`, `DEFAULT CURRENT_TIMESTAMP`. |

---

## 8. `Badges` Table

This table stores the master list of all achievable badges.

| Column Name | Data Type | Constraints / Notes |
| :--- | :--- | :--- |
| **`id`** | `VARCHAR(50)` | **Primary Key.** A short code (e.g., "FIRST_SERVICE"). |
| `name` | `VARCHAR(255)`| `NOT NULL`. The display name (e.g., "Service Pioneer"). |
| `description` | `TEXT` | `NOT NULL`. (e.g., "Completed your first service."). |
| `icon_url` | `VARCHAR(255)`| `NOT NULL`. A link to the badge image. |

---

## 9. `User_Badges` (Join Table)

This "many-to-many" table links users to the badges they have earned.

| Column Name | Data Type | Constraints / Notes |
| :--- | :--- | :--- |
| **`id`** | `UUID` | **Primary Key.** |
| **`user_id`** | `UUID` | **Foreign Key** `REFERENCES Users(id)`. |
| **`badge_id`** | `VARCHAR(50)`| **Foreign Key** `REFERENCES Badges(id)`. |
| `earned_at` | `TIMESTAMP` | `NOT NULL`, `DEFAULT CURRENT_TIMESTAMP`. |
| **(Composite Key)**| `(user_id, badge_id)` | `UNIQUE`. Prevents a user from earning the same badge twice. |