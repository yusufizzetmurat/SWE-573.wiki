# Software Requirements Specification
## The Hive

**SWE573 Software Development Practice**
**Boğaziçi University, Fall 2025**
**Yusuf İzzet Murat**

---

## 1. Introduction

### 1.1 Purpose

This document defines the functional and non-functional requirements for The Hive. It serves as the reference for design, implementation, and testing.

### 1.2 Scope

The Hive is a web platform for exchanging non-commercial services within a community. The system replaces money with time. One hour of any service equals one TimeBank hour.

Core components:

- User and profile management
- Service map for posting and discovering Offers and Needs
- TimeBank system for managing balances
- Handshake protocol for service negotiation
- Wikidata integration for semantic tagging
- Geospatial discovery with PostGIS
- Public lobbies and private messaging
- Community forum
- Admin panel for moderation

### 1.3 Glossary

| Term | Definition |
|------|------------|
| Offer | A service a user is willing to provide |
| Need | A service a user is requesting |
| Provider | The user delivering a service |
| Receiver | The user receiving a service |
| Handshake | The agreement protocol between provider and receiver |
| TimeBank | The platform's time currency. One hour equals one hour. |
| Escrow | Hours locked when a handshake is accepted, held until completion |
| Public Lobby | A chat room attached to a service for community questions |
| Private DM | Direct message channel for handshake negotiation |
| Hot Score | Ranking formula: (PositiveRep − NegativeRep + Comments) / (Hours + 2)^1.5 |

### 1.4 References

- IEEE Std 830-1998
- SWE573 Course Materials
- Wikidata: https://www.wikidata.org

---

## 2. Overall Description

### 2.1 Product Functions

1. User registration, authentication, profile editing
2. TimeBank balance tracking, escrow, transfers
3. Service creation with location, duration, tags
4. Geospatial search and semantic filtering
5. Public lobbies, private negotiation, forum
6. Reputation through verified reviews, karma, achievements
7. Moderation tools for reports and disputes

### 2.2 User Classes

**Community Member:** Posts services, completes exchanges, builds reputation.

**Administrator:** Reviews reports, resolves disputes, manages content.

### 2.3 Constraints

| ID | Constraint |
|----|------------|
| C01 | Backend built with Django using Service Layer Pattern |
| C02 | PostgreSQL with PostGIS for geospatial queries |
| C03 | Redis for WebSocket messaging and caching |
| C04 | Docker containerization required |
| C05 | Semantic tags from Wikidata API |
| C06 | No exact addresses shown for in-person services |

### 2.4 Assumptions

- Users have modern browsers and stable internet
- Wikidata API remains available
- Users act in good faith
- Community accepts equal time valuation

---

## 3. Functional Requirements

### 3.1 User Management

| ID | Requirement | Priority |
|----|-------------|----------|
| USR01 | User registration with email and password | Must |
| USR02 | JWT authentication with refresh tokens | Must |
| USR03 | Profile editing: bio, avatar, banner | Must |
| USR04 | View other users' public profiles | Must |
| USR05 | Report users or services to admins | Must |
| USR06 | Account lockout after 5 failed logins | Must |
| USR07 | Portfolio images (up to 5) | Should |
| USR08 | Video intro URL | Should |
| USR09 | Featured achievement on profile | Could |
| USR10 | Toggle transaction history visibility | Should |

### 3.2 TimeBank

| ID | Requirement | Priority |
|----|-------------|----------|
| TB01 | New users start with 3 hours | Must |
| TB02 | Users above 10 hours cannot post new Offers | Must |
| TB03 | Users above 10 hours can still receive services | Must |
| TB04 | Posting block lifts when balance drops to 10 or below | Must |
| TB05 | Hours are escrowed when handshake is approved | Must |
| TB06 | Hours transfer when both parties confirm completion | Must |
| TB07 | Hours refund on cancellation | Must |
| TB08 | All transactions logged in history | Must |
| TB09 | Minimum balance of negative 10 hours enforced by database | Must |
| TB10 | Hours adjustable during completion | Should |

### 3.3 Service Management

| ID | Requirement | Priority |
|----|-------------|----------|
| SRV01 | Post Offer services | Must |
| SRV02 | Post Need services | Must |
| SRV03 | Required fields: title, description, duration, location type | Must |
| SRV04 | Wikidata semantic tags | Must |
| SRV05 | Browse and search active services | Must |
| SRV06 | Generalized location on map, no exact addresses | Must |
| SRV07 | One-Time or Recurrent schedule types | Must |
| SRV08 | Max participants setting | Must |
| SRV09 | Filter by type, tags, location, distance | Must |
| SRV10 | Interactive map with pins | Should |
| SRV11 | Limit of 50 pending requests per service | Must |
| SRV12 | Attached images | Could |

