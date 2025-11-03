-----
## 1\. Introduction

This document defines the RESTful API for The Hive platform. The API serves as the contract between the frontend web application and the backend server.

  * **Base URL:** `/api`
  * **Format:** All data is sent and received as JSON.
  * **Authentication:** All endpoints, except for `POST /api/auth/register` and `POST /api/auth/login`, require a valid JSON Web Token (JWT) to be sent in the `Authorization` header.

-----

## 2\. Authentication

Endpoints for user registration and login.

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/auth/register` | Creates a new user account. |
| `POST` | `/auth/login` | Logs a user in and returns an access token. |

### Example: `POST /auth/register`

**Request Body:**

```json
{
  "name": "Elif",
  "email": "elif@example.com",
  "password": "a_strong_password_123",
  "location_general": "Besiktas"
}
```

**Response Body (201 Created):**

```json
{
  "user_id": "uuid-1234-abcd-5678",
  "name": "Elif",
  "balance": 1.0,
  "token": "your.jwt.access.token"
}
```

-----

## 3\. Users

Endpoints for managing and viewing user profiles.

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/users/me` | Gets the complete profile for the *currently logged-in* user. |
| `PUT` | `/users/me` | Updates the profile for the *currently logged-in* user (bio, banner, etc.). |
| `GET` | `/users/{id}` | Gets the public profile for a *specific* user. |

-----

## 4\. Services

Endpoints for creating, viewing, and managing "Offers" and "Needs".

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/services` | Gets a list of all active "Offers" and "Needs". Can be filtered with query parameters (e.g., `?type=offer`, `?tag=cooking`). |
| `POST` | `/services` | Creates a new "Offer" or "Need". |
| `GET` | `/services/{id}` | Gets the detailed information for a single service. |
| `PUT` | `/services/{id}` | Updates a service (Provider only). |
| `DELETE` | `/services/{id}` | Deletes a service (Provider only). |

### Example: `POST /services`

**Request Body:**

```json
{
  "title": "Manti Cooking Lesson",
  "description": "Learn to make traditional Turkish manti.",
  "type": "Offer",
  "duration": 3,
  "location_type": "In-Person",
  "max_participants": 2,
  "schedule": {
    "type": "Recurrent",
    "details": "Every Tuesday at 19:00"
  },
  "tags": ["cooking", "food", "lesson"]
}
```

**Response Body (201 Created):**

```json
{
  "service_id": "uuid-abcd-5678-efgh",
  "title": "Manti Cooking Lesson",
  "status": "active"
}
```

-----

## 5\. Handshakes & Chat

Endpoints for managing the service negotiation, agreement, and communication process.

### Handshakes

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/services/{id}/interest` | Expresses interest in a service. Initiates the chat and creates a "Handshake" in a "pending" state. |
| `GET` | `/handshakes` | Gets a list of all *your* handshakes (pending, confirmed, completed). |
| `POST` | `/handshakes/{id}/accept` | **(Provider only)** Accepts the handshake. Triggers the TimeBank escrow. |
| `POST` | `/handshakes/{id}/deny` | **(Provider only)** Denies the handshake request. |
| `POST` | `/handshakes/{id}/cancel` | **(Provider only)** Cancels an *already accepted* handshake. |
| `POST` | `/handshakes/{id}/confirm` | **(Both Users)** Confirms the service is complete. The API waits for both users to call this before releasing the escrowed hours. |
| `POST` | `/handshakes/{id}/report` | **(Both Users)** Reports an issue (e.g., "no-show") instead of confirming. This flags the handshake for admin review. |

### Chat

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/chats` | Gets a list of all your chat conversations. |
| `GET` | `/chats/{handshake_id}` | Gets the full message history for a specific chat/handshake. |
| `POST` | `/chats/{handshake_id}` | Sends a new chat message. (Note: A WebSocket is preferred for real-time, but this is the RESTful endpoint). |

-----

## 6\. Notifications & Reputation

Endpoints for the notification system and the positive reputation model.

### Notifications

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/notifications` | Gets all notifications for the logged-in user (for the bell icon). |
| `POST` | `/notifications/read` | Marks all notifications as "read". |

### Reputation

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/reputation/{handshake_id}` | Submits "Positive Reps" for the *other* user after a completed service. |

#### Example: `POST /reputation/{handshake_id}`

**Request Body:**

```json
{
  "punctual": true,
  "helpful": false,
  "kindness": true
}
```

**Response Body (200 OK):**

```json
{
  "status": "success",
  "message": "Reputation submitted."
}
```

-----

## 7\. Administration

Endpoints for the moderation panel. These endpoints must be protected and accessible only by users with an "Admin" role.

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/admin/reports` | Gets the queue of all pending reports (no-shows, content flags). |
| `POST` | `/admin/reports/{report_id}/resolve` | Resolves a report (e.g., confirms a no-show, hides a post, cancels/completes a transfer). |
| `POST` | `/admin/users/{id}/warn` | Issues a formal warning to a user. |
| `POST` | `/admin/users/{id}/ban` | Suspends or bans a user account. |
| `POST` | `/admin/users/{id}/adjust-karma` | Manually adjusts a user's Karma score (e.g., for a confirmed no-show). |