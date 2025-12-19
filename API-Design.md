This document defines the REST API for The Hive. It serves as the contract between the frontend and backend.

**Base URL:** `https://thehivedemo.duckdns.org/api/`

**Format:** JSON

**Authentication:** All endpoints require a JWT in the `Authorization` header except registration, login, and token refresh.

---

## 1. Authentication

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/auth/register/` | Create new account |
| POST | `/auth/login/` | Get access and refresh tokens |
| POST | `/auth/refresh/` | Refresh access token |

### Register

**Request:**
```json
{
  "email": "elif@example.com",
  "password": "securepassword123",
  "first_name": "Elif",
  "last_name": "Yılmaz"
}
```

**Response (201):**
```json
{
  "user_id": "uuid",
  "name": "Elif Yılmaz",
  "balance": 3.0,
  "access": "jwt.access.token",
  "refresh": "jwt.refresh.token",
  "user": {
    "id": "uuid",
    "email": "elif@example.com",
    "first_name": "Elif",
    "last_name": "Yılmaz",
    "timebank_balance": 3.0,
    "karma_score": 0
  }
}
```

### Login

**Request:**
```json
{
  "email": "elif@example.com",
  "password": "securepassword123"
}
```

**Response (200):**
```json
{
  "access": "jwt.access.token",
  "refresh": "jwt.refresh.token",
  "user": { ... }
}
```

**Error (423 Locked):** Account locked after 5 failed attempts.

---

## 2. Users

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/users/me/` | Current user profile |
| PATCH | `/users/me/` | Update current user profile |
| GET | `/users/{id}/` | Public profile |
| GET | `/users/{id}/history/` | Transaction history (if public) |
| GET | `/users/{id}/badge-progress/` | Achievement progress (own profile only) |
| GET | `/users/{id}/verified-reviews/` | Reviews received by user |

### Update Profile

**Request:**
```json
{
  "bio": "Freelance designer in Beşiktaş",
  "avatar_url": "data:image/png;base64,...",
  "banner_url": "https://example.com/banner.jpg",
  "video_intro_url": "https://youtube.com/watch?v=...",
  "portfolio_images": ["url1", "url2"],
  "show_history": true,
  "featured_achievement_id": "first-service"
}
```

---

## 3. Services

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/services/` | List active services |
| POST | `/services/` | Create service |
| GET | `/services/{id}/` | Service detail |
| PATCH | `/services/{id}/` | Update service (owner only) |
| DELETE | `/services/{id}/` | Delete service (owner only, no handshakes) |
| POST | `/services/{id}/interest/` | Express interest |
| POST | `/services/{id}/report/` | Report service |
| POST | `/services/{id}/toggle-visibility/` | Hide/show (admin only) |

### Query Parameters

| Parameter | Description |
|-----------|-------------|
| `type` | Filter by Offer or Need |
| `tag` | Filter by single tag ID |
| `tags` | Filter by multiple tag IDs |
| `search` | Text search |
| `lat`, `lng` | User location for distance sorting |
| `distance` | Radius in km (default 10) |
| `sort` | `latest` or `hot` |
| `page`, `page_size` | Pagination |

### Create Service

**Request:**
```json
{
  "title": "Manti Cooking Workshop",
  "description": "Learn traditional Turkish manti from scratch.",
  "type": "Offer",
  "duration": 3.0,
  "location_type": "In-Person",
  "location_area": "Beşiktaş",
  "location_lat": 41.0422,
  "location_lng": 29.0089,
  "max_participants": 2,
  "schedule_type": "Recurrent",
  "schedule_details": "Every Tuesday at 19:00",
  "tags": ["Q8476"]
}
```

**Response (201):**
```json
{
  "id": "uuid",
  "title": "Manti Cooking Workshop",
  "status": "Active",
  "user": { ... },
  "tags": [ ... ],
  "created_at": "2025-12-01T10:00:00Z"
}
```

---

## 4. Tags

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/tags/` | List all tags |
| GET | `/tags/?search=cooking` | Search tags |
| GET | `/wikidata/search/?q=cooking` | Search Wikidata for new tags |

---

## 5. Handshakes

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/handshakes/` | List your handshakes |
| GET | `/handshakes/{id}/` | Handshake detail |
| POST | `/handshakes/{id}/initiate/` | Provider sets details |
| POST | `/handshakes/{id}/approve/` | Receiver approves, triggers escrow |
| POST | `/handshakes/{id}/request-changes/` | Receiver asks for modifications |
| POST | `/handshakes/{id}/decline/` | Receiver declines |
| POST | `/handshakes/{id}/accept/` | Legacy: provider accepts directly |
| POST | `/handshakes/{id}/deny/` | Provider denies |
| POST | `/handshakes/{id}/cancel/` | Provider cancels, refunds hours |
| POST | `/handshakes/{id}/confirm/` | Confirm completion |
| POST | `/handshakes/{id}/report/` | Report issue |

### Initiate Handshake

**Request:**
```json
{
  "exact_location": "Beşiktaş Çarşı, near the ferry",
  "exact_duration": 3.0,
  "scheduled_time": "2025-12-20T19:00:00Z"
}
```

### Confirm Completion

**Request:**
```json
{
  "hours": 3.0
}
```

Hours field is optional. If provided, adjusts the final transfer amount.

### Report Issue

**Request:**
```json
{
  "issue_type": "no_show",
  "description": "Provider did not show up"
}
```

---

## 6. Chat

REST endpoints for chat history. Real-time messaging uses WebSocket.

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/conversations/` | List all conversations |
| GET | `/chats/{handshake_id}/` | Message history |
| POST | `/chats/{handshake_id}/` | Send message (REST fallback) |