### 3.4 Search and Discovery

| ID | Requirement | Priority |
|----|-------------|----------|
| SRC01 | Geospatial filtering by distance using PostGIS | Must |
| SRC02 | Semantic tagging via Wikidata | Must |
| SRC03 | Filter by Offer or Need | Must |
| SRC04 | Distance radius slider | Should |
| SRC05 | Text search across title, description, tags | Must |
| SRC06 | Strategy Pattern for filter composition | Should |
| SRC07 | Tag caching to reduce API calls | Should |

### 3.5 Handshake Protocol

| ID | Requirement | Priority |
|----|-------------|----------|
| NEG01 | Express interest creates a handshake | Must |
| NEG02 | Provider sees all interested users | Must |
| NEG03 | Private chat activates on interest | Must |
| NEG04 | Provider initiates with location, duration, time | Must |
| NEG05 | Receiver can approve, request changes, or decline | Must |
| NEG06 | Both confirm completion for transfer | Must |
| NEG07 | Provider can cancel, triggering refund | Must |
| NEG08 | Schedule conflict detection | Should |
| NEG09 | Report issues like no-show | Must |
| NEG10 | Reported handshakes pause for admin review | Must |

### 3.6 Communication

| ID | Requirement | Priority |
|----|-------------|----------|
| COM01 | Private DM per handshake | Must |
| COM02 | Public chat lobbies on services | Should |
| COM03 | ChatRoom model with type field | Should |
| COM04 | WebSocket messaging via Django Channels | Must |
| COM05 | Messages saved to database | Must |
| COM06 | HTML sanitization | Must |
| COM07 | 5000 character limit | Should |
| COM08 | Separate forum for general discussion | Should |

### 3.7 Comments and Reviews

| ID | Requirement | Priority |
|----|-------------|----------|
| CMT01 | Comments attached to services | Must |
| CMT02 | Single level threading | Should |
| CMT03 | Two states: inquiry (public) and review (post-transaction) | Must |
| CMT04 | Reviews linked to completed handshake | Must |
| CMT05 | Only participants can leave verified reviews | Must |
| CMT06 | Soft delete for moderation | Should |

### 3.8 Reputation

| ID | Requirement | Priority |
|----|-------------|----------|
| REP01 | Feedback available after completion | Must |
| REP02 | Categorical traits, not star ratings | Must |
| REP03 | Positive traits: Punctual, Helpful, Kind | Must |
| REP04 | Negative traits: Late, Unhelpful, Rude (internal) | Should |
| REP05 | Trait counts shown on profile | Must |
| REP06 | Profile aggregates all verified reviews | Must |
| REP07 | Public profile shows only positive reputation | Must |

### 3.9 Gamification

| ID | Requirement | Priority |
|----|-------------|----------|
| GAM01 | Karma score | Should |
| GAM02 | Badges for milestones | Should |
| GAM03 | Achievement progress visible to user | Should |
| GAM04 | Hidden achievements | Could |
| GAM05 | Hot score ranking algorithm | Should |
| GAM06 | Sort services by hot score | Should |

### 3.10 Administration

| ID | Requirement | Priority |
|----|-------------|----------|
| ADM01 | Admin panel restricted to admin role | Must |
| ADM02 | Report queue | Must |
| ADM03 | Resolve or dismiss reports | Must |
| ADM04 | Hide or show services | Must |
| ADM05 | Pause disputed handshakes | Must |
| ADM06 | Complete or cancel paused transfers | Must |
| ADM07 | Ban users | Must |
| ADM08 | Notifications to affected users | Must |
| ADM09 | Reports linked to transaction ID | Should |

### 3.11 Forum

| ID | Requirement | Priority |
|----|-------------|----------|
| FRM01 | Forum section | Should |
| FRM02 | Categories | Should |
| FRM03 | Create topics | Should |
| FRM04 | Post replies | Should |
| FRM05 | Pin topics | Could |
| FRM06 | Lock topics | Could |

### 3.12 Notifications

