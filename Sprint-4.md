# Introduction

In this sprint we focused on making CampusSwap faster, lighter and more polished, and on closing the business questions that were still open. Each app applied micro-optimizations and measured their impact before and after with a profiling tool, so every change is backed by evidence and not only by intuition. Every teammate built a new view, we implemented new business questions from the Sprint 1 list, and we reviewed the apps' UI and UX to fix the bugs and rough edges we found. All the features from Sprints 2 and 3 are still in place, and the connectivity, storage, multi-threading and caching strategies added in this sprint are listed apart from the ones of earlier sprints.

# Value Proposition: Promised vs Delivered

CampusSwap is a peer-to-peer marketplace where university students buy, sell and exchange course materials (books, calculators, lab equipment) with other students on the same campus, meet at safe campus points, and pay fair prices.

## Kotlin App

| Promise | How the app delivers it | Evidence |
|---|---|---|
| Find the material you need for a course, quickly | Search with category, condition, price and course filters; "New listings" by category; "Recommended" ranked by the user's alerts, saved courses and categories; wishlist | Sprint 2 features; Sprint 4 UX5; BQ2 dashboard (listings opened before contacting a seller) |
| Get notified when what you want is published | Server-side Smart Matching: alerts live on the backend, which notifies matching students even if their phone is offline. Home's banner shows how many listings match the user's alerts | Feature 17 (Sprint 3); Sprint 4 UX4; BQ7 dashboard |
| Exchange safely on campus | Campus map with ranked safe meeting points, "Popular now" from real exchanges, Campus Guardian, GPS check-in, mutual ratings. Checkout now says plainly that the exchange and the payment happen in person at a monitored point | Views 09–12; Sprint 4 FIX1; BQ12 heat map; BQ14 review sentiment |
| Fair prices | Price variation of the same item across sellers, faculties and condition | BQ9 dashboard (median price and spread per item); feeds the planned AI price estimation |
| Works on unreliable campus Wi-Fi | 17 eventual-connectivity scenarios, plus pull to refresh when the signal comes back | Sprint 3 wiki (EC1–EC17); Sprint 4 UX3 |
| A stable app | Crashes reported with screen and feature (BQ1); micro-optimizations that cut background network use and repeated work | Micro-optimizations and BQ1 in this page |

**Revenue model.** Every order pays a fixed service fee of $2.000 COP on top of the item price, shown as its own row in the Cart and Checkout summaries. The data collected for BQ9 (prices by item, faculty and condition) and BQ12 (exchange density by place and hour) is the type 4 asset: aggregated and anonymised, it supports a premium "fair price" estimate for sellers and campus-level insights.

**Promised vs delivered.** The core of the promise is delivered: students find course materials from other students on their campus, get notified when something they want is published, agree on a safe campus meeting point, confirm the exchange with GPS and rate each other, and the app keeps working on unreliable Wi-Fi. Three things changed along the way. Smart Matching moved from the phone to the server, so a match is never lost when the interested student's phone is off or offline. Payment happens in person at the meetup instead of inside the app, which is what students already do and keeps the exchange simple. And the recommendations on Home now use what each student told the app they want (alerts, saved courses and categories). The AI price estimation is not shown in the app yet; BQ9 already collects and answers the price data it needs.

# Micro-Optimizations

## Kotlin App

**How we measured.** Every optimization was profiled on the same phone with Android Studio's profilers. The first commit of the branch (2244a01) only adds named marks that the profiler shows, without changing any behaviour. The **before** captures were taken on that commit and the **after** captures on the last commit of the branch (a3e282e), with the same marks in both.

| # | Optimization | Tool | What we compare | Author |
|:-:|---|---|---|---|
| MO1 | Poll chats and inbox only while visible and online | Network Inspector | Requests per minute to the conversations endpoint | Daniel Diab |
| MO2 | Analytics events in one batch request | Network Inspector | Requests per upload | Daniel Diab |
| MO3 | Analytics queue size kept in memory | CPU profiler (System Trace) | Time of each queue check with many events queued | Daniel Diab |
| MO4 | Home, Search and related lists rebuilt only when something changes | CPU profiler (System Trace) + Layout Inspector | Time spent building the lists and number of recompositions | Daniel Diab |
| MO5 | Text-cleaning rules prepared once | Memory Profiler (allocations) | Objects created while typing | Daniel Diab |
| MO6 | Featured sellers calculated only when the catalogue changes | CPU profiler (System Trace) | Number of calculations and total time | Daniel Diab |