### WebSocket

**Private Chat:** `ws://host/ws/chat/{handshake_id}/?token={jwt}`

**Public Lobby:** `ws://host/ws/public-chat/{room_id}/?token={jwt}`

**Send:**
```json
{
  "type": "chat_message",
  "body": "Hello!"
}
```

**Receive:**
```json
{
  "type": "chat_message",
  "message": {
    "id": "uuid",
    "sender_id": "uuid",
    "sender_name": "Elif Yılmaz",
    "body": "Hello!",
    "created_at": "2025-12-15T14:30:00Z"
  }
}
```

---

## 7. Public Chat Rooms

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/chat-rooms/` | List public rooms |
| GET | `/chat-rooms/{id}/` | Room detail |
| GET | `/chat-rooms/{id}/messages/` | Message history |
| POST | `/chat-rooms/{id}/messages/` | Send message (REST fallback) |

---

## 8. Comments

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/services/{id}/comments/` | Comments on a service |
| POST | `/services/{id}/comments/` | Add comment |
| POST | `/comments/{id}/reply/` | Reply to comment |
| DELETE | `/comments/{id}/` | Delete own comment |

### Add Comment

**Request:**
```json
{
  "body": "Is this suitable for beginners?"
}
```

### Verified Review (created via reputation endpoint)

Reviews are created through the reputation submission flow and appear as comments with `is_verified_review: true`.

---

## 9. Reputation

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/reputation/{handshake_id}/` | Submit positive feedback |
| POST | `/negative-reputation/{handshake_id}/` | Submit negative feedback |

### Positive Reputation

**Request:**
```json
{
  "is_punctual": true,
  "is_helpful": true,
  "is_kind": false,
  "comment": "Great experience, learned a lot!"
}
```

### Negative Reputation

**Request:**
```json
{
  "is_late": true,
  "is_unhelpful": false,
  "is_rude": false,
  "comment": "Showed up 30 minutes late"
}
```

---

## 10. Notifications

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/notifications/` | List notifications |
| POST | `/notifications/read-all/` | Mark all as read |
| POST | `/notifications/{id}/read/` | Mark one as read |

---

## 11. Transactions

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/transactions/` | Current user's transaction history |

**Response:**
```json
{
  "results": [
    {
      "id": "uuid",
      "transaction_type": "provision",
      "amount": -3.0,
      "balance_after": 0.5,
      "description": "Hours escrowed for 'Manti Cooking Workshop'",
      "created_at": "2025-12-15T10:00:00Z"
    }
  ]
}
```

---

## 12. Forum

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/forum/categories/` | List categories |
| GET | `/forum/categories/{slug}/` | Category detail with topics |
| GET | `/forum/topics/` | List all topics |
| POST | `/forum/topics/` | Create topic |
| GET | `/forum/topics/{id}/` | Topic with posts |
| POST | `/forum/topics/{id}/posts/` | Add post to topic |
| PATCH | `/forum/topics/{id}/` | Edit topic (author only) |
| DELETE | `/forum/posts/{id}/` | Delete post (author only) |

### Create Topic

**Request:**
```json
{
  "category": "uuid",
  "title": "Best cafés for meetups?",
  "body": "Looking for quiet spots in Kadıköy..."
}
```

---

## 13. Reports

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/services/{id}/report/` | Report a service |
| POST | `/handshakes/{id}/report/` | Report handshake issue |

**Request:**
```json
{
  "issue_type": "inappropriate_content",
  "description": "This looks like commercial advertising"
}
```

Issue types: `no_show`, `inappropriate_content`, `service_issue`, `spam`, `scam`, `harassment`, `other`

---

## 14. Administration

All admin endpoints require `role: admin`.

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/admin/reports/` | Report queue |
| POST | `/admin/reports/{id}/resolve/` | Resolve report |
| POST | `/admin/reports/{id}/dismiss/` | Dismiss report |
| GET | `/admin/users/` | List users |
| POST | `/admin/users/{id}/warn/` | Issue warning |
| POST | `/admin/users/{id}/ban/` | Ban user |
| POST | `/admin/handshakes/{id}/pause/` | Pause disputed handshake |
| POST | `/admin/handshakes/{id}/complete/` | Force complete transfer |
| POST | `/admin/handshakes/{id}/cancel/` | Force cancel and refund |
| GET | `/metrics/` | System metrics |
| GET | `/health/` | Health check |

---

## 15. Error Responses

All errors follow this format:

```json
{
  "detail": "Human readable message",
  "code": "ERROR_CODE"
}
```

Validation errors include field details:

```json
{
  "detail": "Validation failed",
  "code": "VALIDATION_ERROR",
  "field_errors": {
    "email": ["This field is required."],
    "duration": ["Must be greater than 0."]
  }
}
```


