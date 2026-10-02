# Implemented Business Questions (BQs)

## Summary

| BQ | Question | Author | Type | Endpoint |
|----|----------|--------|------|----------|
| 2 | How many listings does a buyer open before contacting a seller, and how many before completing an exchange? | Angie Gutiérrez | 2 | `GET /analytics/buyer-journey-funnel/` |
| 4 | How many messages do a buyer and a seller exchange in the app chat before they agree on a meeting point, and how long does this conversation take? | Sabrina Noguera | 2 | `GET /analytics/chat-to-meeting-point/` |
| 5 | At what time of the day and which days of the week do students publish and browse the most? | Daniel Diab | 2 | `GET /analytics/activity-times/` |
| 6 | Which categories of items generate the most listings and the most completed exchanges? | Andres Botero Ruiz | 3 | `GET /analytics/categories/` |
| 7 | How many buyers save items in the wishlist, and how many of those saved items end in a purchase after a Smart Matching notification? | Santiago Bernal | 3 | `GET /analytics/wishlist-conversion/` |
| 12 | Which specific campus locations are most frequently used for item exchanges, and how does this density shift during different hours of the day? | Carla González Mina | 3 | `GET /analytics/meeting-points/` |

## Detailed Breakdown

### BQ 2. How many listings does a buyer open before contacting a seller, and how many before completing an exchange?

**Author:** Angie Gutiérrez

**Type:** 2

**Rationale:** Evaluates friction during the buyer discovery journey and assesses whether search and comparison screens provide sufficient upfront information. The metric measures distinct items (`material_id`) viewed via `LISTING_VIEW` events before a user's first `CONTACT_SELLER` event (cutoff 1) and before an `Exchange.completedAt` transaction timestamp (cutoff 2). The endpoint processes event streams via a decoupled pure function (`calculate_buyer_journey_metrics`), computing aggregated statistics (mean, median, p75, total users, and total analyzed events) without locking analytical reads, as verified by a comprehensive unit test suite in `test_buyer_journey.py`.

### BQ 4. How many messages do a buyer and a seller exchange in the app chat before they agree on a meeting point, and how long does this conversation take?

**Author:** Sabrina Noguera

**Type:** 2

**Rationale:** The Sprint 1 feasibility report marked this as Fully Possible because we have access to the buyer-seller conversations. Message data comes from the Messaging Service `messages` models, and the agreement moment comes from the Meeting Coordination Service with the `meetingPoint` confirmation timestamp. The endpoint groups messages by conversation and keeps only messages sent up to the meeting confirmation. For each conversation, it computes the message count and the time to agreement. It then returns the distribution of both metrics so they can be plotted directly as a histogram of messages per thread and a box plot of time to agreement. Conversations that never reach a confirmed meeting point are excluded from the metrics and reported separately as a count.

### BQ 5. At what time of the day and which days of the week do students publish and browse the most?

**Author:** Daniel Diab

**Type:** _TBD_

**Rationale:** The Sprint 1 feasibility report marked this as Fully Possible: publishing activity comes straight from `Material.createdAt`, and browsing activity comes from `AnalyticsEvent.occurredAt` filtered to `LISTING_VIEW` and `SEARCH` events. The endpoint extracts the day of week and hour from both timestamps with Django's `ExtractWeekDay`/`ExtractHour` and groups by `(day_of_week, hour)`, returning two counted series (`publishing_activity`, `browsing_activity`) that can be plotted directly as a heatmap of app usage over the week.

### BQ 6. Which categories of items generate the most listings and the most completed exchanges?

**Author:** Andres Botero Ruiz

**Type:** _TBD_

**Rationale:** Marked Fully Possible since `Material.category` is a native enum field. The endpoint groups `Material` by `category` and annotates both the total listing count and the count of linked `Exchange` records per category, ranking categories by completed exchanges first and total listings second — directly answering which categories move the most inventory versus which just get listed.

### BQ 7. How many buyers save items in the wishlist, and how many of those saved items end in a purchase after a Smart Matching notification?