### MO1. Poll chats and the inbox only while they are on screen and online

**Problem.** The chat (every 5 s), the inbox (every 10 s) and the unread-messages badge (every 15 s) kept asking the server for new messages even when nobody was looking. After opening the Seller Hub once, the app kept calling the server every 10 s from any other tab and even with the app in the background. Without a connection, the loops kept sending requests that could only fail.

**What we changed.** Polling now runs only while the screen is visible. It stops when the user moves to another screen or tab, or the app goes to the background, and it refreshes right away when the screen comes back. Without a connection it shows the saved copy once and then waits for the network instead of retrying every few seconds.

**How we measured it.** Network Inspector, counting requests to the conversations endpoint in three one-minute windows: on Home after visiting the Seller Hub, with the app in the background, and offline with the inbox open. Before the change all three windows kept sending requests; after it, the background window sends none and the offline window sends one and then waits.

A unit test checks the rhythm: 4 requests in 30 s online, 1 request in 5 minutes offline, and an immediate request when the network returns.

### MO2. Send analytics events in one request instead of one per event

**Problem.** The app sent every analytics event in its own HTTPS request: sending 20 events meant 20 requests, each waking up the radio and repeating headers and round trips. To avoid duplicates after a partial failure, it also kept in memory a list of the events already sent.

**What we changed.** The back end already had an endpoint that receives up to 100 events at once and ignores events it already has. The app now sends the whole batch in a single request. Each event carries an identifier that is always the same for that event, so if a batch is sent twice (a lost response, a crash) the server stores it only once, and the in-memory list is no longer needed.

**How we measured it.** Network Inspector while opening 10 listings and waiting for the next upload (at most 15 s): before, one request per event; after, a single request.

### MO3. Keep the size of the analytics queue in memory

**Problem.** Every time the app recorded an event, it read the whole pending-events file from disk only to check whether there were 20 events to send. Offline the file keeps growing, so recording an event got slower the longer the phone had no signal. The periodic upload also read the whole file just to take the first 20 lines.

**What we changed.** The queue counts its lines once and then keeps the number up to date as events are added and sent. The upload reads only the lines it needs, and when the queue is empty it doesn't touch the disk at all.

**How we measured it.** CPU profiler (System Trace): with many events queued in airplane mode, we compared the time of the queue check while navigating 10 screens. Before, it grew with the size of the queue; after, it stays the same.

### MO4. Rebuild the Home, Search and related-items lists only when something changes

**Problem.** Home copied the whole catalogue every time the screen redrew for any reason (offline banner, unread badge, theme) and compared the copy item by item. Search ran four filters in a row on every key, creating a new list for each one. Search and the related items also missed some updates: when a listing published offline was replaced by the real one, the results stayed outdated.

**What we changed.** The three lists are now recalculated only when the catalogue or a filter changes; any other redraw reuses the last result. Search filters in a single pass, and Home and the related items stop as soon as they have the items they show.

**How we measured it.** CPU profiler (System Trace) while switching the theme 10 times on Home and typing "calculo" in Search, plus the Layout Inspector's recomposition counts for the same actions.

### MO5. Prepare the text-cleaning rules once

**Problem.** The name, search, title, description, chat, alert and address fields clean the text on every key (double spaces, extra blank lines). Each key built those cleaning rules again from scratch.

**What we changed.** The rules are built once when the app starts and reused on every key.

**How we measured it.** Memory Profiler (allocation recording) while typing 20 characters in the chat: before, new rule objects on every key; after, none.

### MO6. Calculate Home's featured sellers only when the catalogue changes

**Problem.** Every time Home redrew, the app grouped the whole catalogue by seller and sorted it again to build "Featured Sellers", although the result only changes when the listings or the signed-in user change.

**What we changed.** The list is kept and only recalculated when the listings or the user change.

**How we measured it.** CPU profiler (System Trace): number of calculations and total time while switching the theme 10 times on Home. Before, one calculation per redraw; after, none unless the listings change.

# New Views

## Kotlin App

