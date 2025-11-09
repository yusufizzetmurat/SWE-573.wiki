## 1. Introduction

### 1.1 Purpose

This Software Requirements Specification (SRS) document defines the complete functional and non-functional requirements for "The Hive," a community-oriented service exchange platform. 
The purpose of this document is to provide a unified source of truth for all stakeholders and it will serve as the guiding document for the design, implementation, and verification (testing) of the system, ensuring that the final product meets all specified constraints and objectives.

### 1.2 Scope

This project, "The Hive," is a web-based, open-source platform designed to facilitate the exchange of non-commercial, unordinary services within a community. It is a virtual public space built on a culture of mutual support.

The system's core philosophy is to value all contributions equally. To achieve this, it will replace monetary currency with a "TimeBank" system, where one hour of any service equals one TimeBank hour.

The core components to be built include:

- A **User and Profile Management** system with a focus on building trust.
    
- A **Service Map** for posting and discovering "Gives" and "Takes," using generalized locations for safety.
    
- A **TimeBank Economic System** to manage user balances, credit new users, and enforce reciprocity.
    
- A **Service Negotiation ("Handshake") Protocol** to allow providers to manage and accept service requests and direct messaging.
    
- A **Semantic Tagging** system, which must integrate with **Wikidata**, for categorizing services.
    
- A **Community Forum** for discussion and collaboration.
    
- An **Admin Panel** for community oversight, moderation, and dispute resolution.
    

### 1.3 Definitions, Acronyms, and Abbreviations (Glossary)

This subsection provides the definitions of terms, acronyms, and abbreviations used throughout this document.

| Term          | Definition                                                                                                                |
| ------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Admin**     | A privileged user with access to the Admin Panel, responsible for moderation and system oversight.                        |
| **GDPR**      | General Data Protection Regulation. A legal constraint on data privacy and handling.                                      |
| **Handshake** | The protocol of agreement for a service. A Provider "accepts" a Receiver's interest, confirming the exchange.             |
| **Give**      | A service posted by a user (Provider) that they are willing to give to the community.                                     |
| **Take**      | A service posted by a user (Receiver) that they are requesting from the community.                                        |
| **Provider**  | A user who is offering a service.                                                                                         |
| **Receiver**  | A user who is receiving a service.                                                                                        |
| **The Hive**  | The official name of the platform being specified in this document.                                                       |
| **TimeBank**  | The platform's internal currency. 1 TimeBank Hour = 1 hour of any service.                                                |
| **Wikidata**  | A collaboratively edited knowledge base hosted by the Wikimedia Foundation. A mandatory integration for semantic tagging. |
### 1.4 References

- IEEE Std 830-1998, _Recommended Practice for Software Requirements Specifications_.
    
- SWE573 Course Notes and Instructor clarifications.
    