**Author:** Santiago Bernal

**Type:** _TBD_

**Rationale:** Marked Fully Possible because `WishlistItem`, `Notification` (filtered to `type = SMART_MATCH`) and `Exchange` all key off the same `(user, material)` pair. The endpoint builds a lookup of the first Smart Match notification per pair and the purchase timestamp per pair, then classifies every wishlist item into "received a Smart Match", "purchased after that Smart Match", or "purchased without one," returning a conversion rate (`purchased_after_smart_match / items_with_smart_match`) that measures whether Smart Match notifications actually drive purchases.

### BQ 12. Which specific campus locations are most frequently used for item exchanges, and how does this density shift during different hours of the day?

**Author:** Carla González Mina

**Type:** _TBD_

**Rationale:** Originally marked Not Possible in Sprint 1 because no location data existed on `Exchange`. This was resolved by extending the schema with a new `MeetingPoint` model (name, lat/lng, monitored flag) and a `meetingPointId` foreign key on `Exchange`, mirroring the same change on the upstream Prisma/NestJS backend. The endpoint groups completed exchanges by meeting point and by hour of day (converted from UTC to `America/Bogota` via a custom `CampusHour` SQL function), with an optional `?hour=` filter, giving the counts needed to build the requested heat map and see how usage shifts across the day. It degrades gracefully (`available: false`) if the `MeetingPoint` migration hasn't been applied yet in a given environment.


## Analytics Pipeline
<img width="842" height="1030" alt="Diagrama sin título drawio (1)" src="https://github.com/user-attachments/assets/97e67b57-ea0f-4a93-88ed-4e5da2e7a8a7" />

**Layer 1 – Events:** The pipeline uses 10 event types, and each one answers a specific business question. LISTING_VIEW, SEARCH and CONTACT_SELLER track how many listings a buyer opens before contacting a seller, and when students browse (BQ2, BQ5). WISHLIST_ADD, WISHLIST_REMOVE, NOTIFICATION_SENT and NOTIFICATION_OPENED measure whether Smart Matching turns saved items into purchases (BQ7). The three meeting-point events cover the context-aware feature. MEETING_POINTS_VIEWED records the hour and the ranked list the user saw. MEETING_POINT_SELECTED records the rank position and score of the point chosen, which shows whether the ranking model matches what students pick. MEETING_CONFIRMED is written by the server when a chat reaches agreement, with the message count and time to agreement (BQ4, BQ12).

**Layer 2 – Data Collection:** The Flutter AnalyticsService works on the device with four mechanisms. Event Batching sends events when 10 have accumulated or every 30 seconds, whichever comes first, to reduce battery and mobile data use. The Offline Queue persists pending events in local storage and retries on reconnect, consistent with campus Wi-Fi dead zones. Each event carries a client-generated UUID, so a retried batch never creates duplicates. Session Properties attach the user ID and platform to every event. Privacy is applied in GPS coordinates, which are rounded to three decimals before they are logged. The Crashlytics SDK runs alongside, collecting fatal and non-fatal errors by screen, OS version, and device model.

**Layer 3 – Ingestion & Storage:** Batches travel over HTTPS/TLS to POST /analytics-events/batch, which accepts up to 100 events. The NestJS controller validates each event with class-validator and stores the batch with createMany and skipDuplicates, so retries are safe. Events land in the AnalyticsEvent table in PostgreSQL through Prisma, indexed by user, material, event type and timestamp, so aggregation queries stay fast. Because events sit next to Message, ChatRoom, Exchange and MeetingPoint, the key metrics are plain SQL joins, median messages and time until a meeting is confirmed, and confirmed exchanges per campus point and hour. Crashlytics keeps its own backend and needs no storage on our side.