| ID | Requirement | Priority |
|----|-------------|----------|
| NOT01 | Notification center | Must |
| NOT02 | Notifications for messages, interest, status changes, cancellations, completions, feedback, admin actions | Must |
| NOT03 | Bell icon with unread count | Must |
| NOT04 | Dropdown with recent notifications | Must |
| NOT05 | Click to navigate to context | Should |
| NOT06 | Read and unread states | Must |

---

## 4. Non-Functional Requirements

### 4.1 Privacy

| ID | Requirement | Priority |
|----|-------------|----------|
| PRV01 | No exact locations for in-person services | Must |
| PRV02 | Email not publicly visible | Must |
| PRV03 | User controls transaction history visibility | Should |

### 4.2 Security

| ID | Requirement | Priority |
|----|-------------|----------|
| SEC01 | Hashed passwords | Must |
| SEC02 | HTTPS in production | Must |
| SEC03 | SQL injection protection via ORM | Must |
| SEC04 | XSS protection | Must |
| SEC05 | CSRF protection | Must |
| SEC06 | Rate limiting | Must |
| SEC07 | Admin panel restricted | Must |
| SEC08 | JWT with refresh rotation | Must |
| SEC09 | Account lockout | Must |
| SEC10 | Chat message sanitization | Must |

### 4.3 Performance

| ID | Requirement | Priority |
|----|-------------|----------|
| PER01 | API response under 500ms | Should |
| PER02 | WebSocket latency under 100ms | Should |
| PER03 | Indexed queries for tags and location | Should |
| PER04 | Redis caching | Should |

### 4.4 Architecture

| ID | Requirement | Priority |
|----|-------------|----------|
| ARC01 | Service Layer Pattern | Must |
| ARC02 | HandshakeService for transaction logic | Must |
| ARC03 | SearchEngine with Strategy Pattern | Should |
| ARC04 | Abstracted cache utilities | Should |

### 4.5 Deployment

| ID | Requirement | Priority |
|----|-------------|----------|
| DEP01 | Docker containerization | Must |
| DEP02 | Docker Compose for local dev | Must |
| DEP03 | Production compose with Nginx and Daphne | Should |
| DEP04 | Health check endpoint | Should |
| DEP05 | Volume persistence for uploads | Should |

### 4.6 Testing

| ID | Requirement | Priority |
|----|-------------|----------|
| TST01 | Unit tests for business logic | Must |
| TST02 | Integration tests for API | Must |
| TST03 | Frontend component tests | Should |
| TST04 | E2E tests for full user journey | Must |

---

## 5. External Interfaces

| ID | Requirement | Priority |
|----|-------------|----------|
| IF01 | Wikidata API for tag search | Must |
| IF02 | Tag caching | Should |
| IF03 | Leaflet maps with CartoDB tiles | Must |
| IF04 | PostGIS for geospatial queries | Must |

---

## 6. Summary

| Category | Count |
|----------|-------|
| User Management | 10 |
| TimeBank | 10 |
| Service Management | 12 |
| Search | 7 |
| Handshake | 10 |
| Communication | 8 |
| Comments | 6 |
| Reputation | 7 |
| Gamification | 6 |
| Administration | 9 |
| Forum | 6 |
| Notifications | 6 |
| Non-Functional | 27 |
| External Interfaces | 4 |
| **Total** | **128** |

---

## Appendix A: Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React 18, TypeScript, Vite, TailwindCSS, Radix UI |
| Backend | Django 5.2, Django REST Framework, Django Channels |
| Database | PostgreSQL 15 with PostGIS |
| Cache | Redis 7 |
| Maps | Leaflet, CartoDB |
| Auth | Simple JWT |
| Server | Nginx, Daphne |
| Containers | Docker, Docker Compose |
| Testing | pytest, Vitest, Playwright |

---

## Appendix B: Key Data Entities

| Entity | Description |
|--------|-------------|
| User | Account with balance, karma, role, profile media |
| Service | Offer or Need with location, duration, tags, hot score |
| Handshake | Agreement between users with status and confirmation flags |
| ChatMessage | Private message within a handshake |
| ChatRoom | Public lobby with type and related service |
| Comment | Attached to service, can be inquiry or verified review |
| ReputationRep | Positive feedback with trait flags |
| NegativeRep | Internal negative feedback |
| TransactionHistory | Audit log of all balance changes |
| Report | User or service report with status |
| ForumCategory | Forum organization |
| ForumTopic | Discussion thread |
| ForumPost | Reply within a topic |

---

## Appendix C: Mockups

Figma Storyboards: https://run-fifth-89781545.figma.site/

Figma Mockups: https://notion-chunk-32286748.figma.site