| View | What it does | Files | Author |
|---|---|---|---|
| Forgot password | Asks for the institutional email, emails a 6-digit code, then takes the code and a new password and signs the user in | views/screens/auth/ForgotPasswordScreen, views/screens/auth/EmailCodeFields, viewmodel/AuthViewModel, model/auth/AuthRepository, model/remote/AuthApi | Daniel Diab |
| Verify email | After registering, the user types the code sent to their email, and can ask for a new one | views/screens/auth/VerifyEmailScreen, views/screens/auth/EmailCodeFields, viewmodel/AuthViewModel | Daniel Diab |

# Features Implemented, by Sprint

## Kotlin App

Sprint 2 and Sprint 3 features are still in the app. Full tables: [Sprint 2](./Sprint-2) and [Sprint 3](./Sprint-3).

**Sprint 2** (summary): login, Home, search with filters, product detail, 4-step sell flow, seller profile, bottom navigation and light/dark theme (Daniel Diab); in-app chat and meeting-point proposal, Views 09 and 10 (Carla González Mina); smart alerts, exchange completion and mutual rating, cart and checkout, Views 11 and 12 (Santiago Bernal); analytics tracking, offline event queue and crash capture (Daniel Diab).

**Sprint 3** (summary, 36 features): offline Home, publishing, chats, exchange steps, wishlist, notifications, Seller Hub and cart; real backend chat, orders, ratings and wishlist; registration and input validation; two-level photo cache; server-side Smart Matching; MVVM restructure; BQ13 and BQ14 dashboard pages.

**Sprint 4:**

| # | Feature | What it does | Files | Author |
|:-:|---|---|---|---|
| 1 | Forgot password (new view) | See New Views | views/screens/auth/ForgotPasswordScreen | Daniel Diab |
| 2 | Verify email (new view) | See New Views | views/screens/auth/VerifyEmailScreen | Daniel Diab |
| 3 | Crash reporting with Firebase Crashlytics (BQ1) | Crashes reach Crashlytics tagged with the screen, the feature and the user id; analytics events are left as breadcrumbs | model/analytics/CrashTelemetry, model/analytics/Analytics, CampusSwapApplication, build.gradle.kts | Daniel Diab |
| 4 | Lifecycle-aware polling (MO1) | Chats, inbox and unread badge stop polling off screen, in the background and offline | views/components/WhileVisible, viewmodel/ChatViewModel, viewmodel/ConversationsViewModel, views/navigation/CampusSwapApp | Daniel Diab |
| 5 | Batched, idempotent analytics upload (MO2, MO3) | One request per upload; the queue size is kept in memory | model/analytics/HttpEventSink, model/analytics/BackendEventMapper, model/analytics/EventQueue, model/remote/AnalyticsEventsApi | Daniel Diab |
| 6 | Faster Home and Search (MO4, MO6), text-cleaning rules prepared once (MO5) | See Micro-Optimizations | views/screens/home/HomeScreen, views/screens/search/SearchScreen, views/screens/product/ProductDetailScreen, viewmodel/AppViewModel, model/domain/InputValidation | Daniel Diab |
| 7 | UI/UX review fixes (FIX1–FIX5, UX1–UX7) | See the table below | See the table below | Daniel Diab |
| 8 | Major picker in registration | Choose the major from the list of Uniandes programs | model/domain/UniandesMajors, views/screens/auth/RegisterScreen | Santiago Bernal |

**Sprint 4: bugs and UX problems we found in our own review, and how we fixed them**