**Layer 4 – Visualization:** The Firebase Crashlytics console shows the BQ1 crash map by screen, OS version and device model, at zero cost. Type 2 answers are shown to the user; the chat header's conversation-progress card turns the BQ4 aggregation into feedback ("Most chats agree after ~N messages"). The map screen uses the BQ12 density to size markers and drive the recommendation. A product-manager dashboard reads read-only SQL views of the same tables and covers heat maps by meeting points map, and days to sell distributions. Each module is fed only by the table that already owns its data, so no extra analytics database is needed. The dashboard is designed here but not built in this code.


## Architectural Design

### Class Diagram

<img width="814" height="750" alt="ClassDiagram" src="https://github.com/user-attachments/assets/19afc278-b3ff-4852-9b8b-7ee48a34db1e" />


[Click here: Online Class Diagram](https://drive.google.com/file/d/1M9t4eCQkRrI_1AXMn_twVg-W2ri01FOa/view?usp=sharing)

The CampusSwap domain model represents the structural foundation of a closed-loop academic marketplace, enforcing strong transactional integrity, communication boundaries, and decoupled telemetry collection:

* **Identity & Catalog Management:** `UserEntity` serves as the root aggregate for academic profiles and authentication within the campus boundary. A one-to-many relationship links `UserEntity` to `MaterialEntity` (`1` to `1..N`), ensuring that every published listing has an explicit, accountable student seller (`sellerId`).
* **Transactional Exclusivity:** An item listed in `MaterialEntity` can transition to `ExchangeEntity` through a strict one-to-zero/one relationship (`1` to `0..1`). This multiplicity guarantees that physical academic goods cannot be double-sold. Furthermore, `ExchangeEntity` acts as an immutable transactional ledger capturing both `buyerId` and `sellerId` as foreign keys to `UserEntity`, locking in the agreed price, transaction completion timestamp, and physical GPS coordinates.
* **Campus Safety & Meeting Points:** `MeetingPointEntity` models verified, monitored physical locations on campus. Its relationship to `ExchangeEntity` (`0..1` to `1..N`) is strictly optional, ensuring that transaction records remain historically valid even if specific campus safety zones are reconfigured or archived.
* **Communication Subsystem:** Direct negotiations are encapsulated in `ChatRoomEntity`, joining a prospective buyer, the verified seller, and the specific listing under inquiry (`MaterialEntity`). The relationship between `ChatRoomEntity` and `MessageEntity` is modeled as a strict UML composition (`1` to `1..N`, represented by the solid diamond), dictating that individual messages cannot exist outside the lifecycle of their parent chat room and are automatically removed upon conversation termination.
* **Wishlists & Targeted Alerts:** `WishlistItem` materializes a many-to-many relationship between users and listed items, allowing buyers to monitor item availability. `NotificationEntity` maintains a mandatory recipient link (`UserEntity`) and an optional reference to `MaterialEntity` (`0..1`), supporting both administrative broadcasts and contextual Smart Matching price drop notifications.
* **Decoupled Analytical Telemetry:** `AnalyticsEvent` captures high-volume client telemetry streams (`LISTING_VIEW`, `CONTACT_SELLER`, `SEARCH`). Both `userId` and `materialId` are modeled as optional foreign keys (`0..1`), intentionally preventing referential database locks during peak campus usage and allowing privacy-preserving anonymous search tracking.

### Context Diagram
<img width="976" alt="Context Diagram drawio" src="https://github.com/user-attachments/assets/e6258b55-8e38-44fe-8b2b-b4866f798673" />

The context diagram shows CampusSwap from the perspective of its stakeholders and external dependencies. The three actors are Students, The Kotlin team, and Flutter team: students publish, find, buy, and rate academic materials, while both teams build independent mobile clients that consume the same backeend. Having two clients share one CampusSwap API avoids duplicating business riles and keeps data consistent across platforms.

Inside the system are the components that run on the phone: the App Cre (Jetpack Compose in Kotlin, Flutter in Dart), the device hardware (GPS for exchange confirmation and context-aware meeting points, the camera for listing photos), a local event queue that keeps analytics events on disk until they can be sent, and an in-memory cache of the last data loaded from the server. They belong to the system because they work without connectivity.

Outside the system is the team's backend on Vercel: teh CampusSwap API (NestJS + Prisma) is the only writer to PostgresSQL, and the Analytics API (Django) reads the same database to answer the business questions. Google Play Services, the maps service, and Firebase Crashlytics are third-part providers with their own lifecycle. The dashboard is used only by the development teams to create ans inspect data, so it appears as a separate external tool.

### Deployent Diagram

<img width="814" height="750" alt="image" src="https://github.com/user-attachments/assets/49dd7380-7113-456c-b091-d652beb52adc" />

The diagram shows two mobile devices, separate NestJS and Django application runtimes, a shared PostgreSQL database, and external services. The dashed boundary represents the intended backend hosting environment; the cloud provider and whether each service runs in a container or as a serverless function must be confirmed from the deployment configuration.

Device execution environments. The Kotlin client runs on Android with Jetpack Compose, GPS access and a local analytics event queue. Its configured minimum is Android API 26. The Flutter client runs on a smartphone with GPS and camera access. These figures are planning targets, not measured or enforced minimum requirements.

Backend nodes. The CampusSwap API runs NestJS on Node.js and uses Prisma for marketplace operations. The Analytics API runs Django on Python and queries the same PostgreSQL database. Django's ReadOnlyRouter prevents writes and migrations at the application layer; Prisma owns database migrations. A dedicated read-only database credential for Django is recommended but must be verified in the deployed environment.

| Connection | Intended production protocol | Local development | Purpose |
| --- | --- | --- | --- |
| Mobile clients → CampusSwap API | HTTPS/REST over TLS, TCP 443 | Android emulator → `10.0.2.2:3000` over HTTP | Listings, chat messages, exchanges and meeting points |
| Mobile clients → Analytics API | HTTPS/REST over TLS, TCP 443 | Android emulator → `10.0.2.2:8000` over HTTP | Business-question results, including meeting-point usage by hour |
| NestJS → PostgreSQL | PostgreSQL over TCP 5432, secured with TLS | Local Docker PostgreSQL exposed on host port 5433 | Transactional reads and writes |
| Django → PostgreSQL | PostgreSQL over TCP 5432, secured with TLS | Local Docker PostgreSQL exposed on host port 5433 | Analytical reads |
| Development dashboard → CampusSwap API | HTTPS/REST over TLS, TCP 443 | `VITE_BACK_URL` defaults to `http://localhost:3000` | Administration and SQL console; omitted from the drawing for clarity |

Implementation status. Chat currently uses HTTP endpoints; WebSockets should be labelled as planned unless a deployed gateway is verified. The drawing also includes POST /analytics-events/batch, external maps and Firebase Crashlytics as intended integrations. In the checked Kotlin and NestJS code, the analytics controller exposes POST /analytics-events, the Kotlin analytics layer still defaults to a local file sink, the campus map is drawn inside the app, and crash reporting uses a local reporter. These diagram labels should be updated when the integrations are completed. The Flutter implementation requires separate verification.

Security and scalability. Public API traffic should use TLS, while production database connections should require TLS and restrict access to the application services. Secrets belong in environment variables. NestJS and Django can be scaled independently because they run as separate services, but they share PostgreSQL as a capacity limit. Connection pooling, indexes and monitoring must be verified before claiming production-scale performance.


### Architectural Styles
<img width="1122" height="952" alt="Diagrama sin título drawio (2)" src="https://github.com/user-attachments/assets/82fcef88-1828-4dcf-9ece-13c0ae2941d5" />


- **Layered Architecture:** The overall solution employs it on both the mobile client and backend systems to enforce clean separation of responsibilities. On the Mobile Client, the application is divided into a UI Layer for rendering screens and capturing user input, a State Layer for managing screen state and reactivity, a Domain Layer for encapsulating core business rules and use cases, and a Service Layer for infrastructure and data communication. On the Backend, the architecture follows a classic four-tier structure comprising a Controller Layer handling incoming HTTP endpoints, a Service Layer executing core marketplace logic, a Data Access Layer, and the Data Layer with PostgreSQL persistence. This decoupling ensures that presentation UI components do not directly manipulate business logic or data access routines, facilitating independent testing and maintainability.


- **Client-Server Architecture:** The system uses this architecture to centralize domain data management while maintaining a lightweight consumer on mobile devices. The mobile client interacts with distinct backend services, specifically the primary CampusSwap API for core marketplace transactions and the Analytics API for event telemetry. Both API components interface directly with a shared PostgreSQL database. Additionally, the client integrates directly with external third-party services, including a Maps service for campus location visualizations and Firebase Crashlytics for remote crash and performance telemetry. Decoupling operational endpoints from core transaction endpoints ensures that heavy analytics ingestion does not degrade core user search and listing interactions.

- **Offline-First Architecture:** To ensure high resilience under variable university network conditions such as elevators, campus basements, or congested Wi-Fi zones in the university, the mobile client incorporates an Offline-First Architecture. Unsubmitted form data and media assets are preserved locally in Local drafts and caches to prevent user data loss. System requests and telemetry events are queued inside a client-side Offline queue. Once a network connection is re-established, the offline queue automatically synchronizes pending payloads with the NestJS API, which then safely persists them into the PostgreSQL database. This pattern provides an uninterrupted user experience regardless of transient network failures.

- **Event-Driven Architecture:** The tracking of analytics and user behavior is designed around an Event-Driven Architecture. This architecture is needed so when users perform actions in the mobile application, the UI Emits Events via a local `logEvent()` is able to call to the client-side Analytics Service. The Analytics Service batches these events and sends them asynchronously over a secure HTTPS/TLS connection to the NestJS Ingest endpoint. The backend ingests the events and executes SQL Aggregation views inside PostgreSQL, transforming raw UI interaction streams into structured metrics for dashboards and business questions. Asynchronous event publishing ensures that behavioral analytics collection executes without blocking the main UI thread or delaying network responses.


**Design Pattern: Strategy Pattern (Listing Sorting & Ranking)**
* **Responsible Member:** Angie Gutiérrez 
* **Pattern Type:** Behavioral (GoF Strategy Pattern)
* **Location in Code:** `lib/Domain/Strategies/sort_strategy.dart` consumed by `lib/Presentation/Screens/search_screen.dart`
* **Architectural Rationale:** 
  In the marketplace catalog search (View 05/06), sorting criteria vary dynamically based on buyer preference (price ascending, price descending, relevance, or newest publication). Implementing this logic via imperative conditional branches (`if-else` or `switch`) inside UI widgets violates the Open/Closed Principle (OCP) and tightly couples presentation state with business ordering rules. 
  By introducing the `SortStrategy` abstraction in the Domain layer, sorting algorithms are encapsulated in independent classes (`PriceAscSortStrategy`, `PriceDescSortStrategy`, `RelevanceSortStrategy`, `NewestSortStrategy`). The presentation widget delegates sorting directly to the active strategy instance (`_filters.sort.sort(list)`), allowing new ranking heuristics (such as distance or seller rating) to be added without modifying the search screen codebase.

### Architectural Patterns - Kotlin
<img width="3067" alt="Diagrama en blanco (5)" src="https://github.com/user-attachments/assets/114e962d-7d56-49e0-973f-96c306b65252" />


CampusSwap Android implements seven design patterns.

* **MVVM** is the central structural pattern: Compose screens render the state exposed by `AppViewModel`, `MeetingPointViewModel`, and `ExchangeCheckInViewModel`, and never contain business logic.
* **Singleton / Service Locator**: `AppContainer` is created once in `CampusSwapApplication` and provides the single instances of every API and repository, so the whole app shares the same Retrofit clients and caches.
* **Adapter / Mapper** converts backend DTOs into domain models (`toAppNotification()`, `toProduct()`), keeping backend names such as `openedAt`, `SMART_MATCH`, or `LAB_EQUIPMENT` out of the UI.
* **Observer** with `StateFlow` and Compose state (`mutableOf`, `mutableStateListOf`) means the UI recomposes automatically when the ViewModel state changes, with no manual refresh.
* **Repository** abstracts the data source: `NotificationRepository`, `UserRepository`, `MaterialRepository`, and `RatingRepository` depend on a `RemoteDataSource` interface implemented with Retrofit, so the ViewModel asks for domain objects without knowing whether they came from the network or from the cache of the last real data. When the request fails, the repository returns that cahced copy with `isLive = false` (graceful degradation).
* **Strategy** in `MeetingPointRankingStrategy`: `TimeOfDayStrategySelector` picks `DaytimeStrategy` or `NightSafetyStrategy` (monitorized zones only after 6pm) without the ViewModel knowing wich one is active.
* **Facade** in `Analytics.log()` hides the event queue, the on-disk store, and the swappable `EventSink` behind a single call used by every screen.




### Architectural Tactics

<img width="712" height="837" alt="TacticsDiagram" src="https://github.com/user-attachments/assets/84356294-cc97-489e-8470-90777e37ea12" />


[Click here: Online Tactics Diagram](https://drive.google.com/file/d/1KCzKqOSlqAtRV_uudMWpdqtN-7ACxYtJ/view?usp=sharing)


The architectural tactics of CampusSwap are categorized across four fundamental quality attributes, establishing concrete engineering trade-offs to meet reliability, security, scalability, and maintainability requirements within an academic environment:

* **Availability:**
  * *Offline Event Queue:* To mitigate campus Wi-Fi blackouts and cellular dead zones across university buildings, mobile clients maintain an on-device persistent queue that serializes telemetry and analytics events to local storage, retrying transmission once network connectivity is re-established.
  * *Graceful Degradation:* High-level domain services implement fail-safe fallbacks; for instance, the meeting points recommendation and analytics ingestion services degrade gracefully (serving localized heuristics or setting explicit status flags) when backend migrations or cloud dependencies become temporarily unreachable.
  * *Safe Deduplication:* Client batches carry unique, deterministic UUIDs per recorded action, allowing the NestJS ingestion controller to process payloads via `skipDuplicates` operations without corrupting metrics upon repeated network retries.

* **Security:**
  * *Domain-Bound Auth:* Access and student account registration are strictly constrained to verified institutional credentials (`@uniandes.edu.co`), creating a closed trust perimeter for all marketplace and in-app communications.
  * *Credential Hashing:* Passwords and sensitive secrets are never stored in plaintext within the domain model; `UserEntity` strictly persists cryptographic one-way hashes (`passwordHash`), mitigating credential exposure risks.
  * *Data Minimization:* Physical sensor coordinates captured during exchange scheduling and browsing telemetry are truncated and rounded to 3 decimal places before persistence, preserving location utility for density mapping while eliminating granular student movement tracking.

* **Performance:**
  * *Event Batching:* Instead of generating immediate HTTP overhead per interaction, analytical events accumulate on the device until reaching a threshold of 10 items or a 30-second window, significantly reducing radio wake-ups, battery drain, and mobile data usage.
  * *Client Price AI:* The smart pricing estimation use case (`PriceEstimatorUseCase`) executes directly on the client runtime using local parametric domain distributions, delivering sub-second price range suggestions (p25, p75) without introducing remote API latency.
  * *Indexed Analytics:* High-throughput PostgreSQL tables such as `AnalyticsEvent` leverage composite database indices over `(userId, materialId, eventType, occurredAt)`, ensuring low-latency aggregations during heavy analytical querying.

* **Modifiability:**
  * *Strategy Pattern:* Catalog sorting and filtering algorithms are decoupled behind the polymorphic `SortStrategy` domain interface, enabling new ranking criteria (e.g., proximity, seller reputation) to be incorporated without modifying existing search screen widgets.
  * *Nullable Telemetry Constraints:* By defining `userId` and `materialId` foreign keys as optional in `AnalyticsEvent`, the analytical pipeline allows schema modifications and anonymous telemetry tracking without introducing strict referential locks on transactional tables.
  * *Pure Metrics Calc:* Core analytical calculations (such as `calculate_buyer_journey_metrics` in BQ2) are implemented as isolated, deterministic pure functions, enabling exhaustive unit testing and future pipeline refactoring without touching database access layers.

# Features implemented this sprint, by author


## Flutter App

| # | Feature | What it does | Files | Author |
|:-:|---|---|---|---|
| 1 | Listing Sorting Strategy (Design Pattern) | GoF Strategy pattern implementation defining `SortStrategy` and concrete algorithms (`Relevance`, `PriceAsc`, `PriceDesc`, `Newest`) to dynamically reorder catalog items without conditional branching. | `lib/Domain/Strategies/sort_strategy.dart`, `lib/Presentation/Screens/search_screen.dart` | Angie Gutiérrez |
| 2 | Catalog Search & Dynamic Filter Modal (Views 05 & 06) | Search grid with live keyword query and modal bottom sheet filter panel supporting `MaterialCategoryEnum`, `MaterialConditionEnum`, price slider, and runtime strategy switching. | `lib/Presentation/Screens/search_screen.dart` | Angie Gutiérrez |
| 3 | Camera Sensor Integration | Native mobile camera invocation using `image_picker` with platform permissions and in-memory preview container. | `lib/Presentation/Screens/new_listing_smart_screen.dart`, `ios/Runner/Info.plist` | Angie Gutiérrez |
| 4 | Smart AI Price Estimation (View 08) | Domain use case and smart valuation card estimating fair market price ranges (p25, p75, and recommended value) based on item category and condition. | `lib/Domain/use_cases/price_estimator_use_case.dart`, `lib/Presentation/Screens/new_listing_smart_screen.dart`, `lib/Presentation/State Management/app_state.dart` | Angie Gutiérrez |
| 5 | Student Account Registration | User registration flow allowing verified Uniandes students to create a CampusSwap account using their institutional credentials and initialize their profile. | `lib/Presentation/Screens/register_screen.dart, lib/Services/auth_service.dart`| Sabrina Noguera |
| 6 | GPS-Based Meeting Point Location | Uses the device's GPS sensor to obtain the user's current location and calculate distances to available CampusSwap meeting points. | `lib/Services/location_service.dart`, `lib/Presentation/Screens/meeting_points_screen.dart` and platform permissions | Sabrina Noguera | 
| 7 | Context-Aware Meeting Point Recommendation | Dynamically identifies suitable meeting points based on the user's current location, time of day, and historical density of confirmed exchanges. | `lib/Domain/use_cases/meeting_point_recommendation_use_case.dart`, `lib/Presentation/Screens/meeting_points_screen.dart` | Sabrina Noguera |
| 8 | Smart Meeting Point Ranking | Uses a scoring model combining distance, time suitability, and historical exchange activity to rank available meeting points. | `lib/Domain/use_cases/rank_meeting_points_use_case.dart`, `lib/Domain/models/meeting_point_score.dart` | Sabrina Noguera |
| 9 | Conversation Agreement Insight (Type 2 / BQ4) | Uses BQ4 message-count and agreement-time metrics to provide feedback about the progress of an active conversation toward meeting confirmation. | `lib/Domain/use_cases/conversation_insight_use_case.dart`, `lib/Presentation/Screens/chat_screen.dart` | Sabrina Noguera |
| 10 | Campus Map Integration | Integrates an external mapping service to display meeting points and obtain geographic information for location visualization and distance calculations. | `lib/Services/maps_service.dart`, `lib/Presentation/Screens/meeting_points_screen.dart` | Sabrina Noguera |


## Kotlin App

| # | Feature | What it does | Files | Author |
|:-:|---|---|---|---|
| 1 | App shell, theme & typography | Compose project setup; 5-color light/dark palette; Fraunces/Outfit/JetBrains Mono variable fonts; app icon | `MainActivity`, `ui/theme/*` | Daniel Diab |
| 2 | Shared component library | `ProductCard`, condition/rating badges, category chips, empty states, price formatting | `components/Badges`, `CategoryChip`, `EmptyState`, `Formatting`, `ProductCard`, `ProductImage`, `SectionHeader` | Daniel Diab |
| 3 | Navigation & bottom bar | `NavHost` with per-tab back stacks; 5-destination bottom bar (Home, Search, Sell, Cart, Seller) | `navigation/BottomNavBar`, `CampusSwapApp`, `Destinations` | Daniel Diab |
| 4 | Login | Email/password with validation, loading state, show/hide password, demo access | `screens/auth/LoginScreen` | Daniel Diab |
| 5 | Home, Search, Product detail | Header with theme/notifications/wishlist, category carousels; search with filter panel; product detail with photo carousel and related items | `screens/home/HomeScreen`, `screens/search/SearchScreen`, `screens/product/ProductDetailScreen` | Daniel Diab |
| 6 | Sell flow | 4-step listing flow (photos/info, course/condition, review, confirmation) with state kept across steps | `screens/sell/SellScreen` | Daniel Diab |
| 7 | Profile / Seller | Avatar, verified badge, masked email, "No reviews yet" state, "My listings" | `screens/profile/ProfileScreen` | Daniel Diab |
| 8 | Cart & wishlist (v1) | Cart with quantities/total/empty state; wishlist toggle; notifications inbox | `screens/cart/CartScreen`, `screens/home/WishlistScreen`, `NotificationsScreen` | Daniel Diab |
| 9 | App state (v1) | Single `AppViewModel` holding cart, wishlist, notifications, listings | `data/AppViewModel`, `Models`, `SampleData` | Daniel Diab |
| 10 | In-app chat | Chat thread with message states (sending → sent → delivered → read) | `screens/chat/ChatScreen` | Carla González Mina |
| 11 | Meeting point coordination | Recommended on-campus meeting point and time-slot proposal, with accept/confirm flow | `screens/meeting/MeetingPointScreen` | Carla González Mina |
| 12 | App state extended for chat/meetings | Chat threads, meeting proposals, canned replies added to the ViewModel | `data/AppViewModel`, `Models`, `SampleData` (chat/meeting additions) | Carla González Mina |
| 13 | Design system refresh | New icon set and shared UI primitives used across the restyled screens | `components/CampusIcons`, `components/CampusUi` | Santiago Bernal |
| 14 | Checkout & order confirmation | Checkout with service fee, order placement, confirmation screen | `screens/cart/CheckoutScreen`, order flow in `CampusSwapApp`/`AppViewModel` | Santiago Bernal |
| 15 | Smart alerts (View 11) | Saved-search alerts by keyword/course/category/price/condition, with match notifications | `screens/home/AlertsScreen`, alert logic in `AppViewModel` | Santiago Bernal |
| 16 | Exchange completion & rating (View 12) | Closing an exchange and mutual buyer/seller rating, revealed once both sides rate | `screens/rating/CompletionScreen`, rating logic in `AppViewModel` | Santiago Bernal |
| 17 | Analytics layer | `Analytics` facade, disk-backed event queue with batching/retry, swappable `EventSink`, crash reporter, events wired into the ViewModel/navigation/search, unit tests | `analytics/*`, `CampusSwapApplication`, `src/test/.../EventQueueTest` | Daniel Diab |

## Summary by person

| Author | Features owned |
|---|---|
| **Daniel Diab** | App shell/theme, component library, navigation, login, home/search/product detail, sell flow, profile, cart v1/wishlist v1, initial app state, analytics layer |
| **Carla González Mina** | In-app chat, meeting point coordination, chat/meeting app state |
| **Santiago Bernal** | Design system refresh (icons/UI kit), checkout & order confirmation, smart alerts, exchange completion & rating |