- Wikidata Knowledge Base: [https://www.wikidata.org](https://www.wikidata.org/)
    
- Inspirational Platforms: Zumbara, Zaman Kumbarası.
    

## 2. Overall Description

### 2.1 Product Functions

The system will provide the following high-level functions:

1. **User Registration & Profile Management:** Allow users to create and manage secure, trust-building profiles.
    
2. **TimeBank Management:** Automatically manage user TimeBank balances, including initial deposits, transfers upon service completion, and enforcement of economic rules (e.g., the 10-hour cap).
    
3. **Service Publication:** Allow users to post "Gives" and "Takes" with details like duration, location type (online/in-person), and availability.
    
4. **Service Discovery & Search:** Allow users to search and filter services using semantic tags from Wikidata.
    
5. **Service Negotiation:** Facilitate the "handshake" protocol, allowing providers to accept or deny requests.
    
6. **Community Moderation:** Provide an Admin Panel for handling reports, issuing warnings, and managing content.
    
7. **Community Discussion:** Host forums for users to engage in community-building conversations.
    

### 2.3 User Characteristics (Personas)

The system will have two primary types of users: **Community Members** and **Administrators**. The following personas are defined to guide development and solidify requirements, as per the course guidelines.

#### Persona 1: Elif (Community Member)

- **Bio:** Elif is a 28-year-old freelance graphic designer living in a moderately-sized apartment complex. She works from home and often feels disconnected from her local community. She is skilled in digital arts but also loves to cook traditional recipes. She is cautious about privacy and online safety.
    
- **Goals & Needs:**
    
    - Wants to meet neighbors and feel more connected.
        
    - Wants help with a practical task: her new 3-D printer is not setting up correctly.
        
    - Wants to share her skills in a way that isn't commercial. She'd love to teach a small "Introduction to Logo Design" workshop or simply share her "famous" family recipe for _manti_ (Turkish dumplings).
        
    - **Expected Behavior:** Elif registers and receives her 1 free hour. She is hesitant to post a "Need" first. Instead, she posts an "Offer": "Cooking a favorite family dish (manti)," with a duration of 3 hours, for 2 people. She tags it with `cooking` (from Wikidata). She gets two requests and "handshakes" with both. After the service, her balance becomes `1 + 3 = 4` hours. Now feeling more comfortable, she posts a "Wants": "Help with setting up and learning 3-D printing" for 1 hour.
        

#### Persona 2: Mehmet (Community Member / Future Moderator)

- **Bio:** Mehmet is a 65-year-old retired high school teacher. He has lived in the same neighborhood for 40 years and is a well-known community figure. He has plenty of free time and a strong sense of civic duty. He is patient, fair, and technically competent.
    
- **Goals & Needs:**
    
    - Wants to remain active and contribute his life experience.
        
    - He can "Offer" services like "Reading stories with children" or "Mentoring on public speaking."
        
    - He is very concerned with community safety and fairness, ensuring that no one is exploited.
        
    - **Expected Behavior:** Mehmet joins and actively uses the platform, both offering and receiving services. He sees a post that seems like a commercial advertisement, which violates the community guidelines. He uses the "Report" function to flag the post. Because of his active and fair participation, the community (or initial admin) eventually grants him **Administrator** privileges. As an Admin, he logs into the Admin Panel, reviews the report, agrees it's a violation, and "hides" the post, sending a formal warning to the user who posted it.
    
#### Persona 3: Cem (Community Member)

- **Bio:** Cem is a 21-year-old university student studying sociology. He's an introvert and finds it difficult to meet new people. He just moved into a new flat and is curious about his neighborhood's history. His main hobby is chess, but he has no one to play with.
    
- **Goals & Needs:**
    
    - He wants to find people with shared niche interests (chess, local history).
        
    - He feels his own knowledge is "academic" and isn't sure how it could be a "service."
        
    - His immediate **"Need"** is to find a **"Chess Partner"** for a casual game. This isn't "work" for the provider; it's a shared, enjoyable activity.
        
    - His **"Offer"** is related to his studies: he can **"Help with genealogical research (family trees)"** for people who want to know more about their local family history.
        
- **Expected Behavior:**
    
     Cem signs up after seeing a poster at his university library. He receives his **1 free hour**.
     He is hesitant to post first. He browses the "Offers" but doesn't see anything he needs immediately.  He decides to post a "Need": **"Looking for a casual chess partner (any skill level)"** for 1 hour, tagged `games`, `strategy`, `companionship`. Mehmet (Persona 2), who also enjoys chess, sees the post and "handshakes." They meet at a local park, play a game, and have a good conversation. Cem's balance becomes **0 hours**. The transaction was successful, and he enjoyed the interaction. Feeling more confident, he decides to post an "Offer" based on his skills: **"Introduction to local genealogical research,"** for 1 hour, tagged `history`, `research`, `storytelling`. Elif (Persona 1), who is curious about her family's past, accepts the offer. Cem spends an hour showing her how to use online archives. Cem's balance is now **1 hour**. He has successfully exchanged a "service" that is purely knowledge-based and aligns with the platform's "unordinary" and "community-oriented" goals.
### 2.4 Constraints

- **C-01 (Technical Stack):** The backend system **must** be built using either Java (Spring Boot) or Python (Django).
    
- **C-02 (Database):** The database **must** be a relational database, specifically MySQL or PostgreSQL.
    
- **C-03 (Deployment):** The entire application **must** be containerized using Docker and be deployable.
    
- **C-04 (Semantic Tags):** The semantic tagging feature **must** integrate with and use tags from the **Wikidata**knowledge base.
    
- **C-05 (Legal):** The system **must** be **GDPR compliant**, especially regarding user data handling, privacy, and the right to be forgotten.
    
- **C-06 (Privacy):** For in-person services, the system **must not** display pinpoint or exact user locations on the map.

### 2.5 Assumptions and Dependencies

- **A-01:** Users have stable internet access and a modern web browser.
    
- **A-02:** The external Wikidata API is available, reliable, and its terms of service permit this type of integration.
    
- **A-03:** Users are expected to act in good faith. The moderation system is designed as a safety net, not as the primary mode of interaction.
    
- **A-04:** The value of all services is equal (1 hour = 1 TimeBank hour), and the community will adopt this philosophy.

## 3.0 Specific Requirements

- **Importance (Priority):**
    
    - **Must Have:** Essential for the Nov 11th demo and final product. The system is considered a failure if this is not met.
        
    - **Should Have:** Important functionality that is not essential for the initial demo but is required for the final product.
        
    - **Could Have:** A desirable feature or enhancement that may be implemented if time allows.
        
- **Stability:**
    
    - **High:** The requirement is fully understood and is not expected to change.
        
    - **Low:** The requirement is still under discussion and may be modified.
        

---

### 3.1 Functional Requirements (REQ-FN)

#### 3.1.1 User & Profile Management (REQ-USR)

- **REQ-USR-001:** The system shall allow a new user to register for an account.
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-USR-002:** The system shall provide each user with a personal profile page.
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-USR-003:** The system shall allow a user to edit their own profile page content. This editable content **must** include:

- (a) A profile picture (avatar).
    
- (b) A profile header image (banner).
    
- (c) A "Bio" text section.
    
- (d) General availability (e.g., "Evenings," "Weekends").

    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-USR-004:** The system shall allow any user to view the profile page of any other user to build trust.
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-USR-005:** The system shall provide a "Report" mechanism for a user to report another user or a service post to the administrators.
    
    - **Priority:** Must Have
        
    - **Stability:** High
        

#### 3.1.2 TimeBank & Economy (REQ-TB)

- **REQ-TB-001:** The system shall credit a new user's TimeBank account with a starting balance of **1 (one) hour** upon successful registration.
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-TB-002:** The system shall provide an incentive for a new user to complete their first _offered_ service.
    
    - **Priority:** Should Have
        
    - **Stability:** High
        
- **REQ-TB-003:** The system shall implement a mandatory reciprocity rule. If a user's TimeBank balance is **greater than 10 (ten) hours**, the system shall **block** that user from posting any _new_ service offers.
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-TB-004:** The system shall **allow** a user whose balance is `> 10` hours to continue _receiving_ services.
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-TB-005:** The block from REQ-TB-003 shall be automatically removed when the user's TimeBank balance drops to 10 hours or less.
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-TB-006:** The system shall **not** prevent a user from _completing_ an already-agreed-upon service, even if the resulting payment would push their balance above 10 hours.
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-TB-007:** Upon a successful "Handshake" for a service, the system shall **provision**(escrow) the service's specified hour cost from the Receiver's TimeBank balance. This amount will be temporarily held by the system and will not be available for the Receiver to spend.
    
    - **Priority:** Must Have
        
    - **Stability:** High
    
- **REQ-TB-008 ** After a service's scheduled time, the system shall prompt both users to confirm the outcome. Each user must select one of two options: (a) "Service Completed Successfully" or (b) "Report an Issue."
	- **Priority:** Must Have
		
	- **Stability:** High

 **REQ-TB-009 (NEW):** If a user selects "Report an Issue" (from REQ-TB-008), they shall be given an option to specify "My partner did not show up."
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-TB-010 (NEW):** If a "no-show" is reported (REQ-TB-009), the system shall **pause** the provisioned TimeBank transfer and **forward the report** to the Admin Panel (per REQ-ADM-002) for dispute resolution.
    
    - **Priority:** Must Have
        
    - **Stability:** High


#### 3.1.3 Service Management (REQ-SRV)

- **REQ-SRV-001:** The system shall allow a user to post a new "Service Offer."
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-SRV-002:** The system shall allow a user to post a new "Service Want."
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-SRV-003:** When posting a service (Offer or Want), the system shall require the user to specify: title, description, duration, location type (Online/In-Person), availability, number of participants, and at least one semantic tag.
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-SRV-004:** The system shall **mandate** the use of semantic tags from **Wikidata** for all service posts.
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-SRV-005:** The system shall allow users to browse and search for all active "Service Offers" and "Service Wants."
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-SRV-006:** For in-person services, the system shall display a generalized location on a map and **must not** display a pinpoint or exact address.
    
    - **Priority:** Must Have
        
    - **Stability:** High

- REQ-SRV-007 :** The system shall allow a service provider to define a detailed schedule when posting an "Offer." This must include options for:

- (a) A **one-time** event (specific date and time).
    
- (b) A **recurrent** event (e.g., "Every Monday at 19:00," "Every Saturday").
    
- **Priority:** Must Have
    
- **Stability:** High

#### 3.1.4 Service Negotiation (REQ-NEG)

- **REQ-NEG-001:** The system shall allow a user (the "receiver") to express interest in a "Service Offer."
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-NEG-002:** The system shall allow the "provider" of the service offer to view all interested users.
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-NEG-003:** The system shall allow the "provider" to "Accept" or "Deny" each interested user, forming a "handshake."
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-NEG-004:** The system shall allow the "provider" to accept a different number of users than originally specified in the offer.
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-NEG-005:** The system shall provide a mechanism for the "provider" to cancel an accepted service and automatically notify all "handshaken" users.
    
    - **Priority:** Must Have
        
    - **Stability:** High
    
- **REQ-NEG-006:** The system shall provide a secure, real-time chat mechanism. This chat shall become active between a Provider and a Receiver when the Receiver expresses interest in an offer, allowing them to negotiate details (like exact time and availability) _before_ a final "Handshake" is confirmed.
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-NEG-007:** The system shall perform a schedule-conflict check. The system must prevent a user from confirming a "Handshake" for a service if its scheduled time (from REQ-SRV-007) conflicts with another service for which they already have a confirmed "Handshake."
    
    - **Priority:** Should Have
        
    - **Stability:** High

#### 3.1.5 Administration & Moderation (REQ-ADM)

- **REQ-ADM-001:** The system shall provide an "Admin Panel" accessible only to users with administrator privileges.
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-ADM-002:** The Admin Panel shall display a queue of all user reports (from REQ-USR-005) for review.
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-ADM-003:** An administrator shall have the ability to issue a formal "Warning" to a user.
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-ADM-004:** An administrator shall have the ability to change the visibility of any service post.
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-ADM-005:** An administrator shall have the ability to suspend or ban a user's account.
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-ADM-006:** The system shall host a static, viewable "Community Guideline" document.
    
    - **Priority:** Should Have
        
    - **Stability:** High

- **REQ-ADM-007: ** An administrator, after reviewing a "no-show" dispute (from REQ-TB-010), shall have the ability to either (a) cancel the TimeBank transfer or (b) complete the transfer.
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-ADM-008:** If an administrator confirms a "no-show" report as valid, they shall apply a "Karma" penalty (per REQ-REP-006) to the user who did not show up. This penalty is not publicly displayed but will reduce the user's total Karma score.
    
    - **Priority:** Should Have
        
    - **Stability:** High
        

#### 3.1.6 Community Forums (REQ-FRM)

- **REQ-FRM-001:** The system shall provide a Community Forum for users.
    
    - **Priority:** Should Have
        
    - **Stability:** High
        
- **REQ-FRM-002:** The forum shall be organized into different categories (e.g., General Discussion, Project Collaboration, Storytelling).
    
    - **Priority:** Should Have
        
    - **Stability:** Low
        
- **REQ-FRM-003:** Users shall be able to create new topics and post replies within the forums.
    
    - **Priority:** Should Have
        
    - **Stability:** High
        
#### 3.1.7 Reputation, Karma & Badges (REQ-REP)

- **REQ-REP-001:** The system shall provide a post-service feedback mechanism, which is made available to _both_ the Provider and Receiver _after_ a service is successfully confirmed by both parties (per REQ-TB-008).
    
    - **Priority:** Should Have
        
    - **Stability:** High
        
- **REQ-REP-002:** The post-service feedback mechanism **must not** allow for free-text comments or numerical scores (e.g., 1-5 stars).
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-REP-003:** The feedback mechanism shall allow a user to grant "Positive Reps" to the other party based on a pre-defined list of positive traits: **"Punctual," "Helpful,"** and **"Kindness."**
    
    - **Priority:** Should Have
        
    - **Stability:** High
        
- **REQ-REP-004:** The system shall tally these Positive Reps and display the totals publicly on a user's profile (e.g., "Punctual: 14", "Helpful: 11", "Kindness: 19").
    
    - **Priority:** Should Have
        
    - **Stability:** High
        
- **REQ-REP-005:** The system shall implement a "Karma" score for each user. This score is a single, positive numerical value.
    
    - **Priority:** Should Have
        
    - **Stability:** High
        
- **REQ-REP-006:** The Karma score shall be increased for positive community actions (e.g., `+1` for each completed service, `+5` for earning a new badge).
    
    - **Priority:** Should Have
        
    - **Stability:** Low
        
- **REQ-REP-007:** The system shall grant users "Badges" for achieving specific milestones (e.g., "First Service Completed," "10 Services Offered," "Kindness Contributor [25 'Kindness' reps]").
    
    - **Priority:** Should Have
        
    - **Stability:** Low
        
- **REQ-REP-008:** The public-facing user profile page **must not** display any negative feedback, negative scores, or "no-show" reports. It shall only display the positive Karma score, Badges, and Positive Rep tallies.
    
    - **Priority:** Must Have
        
    - **Stability:** High

### 3.1.8 Notification System (REQ-NOT)

- **REQ-NOT-001:** The system shall provide a centralized in-app notification center for each user.
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-NOT-002:** The system shall generate a real-time notification for a user when they receive:
    
    - (a) A new chat message (per REQ-NEG-006).
        
    - (b) A new expression of interest ("Handshake" request) in one of their "Offers."
        
    - (c) A confirmation that their "Handshake" request was accepted or denied by a provider.
        
    - (d) A service cancellation notice (per REQ-NEG-005).
        
    - (e) A prompt to confirm service completion (per REQ-TB-008).
        
    - (f) A prompt to leave "Positive Reps" (per REQ-REP-001).
        
    - (g) An administrative action (e.g., a formal warning per REQ-ADM-003).
        
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-NOT-003:** The system shall generate a "Service Reminder" notification 24 hours _before_ a confirmed, scheduled service (for both the Provider and Receiver).
    
    - **Priority:** Should Have
        
    - **Stability:** High
        
- **REQ-NOT-004:** The system shall manage "read" and "unread" states for all notifications.
    
    - **Priority:** Must Have
        
    - **Stability:** High
---

### 3.2 Non-Functional Requirements (REQ-NF)

#### 3.2.1 Privacy (REQ-NF-PRV)

- **REQ-NF-PRV-001:** The system **must** be **GDPR compliant**. All user data must be handled in accordance with GDPR principles, including user consent, data minimization, and the right to be forgotten.
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-NF-PRV-002:** The system **must not** store or display precise, pinpoint GPS coordinates or street addresses for in-person services. All map locations must be generalized (e.g., to a neighborhood or radius) to protect user safety.
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-NF-PRV-003:** All user profile information, except for the user's chosen display name and bio, must be private by default (e.g., email address, registration date).
    
    - **Priority:** Must Have
        
    - **Stability:** High
        

#### 3.2.2 Security (REQ-NF-SEC)

- **REQ-NF-SEC-001:** All user passwords must be stored in a hashed and salted format.
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-NF-SEC-002:** All web traffic must be encrypted using HTTPS (SSL/TLS).
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-NF-SEC-003:** The system must be protected against common web vulnerabilities, including SQL Injection, Cross-Site Scripting (XSS), and Cross-Site Request Forgery (CSRF).
    
    - **Priority:** Should Have
        
    - **Stability:** Low
        
- **REQ-NF-SEC-004:** Access to the Admin Panel (REQ-ADM-001) must be strictly limited to users with the "Administrator" role.
    
    - **Priority:** Must Have
        
    - **Stability:** High
        

#### 3.2.3 Performance (REQ-NF-PER)

- **REQ-NF-PER-001:** The Service Map, including all service pins, shall load in under 3 seconds on a standard broadband connection.
    
    - **Priority:** Should Have
        
    - **Stability:** High
        
- **REQ-NF-PER-002:** The backend API shall respond to all standard requests (e.g., view profile, post service) in under 800 milliseconds.
    
    - **Priority:** Should Have
        
    - **Stability:** High
        
- **REQ-NF-PER-003:** The system database shall be indexed appropriately to ensure fast query times for searching services by semantic tags.
    
    - **Priority:** Should Have
        
    - **Stability:** High
        

#### 3.2.4 Usability (REQ-NF-USA)

- **REQ-NF-USA-001:** The user interface shall be clear, intuitive, and accessible to users with varying levels of technical literacy.
    
    - **Priority:** Should Have
        
    - **Stability:** High
        
- **REQ-NF-USA-002:** The "Handshake" process (accepting/denying offers) shall be visually distinct and provide clear confirmation feedback to both users.
    
    - **Priority:** Must Have
        
    - **Stability:** High
---

### 3.3 Interface Requirements

#### 3.3.1 External Interface Requirements (REQ-IF-EXT)

- **REQ-IF-EXT-001:** The system **must** interface with the **Wikidata API**.
    
- **REQ-IF-EXT-002:** The system shall use the Wikidata API to fetch semantic tags for users to add to their service posts.
    
- **REQ-IF-EXT-003:** The system shall cache common Wikidata tags locally to improve performance and reduce external API calls.
    
    - **Priority:** Should Have
        
    - **Stability:** High
             

#### 3.3.3 User Interface (UI) Requirements (REQ-IF-UI)

- **REQ-IF-UI-001:** The UI shall provide a primary "Map View" that displays service "Offers" and "Wants" as interactive pins.
    
- **REQ-IF-UI-002:** The UI shall provide a "Forum View" for accessing the Community Forums.
    
- **REQ-IF-UI-003:** The UI shall provide a "Profile View" for viewing and editing user profiles.
    
- **REQ-IF-UI-004:** The UI shall provide an "Admin Panel View" that is only visible and accessible to Administrator-role users.
    
- **REQ-IF-UI-005:** The UI must have a clear and persistent notification system to alert users of "Handshake" requests, confirmations, and cancellations.
    
    - **Priority:** Must Have
        
    - **Stability:** High

**REQ-IF-UI-007:** The **Top Navigation Bar** must include a "Notification" icon (e.g., a "bell").
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-IF-UI-008:** The notification icon shall display a visual badge or count indicating the number of "unread" notifications.
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-IF-UI-009:** Clicking the notification icon shall display a dropdown panel or "flyout" menu listing recent notifications, sorted by date (newest first).
    
    - **Priority:** Must Have
        
    - **Stability:** High
        
- **REQ-IF-UI-010:** Notifications listed in the dropdown shall be clickable, navigating the user to the relevant context (e.g., the specific chat, the service detail page, the confirmation modal).
    
    - **Priority:** Should Have
        
    - **Stability:** High


## Appendices

### Appendix A: Storyboards

This section will contain the visual storyboards created in parellel with the SRS, based on personas created in section 2.3.

The storyboards is made available in Figma:
https://run-fifth-89781545.figma.site/

### Appendix B: Mockup

The mockup for the project is available here:
https://notion-chunk-32286748.figma.site