| # | Problem we found | What we changed | Files | Author |
|:-:|---|---|---|---|
| FIX1 | Checkout offered "GCash" and "Maya" (Philippine e-wallets) in an app priced in COP, a $10.000 "Home Delivery" with an address field, and a fixed "Suggested: Main Library". None of it reached the order, and shipping contradicted the safe campus meetup | The Delivery and Payment options are replaced by two notes that describe what really happens: the meeting point is agreed in the chat with the Campus Guardian's suggestion, and the buyer pays the seller in person (cash, Nequi or Daviplata) after checking the item. The service fee has its own row | views/screens/cart/CheckoutScreen | Daniel Diab |
| FIX2 | The cart allowed up to 5 units of one listing and showed price × quantity, but a listing is one physical item and the server reserves it once. Every tap on Home's "Add to Cart" silently raised the quantity | A listing is in the cart once or not at all; the stepper is replaced by a remove button; "Add to Cart" turns into "In cart"; old saved carts are restored with one unit per listing | viewmodel/AppViewModel, views/screens/cart/CartScreen, views/screens/home/HomeScreen | Daniel Diab |
| FIX3 | On their own listing the seller saw "Buy Now", "Add to Cart", "Chat" (with themselves) and the wishlist heart; the server answered 400 to the order | The detail screen shows "This is your listing" pointing to Messages and the Seller Hub, "You" instead of the chat button, and no heart, also on Home's cards | views/screens/product/ProductDetailScreen, views/components/ProductCard, views/screens/home/HomeScreen | Daniel Diab |
| FIX4 | One tap on the log-out icon, right next to "Add Item", signed the user out | A confirmation dialog explains that queued items stay on the phone | views/screens/profile/ProfileScreen | Daniel Diab |
| FIX5 | While the first listings loaded, Home said "No offers in this category yet." as if the marketplace were empty | While the first listings load, Home shows pulsing placeholders with the shape of the cards | viewmodel/AppViewModel, views/components/Skeleton, views/screens/home/HomeScreen | Daniel Diab |
| UX1 | The app always started dark, ignored the phone's setting and forgot the user's choice | Follows the phone's theme until the user picks one; the choice is saved on the phone | model/local/ThemeStore, MainActivity, viewmodel/AppViewModel | Daniel Diab |
| UX2 | Home's header had five icons competing with the title | The theme switch moved to the Seller Hub header | views/screens/home/HomeScreen, views/screens/profile/ProfileScreen | Daniel Diab |
| UX3 | No screen could be reloaded by hand when the signal came back | Pull to refresh on Home, Messages, Notifications and the Seller Hub; the spinner lasts as long as the real reload | views/components/PullToRefresh and the four screens | Daniel Diab |
| UX4 | The banner was a fixed "Weekly Deal: save up to 70%" with nothing behind the number | The banner shows how many listings match the user's alerts (with "See matches"), or how many were published this week | views/screens/home/HomeScreen | Daniel Diab |
| UX5 | "Recommended" was listings 2–4 of the feed, the same for everyone, and "Current Offers" were really the newest listings | Recommended is ranked by the user's active alerts, saved courses and saved categories (covered by unit tests); "Current Offers" is renamed "New listings" | model/domain/Recommendations, views/screens/home/HomeScreen | Daniel Diab |
| UX6 | In Login the keyboard showed a plain return key in both fields | "Next" moves from email to password, and "Done" logs in | views/screens/auth/LoginScreen | Daniel Diab |
| UX7 | Icon descriptions such as "Toggle wishlist" did not say what a tap does | They now say "Save to wishlist" / "Remove from wishlist", "Switch to light theme", "Remove … from the cart", and placeholders are announced as "Loading" | views/components/ProductCard, views/screens/product/ProductDetailScreen, views/screens/profile/ProfileScreen, views/screens/cart/CartScreen, views/components/Skeleton | Daniel Diab |

# Implemented Business Questions (BQs)

## Kotlin App

### BQ 1. In which screens and features of the app do crashes happen most often, and on which OS versions and device models?

**Author:** Daniel Diab

**Type:** 1, app telemetry.

**Rationale:** It tells the team where to debug first and which devices to prioritize in testing. The team decided that crashes are answered in Firebase Crashlytics, not in our backend. Until this sprint the Android app had no Firebase: its crashes stayed in a local file and BQ1 could not be answered for Android. Crashlytics already groups each crash by OS version and device model. The app adds what Crashlytics can't know by itself. Every time the user changes screen, the app tells Crashlytics which screen it is (for example "chat") and which feature it belongs to (sign-in, browsing, publishing a listing, checkout, chat, meeting point, exchange and rating, smart matching, or Seller Hub). It also records an anonymous user id (never the email) and the last steps the user took, so each crash report shows what happened right before it. In the Crashlytics console, crashes can be filtered and counted by screen, by feature, by OS version and by device model. Firebase is only switched on when the project has its Firebase configuration file, so teammates without it can still build and run the app.

