Priority | Issue Title | Dependency
-- | -- | --
P0 | Refactor Architecture to Service Layer | None (Blocker)
P0 | Database Migration (PostGIS + Chat Types) | None (Blocker)
P1 | Context-Aware Public Chat (Lobbies) | Refactoring
P1 | Advanced Search & Wikidata | Database Migration
P1 | Comments & Review System | Database Migration
P2 | User Profile Media & Aggregated Reviews | Comments System
P2 | Community Forum | None
P3 | Gamification & Ranking | Comments System
P3 | Admin & Moderation Tools | Auth System
P4 | E2E Testing & Production Config | All Features



## 1. System Overview
The Hive is a TimeBanking platform facilitating non-commercial service exchange. The final release extends the MVP with geospatial discovery, community-trust features, and a layered architecture to support concurrent communication flows.

**Core Logic:** 1 Hour of Service = 1 TimeBank Credit.
**Architecture:** Django (Backend), React (Frontend), PostgreSQL/PostGIS (Data), Redis (Real-time).

---

## 2. Functional Requirements

### 2.1 Advanced Search & Discovery
The search engine moves beyond simple string matching to semantic and location-based filtering.

* **Geospatial Filtering:** Users can filter services by proximity (e.g., "within 5km") utilizing PostGIS.
* **Semantic Tagging:** Service tags are normalized via the **Wikidata API**. Users selecting "coding" will also match queries for "programming" or "software development."
* **Filters:**
    * Post Type (Offer vs. Request).
    * Provider History (Transaction count/Reputation).
    * Distance (Radius slider).

### 2.2 Context-Aware Communication
Communication is segmented by privacy level and context.

* **Service Lobbies (Public):** Every Service Post includes an embedded public chat room. Users can ask clarifying questions visible to the community before initiating a private transaction.
* **Direct Negotiation (Private):** Initiated via a "Request Service" action. This creates a private DM channel where the **Handshake Protocol** (Agreement $\to$ Escrow $\to$ Completion) occurs.
* **Community Forum:** A dedicated `/forum` route for non-transactional discussions (e.g., "Neighborhood Events," "General Advice"), separating social chatter from service coordination.

### 2.3 Reputation & Social Trust
Trust is established through verification and history, not just user claims.



* **Dual-State Comments:**
    * *State A (Inquiry):* Public questions on active posts.
    * *State B (Review):* Post-transaction feedback locked to the specific receiver/provider pair.
* **Profile Aggregation:**
    * **Review Consolidation:** The User Profile page must query and display all *State B (Review)* comments attached to any Service Post where the user was the provider.
    * **Visibility:** Users viewing a profile can read a chronological feed of feedback that the provider has received across all their past services.
* **Ranking Algorithm:** Posts and comments are sorted by a "Hot" score calculated via:
    $$Score = \frac{(PositiveRep - NegativeRep) + Comments}{(TimeHours + 2)^{1.5}}$$
* **Enhanced Profiles:**
    * **Media:** Support for video introductions and portfolio image galleries.
    * **History Ledger:** Publicly viewable log of past successful exchanges.

---

## 3. Technical Architecture (Refactored)

To resolve early-stage technical debt, the backend adheres to the **Service Layer Pattern**.

### 3.1 Backend Design
* **Views (`views.py`):** Strictly handles HTTP Request parsing, permission checks, and Response formatting.
* **Services (`services/`):** Contains all business logic.
    * `TimeBankService`: Manages credit transfers and escrow locks.
    * `ChatService`: Routes messages to Public Lobbies vs. Private DMs.
    * `SearchService`: Handles Wikidata resolution and PostGIS queries.
    * `ProfileService`: Aggregates comments via `Comment.objects.filter(service__provider=user)` to generate the reputation feed.

### 3.2 Data Model Updates
* **Service Model:** Adds `location (PointField)` for geospatial queries.
* **ChatRoom:** Adds `type` enum (`['public_lobby', 'dm', 'group']`) and `related_service` FK.
* **Comments:** Implements generic foreign keys to attach to both Services and Profiles.

---

## 4. Admin & Moderation
The system includes tools to maintain community safety.

* **User Management:** Admins can ban users (set `is_active=False`) via the Django Admin panel.
* **Content Moderation:** Flagged posts and comments appear in a moderation queue.
* **Trust Safety:** Reports regarding "No-Show" or "Poor Service" are linked to the Transaction ID for dispute resolution.

---

## 5. Quality Assurance & Deployment

### 5.1 Testing Strategy
* **Unit Tests:** Coverage for `TimeBankService` logic (credit math).
* **E2E Integration:** Automated **Playwright/Cypress** suites covering the "Happy Path":
    1.  User posts service.
    2.  User B asks question in Public Lobby.
    3.  User B requests Private Negotiation.
    4.  Handshake $\to$ Exchange $\to$ Review.
    5.  **Verification:** Review appears on Provider's profile page.

### 5.2 Production Configuration
* **Server:** Nginx (Reverse Proxy) $\to$ Daphne (ASGI).
* **Protocol:** HTTPS required for secure WebSocket (WSS) connections.
* **Containerization:** `docker-compose.prod.yml` configured with restart policies and volume persistence for user-uploaded media.