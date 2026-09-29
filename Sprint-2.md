# Implemented Business Questions (BQs)

## Summary

| BQ | Question | Author | Type | Endpoint |
|----|----------|--------|------|----------|
| 5 | At what time of the day and which days of the week do students publish and browse the most? | Daniel Diab | 2 | `GET /analytics/activity-times/` |
| 6 | Which categories of items generate the most listings and the most completed exchanges? | Andres Botero Ruiz | 3 | `GET /analytics/categories/` |
| 7 | How many buyers save items in the wishlist, and how many of those saved items end in a purchase after a Smart Matching notification? | Santiago Bernal | 3 | `GET /analytics/wishlist-conversion/` |
| 12 | Which specific campus locations are most frequently used for item exchanges, and how does this density shift during different hours of the day? | Carla González Mina | 3 | `GET /analytics/meeting-points/` |

## Detailed Breakdown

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


# Features implemented this sprint, by author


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