# Eventual Connectivity Strategies

## Kotlin App

The Sprint 3 strategies (EC1–EC17) still apply; see [Sprint 3](./Sprint-3). Added in Sprint 4:

| Strategy | Where | Why | Sprint | Author |
|---|---|---|---|---|
| Wait for the network instead of polling offline | Chat, inbox and unread badge | Offline, a loop that retries every 5–15 s only drains battery. It now shows the saved copy once, waits until the phone is online again, and then refreshes right away | 4 | Daniel Diab |
| Upload that can be safely repeated | Analytics events | A batch sent again after a lost response or a crash is stored only once by the server, so a bad connection never duplicates BQ data | 4 | Daniel Diab |
| Crash reports stored and sent later | Crashlytics (BQ1) | A crash on campus without signal is saved on the phone and uploaded the next time the app opens with a connection | 4 | Daniel Diab |
| Reload by hand | Pull to refresh on Home, Messages, Notifications and the Seller Hub | When the signal comes back the user can reload right away instead of waiting for the next automatic update. Offline the reload ends quickly and the saved copy and its offline banner stay | 4 | Daniel Diab |

# Local Storage Strategies

## Kotlin App

The Sprint 3 storage (Room, DataStore, files, cache) is unchanged; see [Sprint 3](./Sprint-3). Added in Sprint 4:

| Type | What is stored | Tool | Feature | Sprint | Author |
|---|---|---|---|---|---|
| Local > Private > Preferences | The theme the user picked (dark or light); nothing saved means "follow the phone" | Jetpack DataStore | UX1 | 4 | Daniel Diab |
| Local > Private > Files | Crash reports waiting to be uploaded | Firebase Crashlytics | BQ1 | 4 | Daniel Diab |
| Local > Private > Files (change) | The pending analytics events file is read only once to know its size, and only in part when uploading | App-specific files | MO3 | 4 | Daniel Diab |
| Local > Private > Preferences (change) | Saved carts are restored with one unit per listing | Jetpack DataStore | FIX2 | 4 | Daniel Diab |

# Multi-Threading / Concurrency Strategies

## Kotlin App

The Sprint 3 strategies (dispatchers, single shared downloads, mutual exclusion, WorkManager, parallel uploads) still apply; see [Sprint 3](./Sprint-3). Added in Sprint 4:

| Strategy | Where | Why | Sprint | Author |
|---|---|---|---|---|
| Background work tied to the screen's lifecycle | Chat, Messages, Seller Hub and the unread badge | The automatic updates stop when the screen is not visible and start again when it comes back, instead of running for as long as the app is alive | 4 | Daniel Diab |
| Waiting for the network without busy polling | The automatic updates of chat and inbox | While offline, the task sleeps without using a thread until the network returns, with no retries in between | 4 | Daniel Diab |
| Parallel reloads | Pull to refresh on Home (listings and notifications) and the Seller Hub (orders and reviews, then messages) | The reloads run at the same time, and the spinner waits until all of them finish | 4 | Daniel Diab |
| Session changes handled off the main thread | Crash reporting setup | Keeps the crash reports linked to the signed-in user without slowing the screen | 4 | Daniel Diab |
| Thread-safe counter | Analytics queue size (MO3) | The crash handler and the analytics uploader can both add events at the same time; the counter is changed under the same lock as the file, so it never gets out of sync | 4 | Daniel Diab |

# Caching Strategies

## Kotlin App

The Sprint 3 caches (Room listings, two-level photo cache, saved server responses) still apply; see [Sprint 3](./Sprint-3). Added in Sprint 4:

| Where | Strategy | Tool | Why | Sprint | Author |
|---|---|---|---|---|---|
| Home's new listings, recommendations, featured sellers and banner counts; Search results; related items | Keep the last result and recalculate it only when its data changes | Jetpack Compose derived state | Redraws for unrelated reasons reuse the last result instead of recalculating it | 4 | Daniel Diab |
| Analytics queue size | Keep the count in memory and update it when events are added or sent | In-memory counter | Avoids reading the whole file every time an event is recorded | 4 | Daniel Diab |
| Text-cleaning rules for input fields and icons | Prepare once, reuse | Kept in memory for the whole app | Avoids building the same rules again on every key | 4 | Daniel Diab |
