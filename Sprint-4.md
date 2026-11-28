# Ethics video
[dame click uwu](https://uniandes-my.sharepoint.com/:v:/g/personal/a_boteror_uniandes_edu_co/IQAqbVyVR1xmRJG1lYdeRyW1AfwYZWmPyOJS1HQ8KBQcF34?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=G3xOms)

# Introduction

In this sprint we focused on making CampusSwap faster, lighter and more polished, and on closing the business questions that were still open. Each app applied micro-optimizations and measured their impact before and after with a profiling tool, so every change is backed by evidence and not only by intuition. Every teammate built a new view, we implemented new business questions from the Sprint 1 list, and we reviewed the apps' UI and UX to fix the bugs and rough edges we found. All the features from Sprints 2 and 3 are still in place, and the connectivity, storage, multi-threading and caching strategies added in this sprint are listed apart from the ones of earlier sprints.

# Value Proposition: Promised vs Delivered

CampusSwap is a peer-to-peer marketplace where university students buy, sell and exchange course materials (books, calculators, lab equipment) with other students on the same campus, meet at safe campus points, and pay fair prices.

## Kotlin App

| Promise | How the app delivers it | Evidence |
|---|---|---|
| Find the material you need for a course, quickly | Search with category, condition, price and course filters; "New listings" by category; "Recommended" ranked by the user's alerts, saved courses and categories; wishlist | Sprint 2 features; Sprint 4 UX5; BQ2 dashboard (listings opened before contacting a seller) |
| Get notified when what you want is published | Server-side Smart Matching: alerts live on the backend, which notifies matching students even if their phone is offline. Home's banner shows how many listings match the user's alerts | Feature 17 (Sprint 3); Sprint 4 UX4; BQ7 dashboard |
| Exchange safely on campus | Campus map with ranked safe meeting points, "Popular now" from real exchanges, Campus Guardian, GPS check-in, mutual ratings. Checkout now says plainly that the exchange and the payment happen in person at a monitored point. My meetups lists every agreed and pending meetup in one place, also offline | Views 09–12; Sprint 4 FIX1 and My meetups view; BQ12 heat map; BQ14 review sentiment; BQ16 dashboard (share of agreed meetups that end in an exchange, per point and hour) |
| Fair prices | Price variation of the same item across sellers, faculties and condition | BQ9 dashboard (median price and spread per item); feeds the planned AI price estimation |
| Works on unreliable campus Wi-Fi | 17 eventual-connectivity scenarios, plus pull to refresh when the signal comes back | Sprint 3 wiki (EC1–EC17); Sprint 4 UX3 |
| A stable app | Crashes reported with screen and feature (BQ1); micro-optimizations that cut background network use and repeated work | Micro-optimizations and BQ1 in this page |

**Revenue model.** Every order pays a fixed service fee of $2.000 COP on top of the item price, shown as its own row in the Cart and Checkout summaries. The data collected for BQ9 (prices by item, faculty and condition) and BQ12 (exchange density by place and hour) is the type 4 asset: aggregated and anonymised, it supports a premium "fair price" estimate for sellers and campus-level insights.

**Promised vs delivered.** The core of the promise is delivered: students find course materials from other students on their campus, get notified when something they want is published, agree on a safe campus meeting point, confirm the exchange with GPS and rate each other, and the app keeps working on unreliable Wi-Fi. Three things changed along the way. Smart Matching moved from the phone to the server, so a match is never lost when the interested student's phone is off or offline. Payment happens in person at the meetup instead of inside the app, which is what students already do and keeps the exchange simple. And the recommendations on Home now use what each student told the app they want (alerts, saved courses and categories). The AI price estimation is not shown in the app yet; BQ9 already collects and answers the price data it needs.



### Flutter App

| Promise | How the app delivers it | Evidence |
|---|---|---|
| Find the material you need for a course, quickly | Search with category, condition, max price and sort strategies; "Current Offers" & "Recommended" feeds on Home; recent searches persisted offline in Hive; wishlist with O(1) lookup | Sprint 2 features; Sprint 3 offline Home/Search; Sprint 4 MO4 |
| Know whether a seller is trustworthy before meeting | Public Seller Profile screen (average rating, review count, active/sold counts, top 3 "Buyers say" tags, 5-to-1 star breakdown, all buyer reviews, and live BQ 17 campus reputation benchmark) | Sprint 4 New View (`SellerProfileScreen`); BQ 17 (`/analytics/seller-reputation/`) |
| Exchange safely on campus | Safe campus meeting-point planner with GPS ranking, class-schedule free-slot suggestions, meeting proposal cards inside chat, two-sided exchange completion, and mutual ratings | Sprint 2–3 meetup & exchange flows; BQ 4 & BQ 12 |
| Fair prices & faster sales | Smart Listing AI photo classification, fair-price estimation from completed sales, Listing Health Advisor (BQ 10), average ticket (BQ 15), category demand (BQ 6), and time-to-sell insight (BQ 11) | Sprint 2–3 Smart Listing & Seller Hub; Sprint 4 BQ 6 & BQ 17 |
| Works on unreliable campus Wi-Fi | SQLite `cached_responses` + `seller_profiles` (30-seller cap) + outbox queues (`pending_messages`, `pending_listings`, `pending_actions`), automatic sync on reconnect, pull-to-refresh, and clear offline banners | Sprint 3 EC1–EC14; Sprint 4 `SellerProfileScreen` offline fallback & auto-reload |
| A fast, lightweight app | Background isolates (`Isolate.run` / `compute`), lifecycle-aware sync & chat polling, memoized list & search projections, bounded thumbnail memory/disk caches, and in-memory LRU caching | Micro-optimizations MO1–MO6 in this page |

**Promised vs delivered.** The Flutter app delivers the core peer-to-peer CampusSwap loop promised in Sprint 1: students sign in with their `@uniandes.edu.co` account (with optional biometric Quick Unlock), browse and filter course materials, check seller reputation and reviews before messaging, negotiate and confirm a safe campus meeting point using their class schedule, complete the exchange in person (cash, Nequi, or Daviplata), and rate each other. Two scope adjustments happened along the way: in-app payment processing was replaced by in-person payment at monitored campus meeting points to match real student behavior, and analytics dashboards live in the shared Django analytics service (`analytics-back-end`) while key actionable insights (BQ 4, BQ 6, BQ 10, BQ 11, BQ 12, BQ 15, BQ 17) are surfaced directly inside the Flutter screens where buyers and sellers make decisions.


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
| MO7 | Listing photos are decoded directly to their final size, releasing each bitmap afterward | Memory profiler (live native memory) + CPU profiler (System Trace) | Native memory increase when adding 5 gallery photos; execution time of `ListingPhotoStore.shrink` | Santiago Bernal |
| MO8 | Alert matches are calculated once per change and executed on a background thread | CPU profiler (System Trace) | Total execution time and thread used by the `Alerts.match` section with a fixed scenario | Santiago Bernal |
| MO9 | Seller Hub does not clear and repopulate its lists when the server returns unchanged data | CPU profiler (System Trace) | `SellerHub.replaceLists` section and `Compose:recompose` execution time across 5 pull-to-refresh operations | Santiago Bernal |
| MO10 | The campus map is built once and only the selected point is redrawn | System Trace (`atrace`) | Time of the `CampusMap.draw` section when opening the meeting point screen and when picking another point | Carla González Mina |
| MO11 | The chat thread is saved and marked as read only when something changed | System Trace (`atrace`) | Disk writes and read requests in 60 s with a chat open and nothing new | Carla González Mina |
| MO12 | The campus map is loaded off the main thread, before the screen opens | System Trace (`atrace`) | Thread and main-thread time of `CampusGeometry.read` the first time the map opens | Carla González Mina |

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

### MO7. Decode listing photos straight to their final size

**Problem.** When adding a photo from the camera or gallery, `ListingPhotoStore.shrink` resized it to a maximum of 1600 px on the longest side in two steps. It first decoded the image using `inSampleSize` to 1600–3200 px (e.g., 4000×3000 → 2000×1500, ≈12 MB) and then created a second bitmap at 1600×1200 (≈7.7 MB). Both bitmaps remained in memory simultaneously, using approximately 20 MB per photo while waiting for the garbage collector.

**What we changed.** The decoder now produces the final size directly using `inSampleSize` + `inDensity`/`inTargetDensity`, creating only one bitmap. A second bitmap is created only when rotation is required (EXIF); in that case, the first bitmap is immediately released using `recycle()`. The final bitmap is also released after compression. The output remains the same 1600 px JPEG at quality 85.

**How we measured it.** Samsung SM-S931B. We opened the app, navigated to Sell, and added the same 5 gallery photos one at a time in the same order. Memory Profiler (View Live Telemetry) was used to measure Native memory before the first photo and at the peak after the fifth. System Trace was used to measure the total execution time of `ListingPhotoStore.shrink`.

### MO8. Calculate alert matches off the main thread, only when the underlying data changes

**Problem.** `alertMatches` was a getter that iterated through all active alerts and the entire catalogue (`filter` + `flatMap` + `distinctBy` + `sortedBy`) every time it was accessed, always on the main thread. Home (banner), Notifications, Wishlist, and Alerts accessed it during every recomposition. In the trace, the only caller was `Compose:recompose`, meaning matches were recalculated because the UI was redrawn, not because the underlying data had changed. Each Alerts card also performed another full iteration to count its matches (`matches.count { … }`).

**What we changed.** Added `findAlertMatches` (`model/domain/AlertMatching`), which produces the same result in a single pass per alert without creating intermediate lists, with 3 unit tests (`AlertMatchingTest`). `AppViewModel` now calculates matches using `snapshotFlow` + `collectLatest` on `Dispatchers.Default`, only when alerts, the catalogue, the user, or reservations change. A new change cancels any previous calculation still in progress. The match count for each alert is also calculated together with the matches (`matchCountByAlert`).

**How we measured it.** Samsung SM-S931B, System Trace, `Alerts.match` section, Bottom Up (total time across all calls). The before measurement was taken with only the `trace("Alerts.match")` marker added to the old getter, and the after measurement with the same marker inside the new background calculation. The test scenario used 3 active alerts ("Stewart", "Casio", and the Textbooks category): open Alerts, disable and enable each alert (6 taps), open and close the form twice, and navigate through Home → Notifications → Wishlist → Alerts.

### MO9. Avoid unnecessary Seller Hub list updates

**Problem.** `loadOrders` uses a cache-then-network approach: it emits the cached data first and then the server response. Each emission triggered `clear()` + `addAll()` on the purchase and sales lists. `loadMyReviews` did the same with reviews. Even when the server returned unchanged data, each list was cleared and repopulated, causing two state changes. As a result, the entire Seller Hub was redrawn every time the screen was opened or pull-to-refresh was triggered, and the list briefly appeared empty.

**What we changed.** Added `replaceIfChanged`, which compares the new list with the currently displayed list and does nothing if they are identical. When changes are detected, the list is replaced in a single snapshot using `Snapshot.withMutableSnapshot`, ensuring that the UI never sees an empty list.

**How we measured it.** Samsung SM-S931B, System Trace. Layout Inspector could not load the component tree on this device (a compose.ui 1.7.0 warning was displayed), so a trace marker named `SellerHub.replaceLists` was used around the replacement operation. The before measurement was taken with the marker around the old `clear()`/`addAll()` operations, and the after measurement with the marker inside `replaceIfChanged`, so it only appears when a replacement actually occurs. The test scenario consisted of opening Seller Hub and performing pull-to-refresh 5 times.

### MO10. Build the campus map once and redraw only the selected point

**Problem.** The meeting point screen draws the real campus: green areas, water, every street segment and every building, read from `campus_buildings.json`. `CampusMap` rebuilt all of it on every redraw, creating a new `Path` for each green area, water body and building and calling `drawLine` once per street segment. The map redraws every time the ranking, the "Popular now" badges or the selected point change, so picking another point repainted the whole campus only to move a dashed line and a circle.

**What we changed.** The campus is drawn in its own layer (`graphicsLayer`) with `drawWithCache`, so its paths are built once per map size and reused while the size does not change. The modifier is kept with `remember`, so the cache survives recompositions. Streets are now one path per street type instead of one line per segment, and the strokes are created once. The selection (dashed line and circle) is drawn on top of that layer, so picking another point only redraws the selection.

**How we measured it.** System Trace recorded with `atrace` (app sections enabled for `com.campusswap.app`) on an Android 34 emulator (Pixel 6 profile), with the same signed-in account and the same chat in both builds. The first commit of the branch (338bc7c) only adds the `CampusMap.draw` section around the old drawing, and the before build is that commit. The after build is 9b6a3e8, which keeps `CampusMap.draw` and adds `CampusMap.buildPaths` and `CampusMap.drawSelection`. Each run starts the app from scratch, opens the chat and then the meeting point screen, and then picks another point 30 times (Mario Laserna lobby, Plazoleta Lleras and Santo Domingo lobby, 10 rounds). Three runs per build.

| Scenario | Before (338bc7c) | After (9b6a3e8) |
|---|---|---|
| Open the meeting point screen | Campus drawn 2 times: 30.4 / 29.8 / 29.2 ms in total | Paths built once (2.9 / 3.1 / 3.1 ms) and drawn once (1.7 / 1.8 / 1.7 ms) |
| Pick another point, 30 times | Campus redrawn 30 times: 205.0 / 205.5 / 203.7 ms in total (6.8 ms each on average) | Campus not redrawn; only the selection, 30 times: 1.7 / 1.3 / 1.3 ms in total (0.04–0.06 ms each) |

Picking another point went from about 205 ms of drawing to about 1.5 ms (99% less), and opening the screen from about 30 ms to about 4.8 ms.

Profiling log, picking another point (run 1). Before, every tap draws the whole campus:

```
.campusswap.app-5357 (5357) [001] 978.258085: tracing_mark_write: B|5357|CampusMap.draw
.campusswap.app-5357 (5357) [002] 978.711683: tracing_mark_write: B|5357|CampusMap.draw
.campusswap.app-5357 (5357) [000] 979.162935: tracing_mark_write: B|5357|CampusMap.draw
CampusMap.draw: count=30 total_ms=204.96 avg_ms=6.83 max_ms=10.97
```

After, every tap only draws the selection:

```
<...>-6877 (6877) [001] 1158.661702: tracing_mark_write: B|6877|CampusMap.drawSelection
<...>-6877 (6877) [001] 1159.092478: tracing_mark_write: B|6877|CampusMap.drawSelection
<...>-6877 (6877) [001] 1159.549800: tracing_mark_write: B|6877|CampusMap.drawSelection
CampusMap.draw: count=0
CampusMap.drawSelection: count=30 total_ms=1.72 avg_ms=0.06 max_ms=0.43
```

<img src="images/sprint4-carla/mo10-after.png" width="260" alt="Meeting point screen with the campus map after MO10">

### MO11. Save the chat thread and mark it as read only when something changed

**Problem.** While a chat is open, the app asks the server for the thread every 5 seconds. On every answer it serialized the whole thread and wrote it again in Room (`cached_responses`), and it sent `PATCH /chatrooms/:id/read`, even when nothing had changed and there was nothing unread. A chat left open for a minute meant 12 disk writes and 12 extra requests that each wake up the radio.

**What we changed.** `ChatRepository` keeps in memory the last thread it saved for each user and conversation, and writes to Room only when the new answer is different. It also remembers whether the other student left unread messages in the last answer, and `markRead` only calls the server when there are some. Unit tests check both rules (`ChatRepositoryTest`).

**How we measured it.** System Trace with `atrace` on the Android 34 emulator, with the sections `Chat.saveThread` and `Chat.markRead` (`traceAsync`) in both builds. The before build is `main` with only those two sections added; the after build is the branch. The buyer's account opens the conversation from Messages and leaves it open for 60 seconds without new messages.

| In 60 s with the chat open and nothing new | Before | After |
|---|---|---|
| Thread written to Room (`Chat.saveThread`) | 11 times, 22.1 ms | 0 |
| `PATCH /chatrooms/:id/read` (`Chat.markRead`) | 11 requests, 524 ms each on average | 0 |

When the seller answers while the chat is open (after build, 30 s), the thread is saved only when it really changes (new message and read marks, 3 times) and the room is marked as read once.

```
before
.campusswap.app-5390 (5390) [003] 328.233624: tracing_mark_write: S|5390|Chat.saveThread|0
.campusswap.app-5390 (5390) [003] 328.235779: tracing_mark_write: F|5390|Chat.saveThread|0
.campusswap.app-5390 (5390) [003] 328.236912: tracing_mark_write: S|5390|Chat.markRead|0
.campusswap.app-5390 (5390) [003] 328.562314: tracing_mark_write: F|5390|Chat.markRead|0
Chat.saveThread: count=11 total_ms=22.12 avg_ms=2.01
Chat.markRead: count=11 total_ms=5768.41 avg_ms=524.40

after
Chat.saveThread: count=0
Chat.markRead: count=0
```

### MO12. Load the campus map off the main thread, before the screen opens

**Problem.** The first time the meeting point screen opened, `CampusMap` read and parsed `campus_buildings.json` (81 KB) and projected every point of the campus inside `remember`, on the main thread, while the screen was drawing its first frame.

**What we changed.** `CampusGeometry.shapes` reads, parses and projects the campus on `Dispatchers.Default` and keeps the result in memory. The map uses `produceState`, so it draws the campus as soon as it is ready and the rest of the screen never waits for it. The chat starts that loading as soon as it opens, because the meeting point screen is opened from the chat, so the campus is usually ready before the student taps "Propose Meeting Point".

**How we measured it.** System Trace with `atrace` on the Android 34 emulator, section `CampusGeometry.read` in both builds and `CampusGeometry.project` in the after build. Each run starts the app from scratch, opens the conversation from Messages and then the meeting point screen. Three runs per build.

| First time the map is opened | Before | After |
|---|---|---|
| Thread that reads the campus | Main thread (`.campusswap.app`) | Background thread (`DefaultDispatcher`) |
| Main thread time reading the campus | 67.0 / 63.7 / 65.7 ms | 0 ms |
| When it is read | When the map is drawn (+21.1 s, same moment as the first draw) | While the chat is open (+14.5 s), 6.6 s before the map is drawn |

```
before
.campusswap.app-6109 (6109) [001] 593.865530: tracing_mark_write: B|6109|CampusGeometry.read
CampusGeometry.read: count=1 total_ms=63.65 threads=['.campusswap.app']

after
DefaultDispatch-6789 (6764) [001] 671.019470: tracing_mark_write: B|6764|CampusGeometry.read
DefaultDispatch-6789 (6764) [001] 671.106411: tracing_mark_write: B|6764|CampusGeometry.project
CampusGeometry.read: count=1 total_ms=86.86 threads=['DefaultDispatch']
CampusGeometry.project: count=1 total_ms=2.60 threads=['DefaultDispatch']
```



## Flutter App

**How we measured.** Every optimization was profiled with **Flutter DevTools** on an Android emulator (API 37, x86_64), with the app built in `--profile` mode and signed in with the same test account in both runs. To compare the same code with and without each optimization, we added a profiling switch: the "before" build is run with `--dart-define=MO_BEFORE=true`, which puts each optimization back to the behaviour it had before, and the "after" build is the code of `main`. Both builds have the same DevTools Timeline markers (`AnalyticsSync.pass`, `copPrice.compileRegExp`, `ResponseCache.write`, `MeetingPlanner.rank`, `Account.sortOrders`, …), so the screenshots show the number of times each piece of work ran in the same user flow. The emulator makes times less reliable than on a phone, so we compare **counts** (passes, isolates, requests, writes) and give times only as a reference.

| # | Optimization | Tool | What we compare | Author |
|:-:|---|---|---|---|
| MO1 | Keep the analytics queue size in memory, skip empty passes, and pause sync in background | Flutter DevTools (Performance → Timeline Events) | Sync passes and isolates started during 2 min idle on Home | Angie Gutiérrez |
| MO2 | Pause chat polling when the app moves to `AppLifecycleState.paused` | Flutter DevTools (Network) | HTTP requests during 70 s in background with a chat open | Angie Gutiérrez |
| MO3 | Compile the `copPrice` `RegExp` once and memoize the Seller Hub lists | Flutter DevTools (Performance → Timeline Events) | `RegExp` compilations with a chat open 60 s and when opening the Seller Hub | Angie Gutiérrez |
| MO4 | O(1) `Set<String>` wishlist lookup and memoized `filteredSearchResults` in `MarketplaceViewModel` | Benchmark (`test/sprint4_sabrina_micro_optimizations_test.dart`) | Filter/sort runs and time across 50 rebuilds (500 listings); 10,000 `isFavorite()` checks | Sabrina Noguera |
| MO5 | Fixed thumbnail decode (`360 px`) and disk (`720 px`) limits across the feeds | Flutter DevTools (Logging: image cache size) | Decoded photo memory on Home | Sabrina Noguera |
| MO6 | Single-pass `O(R + L)` Seller Profile aggregation offloaded to `Isolate.run` | Benchmark (`test/sprint4_sabrina_micro_optimizations_test.dart`) | Aggregation time (500 reviews + 200 listings) and UI-isolate time | Sabrina Noguera |
| MO7 | Saved chat and inbox answers are not rewritten to SQLite when nothing changed | Flutter DevTools (Timeline: `ResponseCache.write`) + benchmark | SQLite writes with a chat open 60 s | Andrés Botero |
| MO8 | The meeting planner skips the background ranking when nothing that affects it changed | Flutter DevTools (Timeline: `MeetingPlanner.rank`) + benchmark | Ranking isolates started for 10 taps on hours | Andrés Botero |
| MO9 | Purchases, sales and the chat header's order are filtered and sorted once per orders update | Flutter DevTools (Timeline: `Account.sortOrders`) + benchmark | Sorts with a chat open 60 s; time of 1000 rebuilds | Andrés Botero |

The screenshots are the DevTools Timeline Events view with the marker typed in its search box: the counter on the right of the box (`0 / 16`) is the number of times the marker appears in the recording, and each yellow mark on the time axis is one of them.

### MO1. Skip empty analytics sync passes, keep the queue count in memory, and pause in background

**Author:** Angie Gutiérrez

**Problem.** `AnalyticsSyncService` fired a 30 s `Timer.periodic` for the whole life of the app. Every tick read the pending-events file from disk and started worker isolates (`Isolate.run`), even with an empty queue or with the app in the background.

**What we changed.** The number of queued events is counted once at startup and then kept in memory: every append adds one, every accepted batch subtracts its size. A tick with nothing queued returns at once, without touching the disk or starting an isolate. The timer stops on `AppLifecycleState.paused` and starts again on `resumed`.

```dart
// lib/model/services/analytics_sync_service.dart
/// What the periodic timer runs: nothing at all while the queue is empty.
Future<void> onTick() => _flushIfQueued();

Future<void> _flushIfQueued() async {
  if (_pendingCount == 0) return;
  ...
}

/// The app went to the background: no timer wakes the CPU. The queue and its count stay.
void pause() => _cancelTimer();
```

**How we measured it.** DevTools Timeline, 2 minutes idle on Home with no pending events. Markers: `AnalyticsSync.pass` (one sync pass) and `AnalyticsSync.spawnIsolate` (one worker isolate).

| 2 min idle on Home, empty queue | Before | After |
|---|---|---|
| Sync passes (`AnalyticsSync.pass`) | 4 (one every 30 s, 44 ms each on average) | 0 |
| Worker isolates started | 8 | 0 |

Before: 12 matches (4 passes + 8 isolates), one group every 30 s.

<img src="images/sprint4-flutter/mo1-before.png" width="700" alt="DevTools timeline before MO1: 12 AnalyticsSync events in 2 minutes">

After: no match in the same 2 minutes.

<img src="images/sprint4-flutter/mo1-after.png" width="700" alt="DevTools timeline after MO1: 0 AnalyticsSync events in 2 minutes">

### MO2. Pause chat polling on `AppLifecycleState.paused`

**Author:** Angie Gutiérrez

**Problem.** `main.dart` only listened to `AppLifecycleState.resumed`, so `ChatViewModel` kept polling the server every 4 s when the student sent the app to the background with a conversation open.

**What we changed.** `paused` is now passed to `ChatViewModel`, which cancels the polling timer at once, and `resumed` restarts it and refreshes the conversation right away.

```dart
// lib/main.dart
case AppLifecycleState.paused:
  // Background: no analytics timer and no chat polling wake the phone up.
  _deps.analyticsSync.pause();
  _appState.appPaused();          // -> chats.pauseForBackground()
case AppLifecycleState.resumed:
  _deps.analyticsSync.resume();
  _appState.appResumed();         // -> chats.resumeFromBackground(), refreshes now
```

**How we measured it.** DevTools Network view, with a chat open, then the app sent to the background (Home button) for 70 s.

| 70 s in background with a chat open | Before | After |
|---|---|---|
| HTTP requests to the back-end | 18 (one every 4 s) | 0 |

Before, the app kept polling every 4 s in the background. Android cut its network access after a few seconds, so most of those requests ended in `Error`, but each one still woke the app and tried to use the radio.

<img src="images/sprint4-flutter/mo2-before.png" width="460" alt="DevTools Network before MO2: requests every 4 s in background">

After, no request during the 70 s:

<img src="images/sprint4-flutter/mo2-after.png" width="460" alt="DevTools Network after MO2: no requests in background">

As soon as the app came back to the foreground, the conversation was refreshed right away:

<img src="images/sprint4-flutter/mo2-after-resume.png" width="460" alt="DevTools Network after MO2: requests start again on resume">

### MO3. Compile the `copPrice` regex once and avoid redundant filtering in the Seller Hub `build()`

**Author:** Angie Gutiérrez

**Problem.** `copPrice` in `formatters.dart` created a new `RegExp` on every call, and it is called for every price on screen, on every rebuild. `seller_hub_screen.dart` ran `.where().take()` filters inside `build()`.

**What we changed.** The `RegExp` is a `static final`, compiled once for the whole app, and the Seller Hub lists (`SellerHubLists`) are recomputed only when the user or one of the source lists changes.

```dart
// lib/view/widgets/formatters.dart
abstract final class _Patterns {
  /// Each position followed by a whole number of digit triples: where a thousands dot goes.
  static final RegExp thousands = RegExp(r'\B(?=(\d{3})+(?!\d))');
}

String copPrice(double amount) {
  final digits = amount.round().toString();
  final grouped = digits.replaceAllMapped(_Patterns.thousands, (_) => '.');
  return '\$$grouped COP';
}
```

**How we measured it.** DevTools Timeline with the marker `copPrice.compileRegExp` (one per `RegExp` compiled). The chat header shows the listing's price and rebuilds on every poll.

| Flow | Before | After |
|---|---|---|
| Chat open 60 s (16 polls) | 16 `RegExp` compiled | 0 |
| Open the Seller Hub and scroll it for 30 s | 8 `RegExp` compiled | 0 |
| Seller Hub list filters (`SellerHub.updateLists`) | 1 pass when the screen opens | 1 pass when the screen opens |

The Seller Hub lists were filtered once in both builds: in this flow nothing made the Seller Hub rebuild after it opened (scrolling does not rebuild it), so the memo had nothing to save. It only avoids work when the Seller Hub rebuilds for another reason while its lists stay the same.

Before, with the chat open 60 s:

<img src="images/sprint4-flutter/mo3-chat-before.png" width="700" alt="DevTools timeline before MO3: 16 copPrice RegExp compilations in 60 s">

After, same flow:

<img src="images/sprint4-flutter/mo3-chat-after.png" width="700" alt="DevTools timeline after MO3: 0 copPrice RegExp compilations in 60 s">

### MO4. O(1) `Set<String>` wishlist lookup and memoized `filteredSearchResults` in `MarketplaceViewModel`

**Author:** Sabrina Noguera

**Problem.** `MarketplaceViewModel.isFavorite(materialId)` scanned `_wishlist.any((w) => w.materialId == materialId)` linearly (`O(W)`) for every product card rendered on Home, Favorites and Material Detail. At the same time, `filteredSearchResults` re-ran `.where(...).toList()` and `_searchSort.sort(list)` from scratch on every getter read, even when neither `_materials` nor any filter or sort parameter had changed.

**What we changed.** A lazily built `Set<String>? _wishlistIdsCache` in `MarketplaceViewModel` (cleared by `_setWishlist()` whenever `_wishlist` changes) turns `isFavorite()` into an `O(1)` hash lookup. `filteredSearchResults` is memoized by `(identical(_materials), _searchQuery, _searchCategory, _searchCondition, _maxSearchPrice, _searchSort.id)`, uses a single loop and returns an unmodifiable cached list.

```dart
// lib/view_model/marketplace_view_model.dart
bool isFavorite(String materialId) =>
    (_wishlistIdsCache ??= {for (final w in _wishlist) w.materialId}).contains(materialId);
```

**How we measured it.** `test/sprint4_sabrina_micro_optimizations_test.dart` (run with `flutter test`):
- **Search filtering and sorting (50 consecutive reads over 500 listings):** before **67.54 ms** (50 filter+sort runs); after **20.12 ms** (1 run), 70.2% faster.
- **`isFavorite()` (10,000 lookups: 500 cards × 20 rebuilds, 150 wishlist items):** before **65.37 ms** (linear scan); after **7.11 ms** (`Set` lookup), 9.2× faster.

In DevTools we could not show this one on a real flow: the Search screen filters on the server, so no screen reads `filteredSearchResults`, and the test account's wishlist had only a few items, so the `isFavorite()` lookups took a few microseconds in both builds.

### MO5. Fixed thumbnail memory (`360 px`) and disk (`720 px`) limits across the feed screens

**Author:** Sabrina Noguera

**Problem.** Only `SearchScreen` passed `memCacheWidth` and `maxWidthDiskCache` to `CachedPhoto`. The other thumbnail feeds (Home's Current Offers and Recommended rows, Favorites, Seller Hub and Seller Profile) left `maxWidthDiskCache` unset, so a full-resolution camera photo was saved to disk at full size, for 58–110 px thumbnails.

**What we changed.** Shared constants `CachedPhoto.thumbnailMemCacheWidth = 360` and `CachedPhoto.thumbnailDiskCacheWidth = 720` in `lib/view/widgets/cached_photo.dart`, applied to every thumbnail feed (`home_screen.dart`, `favorites_screen.dart`, `seller_hub_screen.dart`, `seller_profile_screen.dart`), while the full-screen photos on Material Detail stay sharp.

```dart
// lib/view/screens/home_screen.dart
CachedPhoto(
  imageUrl: material.primaryImageUrl,
  ...
  memCacheWidth: CachedPhoto.thumbnailMemCacheWidth,      // 360 px
  maxWidthDiskCache: CachedPhoto.thumbnailDiskCacheWidth,  // 720 px
)
```

**How we measured it.** The app writes the size of Flutter's decoded image cache (`PaintingBinding.instance.imageCache`) to the DevTools Logging view whenever it changes. Same flow in both builds: launch, Home loads its photos, scroll Home.

| Home, same photos | Before | After |
|---|---|---|
| 7 thumbnails decoded | 3.78 MB | 4.60 MB |
| 8 thumbnails decoded | 3.83 MB | 4.65 MB |

Before MO5, `CachedPhoto` already decoded each thumbnail at its size on screen times the screen density (about 160 px wide for a 60 px card on this emulator), so a 360 px decode width uses about 22% **more** decoded memory on Home, not less. What MO5 does bound is the disk copy, now at most 720 px wide; DevTools does not show the disk cache, so that part is not measured here.

Before:

<img src="images/sprint4-flutter/mo5-before.png" width="536" alt="DevTools Logging before MO5: 7 images 3.78 MB, 8 images 3.83 MB">

After:

<img src="images/sprint4-flutter/mo5-after.png" width="536" alt="DevTools Logging after MO5: 7 images 4.60 MB, 8 images 4.65 MB">

### MO6. Single-pass `O(R + L)` Seller Profile aggregation offloaded to `Isolate.run`

**Author:** Sabrina Noguera

**Problem.** Building the Seller Profile summary computes the average rating, the 5-to-1 star histogram, the top 3 "Buyers say" tags, the newest-first reviews, and the active and sold listing counts. Doing it with repeated `.where()` / `.expand()` passes on the UI isolate creates intermediate lists and can cause jank for sellers with hundreds of reviews.

**What we changed.** `aggregateSellerProfileSync` / `aggregateSellerProfileInIsolate` in `lib/core/isolates/seller_profile_aggregator.dart` make a single `O(R + L)` pass over reviews and listings (a fixed 5-slot histogram and one tag frequency map), wrapped in `Timeline.startSync('SellerProfile.aggregate')`, and run off the main thread with `Isolate.run`.

```dart
// lib/core/isolates/seller_profile_aggregator.dart
Future<SellerProfileSummary> aggregateSellerProfileInIsolate(SellerProfileAggregationInput input) =>
    Isolate.run(() => aggregateSellerProfileSync(input));
```

**How we measured it.** `test/sprint4_sabrina_micro_optimizations_test.dart` with 500 reviews and 200 listings (25 iterations):
- **Aggregation time:** multi-pass **74.06 ms** → single pass **43.38 ms** (41.4% faster).
- **Time on the UI isolate:** about **2.96 ms per call** → **0**, since the work runs in `Isolate.run`.

We could not profile it in DevTools on the emulator: the Seller Profile screen could not load the seller's reviews, because `GET /ratings/user/:id` answered 404.

### MO7. Do not rewrite the saved chat when nothing changed

**Author:** Andrés Botero

**Problem.** The open chat refreshes every 4 s and the inbox every 12 s. Every refresh went through `ResponseCache.networkFirst`, which encoded the whole answer to JSON and rewrote its row in the `cached_responses` SQLite table, even when no new message had arrived: one disk write per poll with a chat open, for the same data.

**What we changed.** `ResponseCache.save` keeps, per user and key, a fingerprint (length and hash) of the JSON last written and when. An identical answer is not written again; only the memory copy (the LRU in front of SQLite) is refreshed. The row is still rewritten when the answer changes, or when the stored one is older than 5 minutes, so the "copy saved 2h ago" age shown offline stays correct.

```dart
// lib/model/data_sources/local/response_cache.dart
final last = _lastWritten[memoryKey];
final fingerprint = (length: body.length, hash: body.hashCode);
if (last != null &&
    last.length == fingerprint.length &&
    last.hash == fingerprint.hash &&
    entry.savedAt.difference(last.writtenAt) < refreshSavedAtEvery) {
  _skippedWrites++;
  return; // same answer, written less than 5 min ago: no SQLite write
}
final task = developer.TimelineTask()..start('ResponseCache.write');
```

**How we measured it.** DevTools Timeline, marker `ResponseCache.write` (one SQLite write), with the chat open 60 s and no new message. The same window was used for MO3 and MO9.

| Chat open 60 s, nothing new | Before | After |
|---|---|---|
| Polls (`Chat.poll`) | 16 | 18 |
| SQLite writes (`ResponseCache.write`) | 16 (6.5 ms each on average) | 0 |

Before:

<img src="images/sprint4-flutter/mo7-before.png" width="700" alt="DevTools timeline before MO7: 16 ResponseCache.write in 60 s">

After (and the 18 polls of the same minute, to show the chat was refreshing the same way):

<img src="images/sprint4-flutter/mo7-after.png" width="700" alt="DevTools timeline after MO7: 0 ResponseCache.write in 60 s">

<img src="images/sprint4-flutter/chat-polls-after.png" width="700" alt="DevTools timeline after: 18 Chat.poll in the same 60 s">

The benchmark `test/sprint4_andres_benchmark_test.dart` gives the same result on a real SQLite database (15 saves of the same 80-message thread, `SELECT total_changes()`, 3 runs on `e668ac5` and `e8aa445`): **15 → 1** rows written per minute.

### MO8. Re-rank meeting points only when the result can change

**Author:** Andrés Botero

**Problem.** The meeting planner ranks the safe zones in a background isolate (`Isolate.run`) after loading, after the GPS fix, after the density answer and after every hour the student taps. Tapping another slot in the same hour, or a GPS fix at the same spot, started a new isolate whose result was identical, because the ranking only depends on the zones, the location, the density table and the **hour** of the meeting.

**What we changed.** `MeetingPlannerViewModel` remembers the inputs of the last ranking and skips the isolate when they match.

```dart
// lib/view_model/meeting_planner_view_model.dart
final last = _rankedFrom;
if (last != null &&
    identical(last.zones, inputs.zones) &&
    last.location == inputs.location &&
    identical(last.density, inputs.density) &&
    last.hour == inputs.hour) {
  _rankingsSkipped++;
  return _ranking; // same inputs: same ranking, no new isolate
}
```

**How we measured it.** DevTools Timeline, marker `MeetingPlanner.rank` (one ranking isolate started). The planner opened from the chat, then 10 taps on the free hours in a fixed order, 3 s apart: 12:00, 12:00, 12:00, 10:00, 13:00, 12:00, 12:00, 10:00, 13:00, 12:00 (on different days).

| 10 taps on free hours | Before | After |
|---|---|---|
| Ranking isolates started | 10 (one per tap) | 7 (one per change of hour) |

Before:

<img src="images/sprint4-flutter/mo8-before.png" width="700" alt="DevTools timeline before MO8: 10 MeetingPlanner.rank">

After:

<img src="images/sprint4-flutter/mo8-after.png" width="700" alt="DevTools timeline after MO8: 7 MeetingPlanner.rank">

The benchmark (opening the planner plus 10 taps, 6 of them on the same slot) goes from **13 → 3** isolates.

### MO9. Sort the order lists once per update

**Author:** Andrés Botero

**Problem.** `AccountViewModel.purchasesOf`, `salesOf`, `earnedThisMonth` and `latestOrderFor` filtered and sorted every order of the student on every call. They are called while building Profile, the Seller Hub and the chat header, and the chat rebuilds on every 4 s poll, so the same lists were sorted again and again without any order changing.

**What we changed.** Each list is computed once per version of the orders list (the list is replaced, never changed in place, on every load, refresh or update) and kept in a memo keyed by the kind of list and the user; it is cleared when a new orders list arrives. The returned lists are unmodifiable, so no screen can change the shared copy.

```dart
// lib/view_model/account_view_model.dart
List<ExchangeEntity> _sortedBy(String memoKey, bool Function(ExchangeEntity) test) {
  if (!identical(_sortedMemoSource, _exchanges)) {
    _sortedMemo.clear();
    _sortedMemoSource = _exchanges;
  }
  return _sortedMemo.putIfAbsent(memoKey, () {
    final list = _exchanges.where((e) => e.status != ExchangeStatusEnum.CANCELLED && test(e)).toList();
    list.sort((a, b) => when(b).compareTo(when(a)));
    return List.unmodifiable(list);
  });
}
```

**How we measured it.** DevTools Timeline, marker `Account.sortOrders` (one filter and sort), with the chat open 60 s (the chat header looks up the latest order on every rebuild).

| Chat open 60 s | Before | After |
|---|---|---|
| Order sorts (`Account.sortOrders`) | 16 (one per poll) | 0 (already sorted before the minute started) |

Before:

<img src="images/sprint4-flutter/mo9-chat-before.png" width="700" alt="DevTools timeline before MO9: 16 Account.sortOrders in 60 s">

After:

<img src="images/sprint4-flutter/mo9-chat-after.png" width="700" alt="DevTools timeline after MO9: 0 Account.sortOrders in 60 s">

Each sort of the test account's few orders takes microseconds, so the time saved shows better in the benchmark, which loads 600 orders and simulates 1000 rebuilds (Profile purchases, chat header order, Seller Hub sales and monthly earnings), 3 runs each on `e668ac5` and `e8aa445`: median **133 ms → 24 ms** (5.5× faster).

# New Views

## Kotlin App

| View | What it does | Files | Author |
|---|---|---|---|
| Forgot password | Asks for the institutional email, emails a 6-digit code, then takes the code and a new password and signs the user in | views/screens/auth/ForgotPasswordScreen, views/screens/auth/EmailCodeFields, viewmodel/AuthViewModel, model/auth/AuthRepository, model/remote/AuthApi | Daniel Diab |
| Verify email | After registering, the user types the code sent to their email, and can ask for a new one | views/screens/auth/VerifyEmailScreen, views/screens/auth/EmailCodeFields, viewmodel/AuthViewModel | Daniel Diab |
|Seller profile|Opened by tapping the seller's name or avatar on a listing's detail screen. Displays another student's public profile, including average rating, number of reviews, items sold and currently listed, the 3 most frequent tags ("Buyers say"), 5-to-1-star rating bars, currently available listings (which open their detail screens), and all reviews with star ratings, text, tags, buyer information, and dates. Works offline using the locally stored copy|views/screens/seller/SellerProfileScreen, viewmodel/SellerProfileViewModel, model/sellers/SellerProfile, model/sellers/SellerProfileRepository, model/local/SellerProfileStore, views/screens/product/ProductDetailScreen (entry point), views/navigation/CampusSwapApp, views/navigation/Destinations|Santiago Bernal|
| My meetups | Opened from the calendar button in Messages. Lists the upcoming meetups of every conversation in one place, soonest first: meeting point, day and time, how long until it starts ("In 2 h"), the other student, the listing and its state (Confirmed, Waiting for the other student, or Your answer). Tapping a meetup opens its chat. Meetups that are already over are hidden. Works offline with the agenda saved on the phone | views/screens/meeting/MeetupsScreen, viewmodel/MeetupsViewModel, model/MeetupsRepository, model/local/CampusSwapDatabase (MeetupEntity, MeetupDao), views/screens/chat/MessagesScreen (entry point), views/navigation/CampusSwapApp, views/navigation/Destinations | Carla González Mina |


## Flutter App

| View | What it does | Files | Author |
|---|---|---|---|
| Edit profile | Lets authenticated students update their full name, Uniandes major (via searchable catalog), and faculty, persisting changes both remotely and in the local session cache | lib/view/screens/edit_profile_screen.dart, lib/view_model/edit_profile_view_model.dart, lib/model/use_cases/update_profile_use_cases.dart, lib/model/data_sources/auth_remote_data_source.dart | Angie Gutiérrez |
| Seller profile | Opened by tapping a seller's name/avatar on `MaterialDetailScreen` or any Featured Seller card on `HomeScreen`. Shows the seller's public profile: avatar, name, major/faculty, average rating, review count, available/sold/listed counts, top 3 "Buyers say" tags, 5-to-1 star distribution bars, live BQ 17 campus reputation benchmark card, currently available listings (tappable to `MaterialDetailScreen`), and all reviews with stars, tags, text, buyer name, and dates. Supports pull-to-refresh, offline saved-copy banner, auto-reload on reconnect, and clean offline empty state for unvisited sellers. | `lib/view/screens/seller_profile_screen.dart`, `lib/view_model/seller_profile_view_model.dart`, `lib/model/entities/seller_profile_entity.dart`, `lib/model/repositories/impl/seller_profile_repository_impl.dart`, `lib/model/data_sources/local/seller_profile_store.dart`, `lib/core/cache/lru_cache.dart`, `lib/core/isolates/seller_profile_aggregator.dart`, `lib/view/screens/material_detail_screen.dart`, `lib/view/screens/home_screen.dart`, `lib/view_model/app_view_model.dart`, `lib/main.dart` | Sabrina Noguera |
| My meetups | Opened from **Profile → My meetups**. The student's open exchanges as an agenda, in three groups: **Upcoming** (soonest first, with Today / Tomorrow / "In 40 min" badges), **Time passed · confirm the exchange** and **No place and time yet**. Each card shows the item, the other student (seller when buying, buyer when selling), the meeting point, day and time, price and order code, with buttons to open the chat (for sellers, their chat with that buyer) or complete the exchange. It needs no request of its own: it groups the orders the app already holds, once per orders update, and pull to refresh reloads them. | lib/view/screens/my_meetups_screen.dart, lib/view_model/my_meetups_view_model.dart, lib/model/rules/my_meetups.dart | Andrés Botero |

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
| 9 | Seller profile (new view) | "See New Views" + the 4 strategies: parallel requests, in memory LRU cache, seller_profiles Room table, and offline support | New Views files + AppContainer, model/local/CampusSwapDatabase | Santiago Bernal |
| 10 | Lighter photos, alert matching off the main thread, and Seller hub reloads without unnecessary redraws (MO7, MO8, MO9) | "See Micro-Optimizations"|model/local/ListingPhotoStore, model/domain/AlertMatching, viewmodel/AppViewModel, views/screens/home/AlertsScreen| Santiago Bernal |
| 11 | My meetups (new view) | See New Views + the 4 strategies: chat rooms loaded in parallel (at most 4 at a time), `meetups` Room table, saved agenda first and then the network, and offline support | New Views files + AppContainer | Carla González Mina |
| 12 | Campus map drawn once (MO10) | See Micro-Optimizations | views/screens/meeting/MeetingPointScreen | Carla González Mina |
| 13 | BQ16: outcome of agreed meetups (endpoint and dashboard page) | See Business Questions | analytics-back-end: analytics/views.py, analytics/models.py, analytics/urls.py, analytics/templates/analytics/dashboard/bq16.html, analytics/test_meetup_outcomes.py | Carla González Mina |
| 14 | Chat drafts | What a student types in a conversation is kept as a draft for that user and conversation, and comes back when the chat opens again, after leaving it, closing the app or having no signal. It is deleted when the message is sent | model/local/ChatDraftStore, viewmodel/ChatViewModel, views/screens/chat/ChatScreen, AppContainer | Carla González Mina |
| 15 | Chat opens with the saved thread | The conversation shows the copy saved on the phone at once and the server answer replaces it, instead of an empty chat while the network answers | model/ChatRepository, viewmodel/ChatViewModel | Carla González Mina |
| 16 | Fewer chat writes and read requests (MO11) | See Micro-Optimizations | model/ChatRepository | Carla González Mina |
| 17 | Campus map loaded in the background (MO12) | See Micro-Optimizations | views/screens/meeting/CampusGeometry, views/screens/meeting/MeetingPointScreen, views/screens/chat/ChatScreen | Carla González Mina |

Chat drafts (14): the text typed in a chat, and the same chat opened again from Messages after closing the app.

<img src="images/sprint4-carla/draft-1-typed.png" width="220" alt="Draft typed in the chat"> <img src="images/sprint4-carla/draft-2-restored.png" width="220" alt="Draft restored after closing the app">

Chat with the saved thread (15), 0.8 s after opening the conversation with 3 s of network latency: before (`main`) and after.

<img src="images/sprint4-carla/thread-cache-before.png" width="220" alt="Before: the chat looks empty while the network answers"> <img src="images/sprint4-carla/thread-cache-after.png" width="220" alt="After: the saved messages are shown at once">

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
| FIX6 | The BQ13 dashboard answered 500 when a chat had messages but no exchange: the dates come from the database without a time zone, and subtracting them from the current time failed | The time of the last message is read as UTC before comparing it. A test with a date without a time zone failed before the fix | analytics-back-end: analytics/views.py, analytics/tests | Carla González Mina |
| FIX7 | The BQ2 dashboard answered 500 when a buyer had a pending or cancelled exchange, because those have no completion date | BQ2 reads only completed exchanges and skips any exchange without a completion date. A test with pending exchanges failed before the fix | analytics-back-end: analytics/views.py, analytics/tests | Carla González Mina |
| FIX8 | After confirming the handover and rating the buyer, the seller saw their own name on the last screen ("You rated <seller>") and in the card, and the rating step said "Rate the buyer" once the sale was closed. The rating did reach the buyer on the server; only the names were wrong. Found while testing the whole exchange on two emulators | The completion screen reads the other student's name from the chat room and shows it on the rating step and after rating, so the seller sees the buyer's name and the buyer still sees the seller's | views/screens/rating/CompletionScreen | Carla González Mina |
| FIX9 | In production, `GET /exchanges` answered 500 for every user. The two-sided confirmation migration (`buyerConfirmedAt`, `sellerConfirmedAt` on `Exchange`) had never been applied to the production database, because the Vercel build doesn't run migrations. No exchange could be confirmed at the meetup and the Seller Hub couldn't load real purchases and sales | The pending migration was applied to the production database (back-end #16) and `GET /exchanges` answers 200 again. Running migrations in the build made the production deploy fail, so that script was reverted (back-end #17) and deploys work as before; migrations stay a manual step (`npx prisma migrate deploy`) | back-end: package.json, prisma/migrations/20261122120000_exchange_confirmations | Carla González Mina |
| FIX10 | Sprint 3 APK feedback: on some phones the keyboard covered the price field while typing it; with the keyboard open only its top border was visible | The sell form leaves room for the keyboard (`imePadding`), so the field being typed scrolls into view above it | views/screens/sell/SellScreen | Carla González Mina |
| FIX11 | Sprint 3 APK feedback: the "Create account" button looked off-center, lower than "New to CampusSwap?" | The label and the button are centered on the same line | views/screens/auth/LoginScreen | Carla González Mina |
| FIX12 | The proposal card in the chat said "Verified safe zone · monitored" for every point, also for public zones that are not monitored (Plazoleta Lleras), so a student could think campus security watched them | Monitored points keep the green label; the others say "Public zone · not monitored" in amber | views/screens/chat/ChatScreen | Carla González Mina |
| FIX13 | After declining a proposal, the button under the chat still said "Proposal pending" | It says "Proposal pending" only while a proposal is waiting for an answer | views/screens/chat/ChatScreen | Carla González Mina |
| FIX14 | When a new proposal was declined after both students had agreed on a meetup, the chat lost the agreed meetup: no "Meeting: <point>" and no "Complete the exchange" bar, although the server still had it as accepted. A proposal the server cancelled was shown as pending | The chat takes the open proposal first, then the agreed one, then the newest, and leaves out cancelled ones, the same rule the server uses. Two unit tests | model/ChatRepository, model/Models, model/MeetingProposalMapper, model/location/CounterpartLocationSource | Carla González Mina |
| FIX15 | My meetups kept showing an agreed meetup after the listing was sold ("Confirmed · In 20 h" for a closed sale) | Meetups of sold listings are left out of the agenda. Unit test | model/MeetupsRepository | Carla González Mina |
| FIX16 | On the seller's meeting point screen, "the other student" in the Campus Guardian explanation, the walk times and the map was the seller themselves | The seller sees the buyer's name, taken from the chat room | views/screens/meeting/MeetingPointScreen | Carla González Mina |
| FIX17 | The meeting point screen said only monitored zones are suggested, but in daylight every public zone is | The note says that unmonitored zones are only left out after dark | views/screens/meeting/MeetingPointScreen | Carla González Mina |
| FIX18 | The BQ13 dashboard showed a student's first name in the word cloud and the insights, because a name written in two different chats passed the 2-chat rule. Its tiles also didn't add up ("6 chats fell through" with "8 abandoned" under it: 2 of the 8 had no text messages), and the phrases chart showed empty axes when no phrase repeated | First names and surnames of registered students are dropped from words and phrases, and the method on the page says so. The tiles count every chat that fell through or ended in a sale and say how many had messages to read. With no repeated phrase the card says so. Unit test for the names | analytics-back-end: analytics/views.py, analytics/test_failed_chat_words.py, analytics/templates/analytics/dashboard/bq13.html | Carla González Mina |

## Flutter App

**Sprint 2:* (summary): GoF listing sorting strategy, catalog search and dynamic filter modal (Views 05 and 06), camera sensor integration, and smart AI price estimation (View 08) (Angie Gutiérrez); student account registration, GPS-based meeting-point location, context-aware meeting-point recommendation and smart ranking, BQ4 conversation agreement insight, and OpenStreetMap campus map integration (Sabrina Noguera); JWT authentication with secure session storage, Buy Now and order confirmation (CSW-####), redesigned chat and in-chat meeting proposals, OpenStreetMap tile service and meeting-point map, Campus Guardian free-hour suggestions and class schedule editor, GPS walking-time and zone ranking, exchange completion and rating, order status in Profile and Seller Hub, COP and campus time formatting, Vercel Blob photo uploads, ambient-light auto theme, battery saver mode, and campus-closed notice (Andrés Botero).

**Sprint 3:** (summary): SQLite local database (sqflite) and per-user response cache, in-memory LruCache, offline Home with saved-copy banner and auto-refresh, outbox and background sync service, offline chat with pending-message stream and saved inbox/threads, registration draft auto-save (never saving passwords), memory/disk listing and chat photo cache (cached_network_image), optional mobile-data sync toggle, and BQ 11 average time to mark an item as sold (Sabrina Noguera); sell draft auto-save, offline publishing with isolate photo compression, offline JSONL analytics queue, offline meeting points and bundled campus zones with expired-slot filtering, and BQ 13 average ticket by condition card in Seller Hub (Angie Gutiérrez); BQ 4 conversation insight on real MEETING_CONFIRMED events (Angie Gutiérrez, Sabrina Noguera); debounced rating draft, offline session start and Quick Unlock, queued offline exchange steps (pending_actions), offline wishlist and notifications, BQ 3 photos vs. buyer contacts endpoint and dashboard, large JSON decoding and mapping in background isolates (Isolate.run), cached campus map tiles (cached_network_image), per-chat free-hours ExpiringLruCache, and background-isolate meeting-point ranking (Andrés Botero)

**Sprint 4:**

| # | Feature | What it does | Files | Author |
|:-:|---|---|---|---|
| 1 | Edit profile (new view) | See New Views | lib/view/screens/edit_profile_screen.dart, lib/view_model/edit_profile_view_model.dart | Angie Gutiérrez |
| 2 | Profile update & Uniandes major picker | Calls `PATCH /users/:id` (`fullName`, `major`, `faculty`), enforces backend DTO rules, updates `signed_in_profile` in SQLite `ResponseCache`, and parses the Uniandes programs catalog off the main thread | lib/model/use_cases/update_profile_use_cases.dart, lib/model/repositories/impl/auth_repository_impl.dart, assets/data/uniandes_programs.json | Angie Gutiérrez |
| 3 | BQ6: Top categories card | Seller Hub card consuming `GET /analytics/categories/` to highlight categories with the highest volume of listings and completed exchanges | lib/view/screens/seller_hub_screen.dart, lib/model/repositories/impl/category_performance_repository_impl.dart, lib/view/widgets/category_performance_card.dart | Angie Gutiérrez |
| 4 | Lifecycle-aware sync and polling (MO1, MO2) | Pauses background analytics sync and chat polling on `AppLifecycleState.paused`, and tracks analytics queue length in memory | lib/model/services/analytics_sync_service.dart, lib/view_model/chat_view_model.dart, lib/main.dart | Angie Gutiérrez |
| 5 | UI/UX review fixes (FIX4, UX6, UX7) | See the table below | See the table below | Angie Gutiérrez |
| 6 | Seller profile (new view) | See New Views + all 4 Sprint 4 strategies: parallel `Future.wait` + `Isolate.run` aggregation, in-memory `LruCache` (20 entries, 2-min TTL), SQLite `seller_profiles` table (DB v3 → v4 migration, 30-seller cap), and offline fallback with auto-reload | New Views files + `lib/app/app_dependencies.dart`, `lib/model/data_sources/local/app_database.dart` | Sabrina Noguera |
| 7 | BQ 17: Campus Seller Reputation Benchmark | Consumes `GET /analytics/seller-reputation/` and renders a tier comparison card inside `SellerProfileScreen` showing contact rate, sale rate, and median days to sell for the seller's star tier vs. new sellers without reviews | `lib/model/entities/seller_reputation.dart`, `lib/model/dto/seller_reputation_model.dart`, `lib/model/data_sources/analytics_remote_data_source.dart`, `lib/model/repositories/impl/seller_reputation_repository_impl.dart`, `lib/view/screens/seller_profile_screen.dart` | Sabrina Noguera |
| 8 | Search/wishlist memoization, bounded feed thumbnails, and isolate aggregation (MO4, MO5, MO6) | See Micro-Optimizations | `lib/view_model/marketplace_view_model.dart`, `lib/view/widgets/cached_photo.dart`, `lib/core/isolates/seller_profile_aggregator.dart`, `lib/view/screens/home_screen.dart`, `lib/view/screens/favorites_screen.dart`, `lib/view/screens/seller_hub_screen.dart`, `lib/view/screens/seller_profile_screen.dart` | Sabrina Noguera |
| 9 | Accessibility & entry-point polish (UX7) | Added explicit `Semantics` descriptions on the tappable seller row in `MaterialDetailScreen`, Featured Seller cards on `HomeScreen`, and back/refresh/listing buttons in `SellerProfileScreen` | `lib/view/screens/material_detail_screen.dart`, `lib/view/screens/home_screen.dart`, `lib/view/screens/seller_profile_screen.dart` | Sabrina Noguera |
| 10 | BQ 18: Campus Activity by Major & Faculty | Consumes `GET /analytics/major-activity/` (backed by live `/dash-board/bq18/`) and renders a "Campus Activity by Major" card on `SellerProfileScreen` showing the seller's major rank, listings, buyer inquiries, completed exchanges, conversion rate, and faculty totals | lib/model/entities/major_activity.dart, lib/model/dto/major_activity_model.dart, lib/model/repositories/impl/major_activity_repository_impl.dart, lib/model/use_cases/major_activity_use_case.dart, lib/model/data_sources/analytics_remote_data_source.dart, lib/view/screens/seller_profile_screen.dart, analytics-back-end/analytics/major_activity.py, analytics-back-end/analytics/templates/analytics/dashboard/bq18.html | Sabrina Noguera |
| 11 | My meetups (new view) | See New Views | lib/view/screens/my_meetups_screen.dart, lib/view_model/my_meetups_view_model.dart, lib/model/rules/my_meetups.dart | Andrés Botero |
| 12 | BQ 19: Most wanted courses (endpoint, dashboard page and Seller Hub card) | See Business Questions | analytics-back-end: analytics/views.py, analytics/templates/analytics/dashboard/bq19.html; app: lib/view/widgets/course_demand_card.dart, lib/view_model/course_demand_view_model.dart, lib/model/repositories/impl/course_demand_repository_impl.dart | Andrés Botero |
| 13 | Fewer disk writes, rankings and sorts (MO7, MO8, MO9) | See Micro-Optimizations | lib/model/data_sources/local/response_cache.dart, lib/view_model/meeting_planner_view_model.dart, lib/view_model/account_view_model.dart, test/sprint4_andres_benchmark_test.dart | Andrés Botero |


**Sprint 4: bugs and UX problems we found in our own review, and how we fixed them**

| # | Problem we found | What we changed | Files | Author |
|:-:|---|---|---|---|
| FIX4 | Tapping the logout button in Profile signed the user out immediately without warning about pending offline items; additionally, the edit profile button in Profile had no action wired | Wired the header edit button to `EditProfileScreen` and added a sign-out confirmation dialog warning that queued offline items remain on the device | lib/view/screens/profile_screen.dart | Angie Gutiérrez |
| FIX6 | On Android, `ACCESS_NETWORK_STATE` was missing and `connectivity_plus` treated Bluetooth as online in Airplane Mode; `ApiClient` also failed to catch low-level socket/IO errors or update offline state | Added `ACCESS_NETWORK_STATE`, restricted online checks to real IP transports (`wifi`, `mobile`, `ethernet`, `vpn`), mapped `SocketException`/`HandshakeException`/`HttpException`/`IOException` to `NetworkException`, and wired `onNetworkError`/`onNetworkSuccess` callbacks to `ConnectivityViewModel` | android/app/src/main/AndroidManifest.xml, lib/model/data_sources/connectivity_data_source.dart, lib/app/network/api_client.dart, lib/view_model/connectivity_view_model.dart, lib/main.dart | Sabrina Noguera |
| FIX7 | Offline chat messages failed to resend automatically when Wi-Fi returned because backoff was not reset and mid-flush reconnects were lost; `MessagesScreen.build()` also mutated offline state during rendering | Reset `_failedFlushes = 0` on reconnect with a 2 s `reconnectRetryDelay` and `_reconnectedDuringFlush` guard in `OutboxSyncService`, subscribed `ChatViewModel` to `watchPendingCount` to auto-refresh chats on delivery (showing SQLite pending messages even without a cached thread), and removed `chats.setOffline()` from `MessagesScreen.build()` | lib/model/services/outbox_sync_service.dart, lib/view_model/chat_view_model.dart, lib/view_model/app_view_model.dart, lib/view/screens/messages_screen.dart | Sabrina Noguera |
| FIX8 | Completing an exchange failed with HTTP 400 on `POST /ratings` when one party confirmed first, and live sales/meetups did not update BQ 4, BQ 10, and BQ 11 metrics accurately | Added `buyerConfirmedAt`/`sellerConfirmedAt` two-sided confirmation support in `CompleteExchangeViewModel`/`Screen`, triggered immediate BQ 11 refresh on sale completion, recorded `MEETING_CONFIRMED` on proposal accept in NestJS, added idempotent message `id` + clamped `clientCreatedAt`, and updated Django BQ 4 views to prefer `client_created_at` and filter completed exchanges | lib/model/entities/exchange_entity.dart, lib/model/dto/marketplace_models.dart, lib/view_model/complete_exchange_view_model.dart, lib/view/screens/complete_exchange_screen.dart, lib/view_model/app_view_model.dart, back-end/src/meeting-proposals/meeting-proposals.service.ts, back-end/src/messages/messages.service.ts, analytics-back-end/analytics/views.py | Sabrina Noguera |
| UX6 | Profile editing fields needed smooth keyboard progression and automatic whitespace normalization matching backend rules | Configured `TextInputAction.next` / `TextInputAction.done` and pre-submit whitespace collapsing on `fullName` | lib/view/screens/edit_profile_screen.dart | Angie Gutiérrez |
| UX7 | Edit profile actions, major selector items, and BQ6 category metrics lacked screen-reader descriptions | Added explicit `Semantics` labels across `EditProfileScreen`, `ProfileScreen`, and the Seller Hub BQ6 card | lib/view/screens/edit_profile_screen.dart, lib/view/screens/profile_screen.dart, lib/view/widgets/category_performance_card.dart | Angie Gutiérrez |
| UX8 | Registering or logging in without Wi-Fi showed a raw technical "no backend" error instead of a clear connectivity message, and `SavedCopyBanner` did not appear consistently when viewing cached data | Replaced raw network auth/data errors with *"No internet connection. Please check your Wi-Fi or mobile data and try again."* in Login/Register, and updated `HomeScreen` and `MessagesScreen` to display `SavedCopyBanner` whenever offline or showing a saved copy | lib/model/exceptions/auth_exceptions.dart, lib/model/exceptions/data_exceptions.dart, lib/view/screens/register_screen.dart, lib/view/screens/login_screen.dart, lib/view/screens/home_screen.dart, lib/view/screens/messages_screen.dart | Sabrina Noguera |
| UX9 | Seller rows on listing detail and Featured Seller cards on Home were not tappable to inspect seller reputation, chat gave no live feedback while queued messages synced, and new seller actions needed accessibility labels | Wired the seller row in `MaterialDetailScreen` (with chevron cue) and Featured Seller cards in `HomeScreen` to `SellerProfileScreen`, added a live `"Syncing…"` pill in `ChatView` via `Stream<OutboxSyncStatus>`, and added explicit `Semantics` labels across seller entry points and `SellerProfileScreen` | lib/view/screens/material_detail_screen.dart, lib/view/screens/home_screen.dart, lib/view/screens/seller_profile_screen.dart, lib/view/screens/chat_view.dart | Sabrina Noguera |


# Implemented Business Questions (BQs)

## Kotlin App

### BQ 1. In which screens and features of the app do crashes happen most often, and on which OS versions and device models?

**Author:** Daniel Diab

**Type:** 1, app telemetry.

**Rationale:** It tells the team where to debug first and which devices to prioritize in testing. The team decided that crashes are answered in Firebase Crashlytics, not in our backend. Until this sprint the Android app had no Firebase: its crashes stayed in a local file and BQ1 could not be answered for Android. Crashlytics already groups each crash by OS version and device model. The app adds what Crashlytics can't know by itself. Every time the user changes screen, the app tells Crashlytics which screen it is (for example "chat") and which feature it belongs to (sign-in, browsing, publishing a listing, checkout, chat, meeting point, exchange and rating, smart matching, or Seller Hub). It also records an anonymous user id (never the email) and the last steps the user took, so each crash report shows what happened right before it. In the Crashlytics console, crashes can be filtered and counted by screen, by feature, by OS version and by device model. Firebase is only switched on when the project has its Firebase configuration file, so teammates without it can still build and run the app.

### BQ 17. Do listings from sellers with better ratings and more reviews get more buyers interested and sell faster than those from new or low-rated sellers?

**Author:** Santiago Bernal

**Type:** 3, feature improvement (reviews and the Seller profile).

**Rationale:** If listings from well-rated sellers get more buyers in the chat and sell faster, reviews build trust, so it is worth showing them (Seller profile) and asking for them after every exchange. If new sellers without reviews barely sell, they need a push, such as a "new verified seller" badge. If reputation changes nothing, the review system or the way it is shown must be redesigned. Each listing is grouped by its seller's current average stars (no reviews, below 3, 3–4, 4–4.5, 4.5 and up) and, separately, by how many reviews the seller has (0, 1–2, 3–5, 6+). For each group: share of listings with at least one buyer in the chat, distinct buyers per listing, share sold and median days to sell. It complements BQ14: BQ14 measures what reviews say, BQ17 whether they change how buyers behave. Answered in the analytics back end at `GET /analytics/seller-reputation/` and the dashboard page `/dash-board/bq17/`. Limitation: it uses the seller's reputation today, not the one they had when the listing was published.

### BQ 16. What share of the meetups agreed in the chat end in a completed exchange, and how many are changed or dropped before the meeting time, by meeting point and hour of the day?

**Author:** Carla González Mina

**Type:** 3, new or updated features: the answer decides whether the Campus Guardian keeps recommending a point and an hour, or whether the meetup flow needs a reminder before the meeting. Sprint 1 asks for at least 4 type 3 questions, and with BQ16 and BQ17 the app has 6, so the distribution still meets it.

**Rationale:** It is not one of the 14 questions of the Sprint 1 list, because all 14 are already answered; it comes from PAS 10 of the same deliverable (unreliable buyers reschedule pickups at the last minute), whose Meeting coordination data already feeds BQ4, BQ12 and BQ13. BQ12 tells us where exchanges happen, but not whether a meetup agreed at a point and hour actually ends in an exchange. If some points or hours have a low completion rate, the Campus Guardian can stop recommending them or the app can ask both students to confirm before the meetup; if many meetups need several proposals before both agree, the suggested times are not working. A meetup is an accepted meeting proposal. Once its time has passed it ends as completed (the buyer of that chat completed the exchange), cancelled, or not closed; upcoming meetups are counted apart. The answer comes overall, per meeting point and per campus hour (America/Bogota), with the completion rate, the share of meetups agreed at the first proposal and the average number of proposals declined or withdrawn before agreeing. Answered in the analytics back end at `GET /analytics/meetup-outcomes/` and the dashboard page `/dash-board/bq16/`. Limitation: a meetup where the students met but never confirmed the exchange in the app counts as not closed, so the completion rate is a lower bound.

Checked end to end against the deployed services with two test accounts on two emulators: after the seller accepted a proposal in the chat, `upcoming` in `GET /analytics/meetup-outcomes/` went from 0 to 1, and in the same run BQ4 counted one more `meeting_confirmed_event`.


## Flutter App

### BQ 6. Which categories generate the most listings and completed exchanges?

**Author:** Angie Gutiérrez

**Type:** 3, feature and marketplace category analysis.

**Rationale:** Understanding which academic material categories drive both supply (total listings) and actual conversion (completed exchanges) guides which categories the app should highlight to sellers and buyers. The Flutter app consumes `GET /analytics/categories/` and renders a "Top Performing Categories" card in Seller Hub ranking categories by completed exchanges and listing volume.


#### BQ 18. Which university majors and faculties generate the most listings, buyer inquiries, and completed exchanges?

**Author:** Sabrina Noguera  
**Type:** 3, campus adoption and marketplace demand analysis (Seller Profile & Analytics Dashboard).

**Rationale:** Understanding which academic programs and faculties drive both supply (published listings), buyer demand (chat inquiries opened), and actual conversion (completed exchanges) shows where CampusSwap already has strong product–market fit and which faculties need targeted campus outreach or onboarding campaigns. It also gives buyers and sellers live context when browsing a peer's profile. The analytics backend reads real `User`, `Material`, `ChatRoom`, and `Exchange` tables at `GET /analytics/major-activity/` (and renders charts, tables, and live 30 s auto-refreshing insights at `/dash-board/bq18/`). The Flutter app fetches this endpoint in parallel when opening `SellerProfileScreen`, caches the response globally in SQLite (`ResponseCache`, key `major_activity_bq18`), and displays a **"Campus Activity by Major"** card with the seller's major rank, total listings, buyer inquiries, completed sales, conversion rate, and faculty summary.


### BQ 19. Which courses have the most students interested in their materials compared with how many listings are on sale?

**Author:** Andrés Botero
**Type:** 3, marketplace supply and demand per course.

**Rationale:** Students look for materials by course, and the categories (BQ6) are too broad to say *what* is missing. For each course code the endpoint `GET /analytics/course-demand/` compares **supply**, the course's listings still on sale, with **demand**, the distinct students who opened a chat about one of its listings or saved one to the wishlist (a student counts once per course). Course codes are compared without spaces, dashes or case ("mate 1203" = "MATE1203"); listings without a course are counted apart. A course is **short of listings** when it has interested students and nothing on sale, or at least 2 interested students per listing on sale; courses are ranked by demand minus supply. The answer tells the team which courses to ask sellers to publish for (and sellers what sells fastest). The dashboard page is `/dash-board/bq19/`, and the app shows the top 5 short courses as a "Most wanted courses" card in the Seller Hub (network first, with the saved copy offline). With the data on 27 Nov 2026: 15 courses, 8 short of listings; e.g. MATE1203 had 3 interested students and nothing on sale.


# Eventual Connectivity Strategies

## Kotlin App

The Sprint 3 strategies (EC1–EC17) still apply; see [Sprint 3](./Sprint-3). Added in Sprint 4:

| Strategy | Where | Why | Sprint | Author |
|---|---|---|---|---|
| Wait for the network instead of polling offline | Chat, inbox and unread badge | Offline, a loop that retries every 5–15 s only drains battery. It now shows the saved copy once, waits until the phone is online again, and then refreshes right away | 4 | Daniel Diab |
| Upload that can be safely repeated | Analytics events | A batch sent again after a lost response or a crash is stored only once by the server, so a bad connection never duplicates BQ data | 4 | Daniel Diab |
| Crash reports stored and sent later | Crashlytics (BQ1) | A crash on campus without signal is saved on the phone and uploaded the next time the app opens with a connection | 4 | Daniel Diab |
| Reload by hand | Pull to refresh on Home, Messages, Notifications and the Seller Hub | When the signal comes back the user can reload right away instead of waiting for the next automatic update. Offline the reload ends quickly and the saved copy and its offline banner stay | 4 | Daniel Diab |
| Cache then network, falling back to the saved copy | Seller profile | The saved profile appears at once and the server answer replaces it. Offline it shows the saved profile with an amber "saved X ago" banner; a seller never opened before shows "No connection" with a button to go back. It reloads by itself when the connection returns, and with pull to refresh | 4 | Santiago Bernal |
| Cache then network, falling back to the saved agenda | My meetups | The saved agenda appears at once and the server answer replaces it. Offline it shows the saved agenda with a "Showing your meetups as they were X ago" banner and hides the meetups that are already over; with nothing saved it shows "No connection" with a button to go back. While the view is open it reloads by itself when the connection returns | 4 | Carla González Mina |
| Drafts kept on the phone | Chat | A student who types an answer with no signal, or whose chat could not load, does not lose it: the draft is saved per user and conversation and comes back when the chat opens again, also after the app is closed. The buyer's draft follows the listing and the seller's draft follows each buyer's conversation, so it is found whether the chat is opened from the listing or from Messages | 4 | Carla González Mina |
| Saved thread first on a slow network | Chat | On a slow connection the chat used to look empty, as if there were no messages, until the server answered. Now the thread saved on the phone is shown at once and the server answer replaces it; a saved copy never replaces an answer that already arrived | 4 | Carla González Mina |


## Flutter App

| Strategy | Where | Why | Sprint | Author |
|---|---|---|---|---|
| Pre-flight connectivity guard | `EditProfileScreen` | Checks `ConnectivityRepository` before calling `PATCH /users/:id`; disables saving offline and displays a clear `NetworkException` message instead of hanging | 4 | Angie Gutiérrez |
| Network-first with cached fallback and auto-reload | BQ6 card in `SellerHubScreen` | Fetches fresh category metrics when online, falls back to the cached copy offline, and refreshes automatically when connectivity returns | 4 | Angie Gutiérrez |
| Network-first with SQLite fallback, `SavedCopyBanner`, pull-to-refresh & auto-reload on reconnect | `SellerProfileScreen` & `SellerProfileViewModel` | Online loads ratings, listings, and BQ 17 fresh and saves the snapshot locally. Offline shows the last saved seller profile with `SavedCopyBanner` (`"You're offline. Showing the copy saved X ago."`) or a clean `"No internet connection"` screen with Retry & Go back if the seller was never visited before. When connectivity returns (`ConnectivityRepository.watch()`), the screen automatically reloads fresh data; users can also pull to refresh manually. | 4 | Sabrina Noguera |
| Non-fatal cached analytics fallback (`networkFirst`) | BQ 17 card in `SellerProfileScreen` (`SellerReputationRepositoryImpl`) | Fetches `GET /analytics/seller-reputation/` when online and falls back to `ResponseCache` (`seller_reputation_bq17`) offline. If the analytics service is unreachable, `SellerProfileScreen` still renders the seller's listings and reviews without failing. | 4 | Sabrina Noguera |
| Non-fatal cached analytics fallback (`networkFirst`) | BQ 18 card in `SellerProfileScreen` (`MajorActivityRepositoryImpl`) | Fetches live major/faculty metrics from `GET /analytics/major-activity/` when online and falls back to `ResponseCache` (`major_activity_bq18`) offline with a saved-age label; if the analytics service is unreachable, `SellerProfileScreen` still loads listings and reviews without failing | 4 | Sabrina Noguera |
| Network-first with cached fallback and auto-reload on reconnect | BQ 19 card in `SellerHubScreen` (`CourseDemandRepositoryImpl`) | Fetches `GET /analytics/course-demand/` online, shows the saved copy with its age offline, and reloads by itself when the connection returns | 4 | Andrés Botero |


# Local Storage Strategies

## Kotlin App

The Sprint 3 storage (Room, DataStore, files, cache) is unchanged; see [Sprint 3](./Sprint-3). Added in Sprint 4:

| Type | What is stored | Tool | Feature | Sprint | Author |
|---|---|---|---|---|---|
| Local > Private > Preferences | The theme the user picked (dark or light); nothing saved means "follow the phone" | Jetpack DataStore | UX1 | 4 | Daniel Diab |
| Local > Private > Files | Crash reports waiting to be uploaded | Firebase Crashlytics | BQ1 | 4 | Daniel Diab |
| Local > Private > Files (change) | The pending analytics events file is read only once to know its size, and only in part when uploading | App-specific files | MO3 | 4 | Daniel Diab |
| Local > Private > Preferences (change) | Saved carts are restored with one unit per listing | Jetpack DataStore | FIX2 | 4 | Daniel Diab |
| Local > Private > Database | Table `seller_profiles`: for each seller, the last server answer for their reviews and listings (JSON) and when it was saved. Keeps the 30 most recent sellers; older rows are deleted in the same transaction. Database v6 → v7 with a migration, no existing data is lost | Room | Seller profile | 4 | Santiago Bernal |
| Local > Private > Database | Table `meetups`: the upcoming meetups of the signed-in user (proposal, chat room, listing, other student, meeting point, start and end, state and when it was saved). The key is (user, proposal), so another account on the same phone never sees them; each refresh replaces the user's rows in one transaction. Database v5 → v6 with a migration, no existing data is lost | Room | My meetups | 4 | Carla González Mina |
| Local > Private > Preferences | Chat drafts (`chat_drafts`): one entry per user and conversation with the text not sent yet. It is written 400 ms after the last change, not on every key, and removed when the message is sent or the text is erased | Jetpack DataStore | Chat drafts | 4 | Carla González Mina |


## Flutter App

| Type | What is stored | Tool | Feature | Sprint | Author |
|---|---|---|---|---|---|
| Local > Private > Preferences | Unsaved profile edit form draft (`fullName`, `major`, `faculty`) cleared upon successful save | `shared_preferences` (`DraftStore`) | Edit profile | 4 | Angie Gutiérrez |
| Local > Private > Database (update) | Overwrites `'signed_in_profile'` (`owner: 'device'`) with the updated `UserEntity` JSON after `PATCH /users/:id` succeeds so offline launches show current user info | SQLite (`cached_responses` via `ResponseCache`) | Edit profile | 4 | Angie Gutiérrez |
| Local > Private > Database | Cached JSON response for `GET /analytics/categories/` (`owner: 'global'`, `key: 'category_performance'`) | SQLite (`cached_responses` via `ResponseCache`) | BQ6 | 4 | Angie Gutiérrez |
| Local > Private > Files (change) | Pending analytics queue length kept in memory after startup read instead of scanning the full file every 30 s | App-specific file + in-memory counter | MO1 | 4 | Angie Gutiérrez |
| Local > Private > Database | Table `seller_profiles (seller_id PRIMARY KEY, body, saved_at)` storing the last server snapshot (seller summary, ratings, and listings JSON) and save timestamp. Atomic SQLite transaction upserts the seller and prunes rows beyond the **30 most recently visited sellers**. Schema migrated non-destructively from `AppDatabase` **v3 → v4** (`onUpgrade`), preserving all existing outbox and cached rows. | SQLite (`sqflite` via `AppDatabase` & `SellerProfileStore`) | Seller profile | 4 | Sabrina Noguera |
| Local > Private > Database | Cached JSON response for `GET /analytics/seller-reputation/` (`owner: 'global'`, `key: 'seller_reputation_bq17'`) | SQLite (`cached_responses` via `ResponseCache`) | BQ 17 | 4 | Sabrina Noguera |
| Local > Private > Database | Cached JSON response for `GET /analytics/major-activity/` (`owner: 'global'`, `key: 'major_activity_bq18'`) | SQLite (`cached_responses` via `ResponseCache`) | BQ 18 | 4 | Sabrina Noguera |
| Local > Private > Database | Cached JSON response for `GET /analytics/course-demand/` (`owner: 'global'`, `key: 'course_demand_bq19'`) | SQLite (`cached_responses` via `ResponseCache`) | BQ 19 | 4 | Andrés Botero |
| Local > Private > Database (change) | Saved answers in `cached_responses` are rewritten only when they changed (or every 5 min), not on every poll | SQLite + in-memory fingerprint per key | MO7 | 4 | Andrés Botero |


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
| Parallel requests with structured concurrency | Seller profile (`GET /ratings?userId=` and `GET /materials?sellerId=`) | Both requests run at the same time with `async`/`await` inside `coroutineScope`, so the wait is the slowest one, not the sum. If one fails, the other is cancelled and the saved copy is used | 4 | Santiago Bernal |
| CPU work off the main thread | Seller profile | Grouping stars and tags, mapping the listings and reading/writing the saved JSON run on `Dispatchers.Default`, so the screen doesn't stall for sellers with many reviews | 4 | Santiago Bernal |
| Latest-only background calculation | Alert matches (Home, Notifications, Wishlist, Alerts) — MO8 | Matches are calculated on `Dispatchers.Default` only when their data changes; if a new change arrives during a calculation, the old one is cancelled (`collectLatest`), and only the latest result is published | 4 | Santiago Bernal |
| Parallel requests with a limit | My meetups (`GET /chatrooms`, then `GET /meeting-proposals` for each room) | The server lists proposals one chat room at a time. The rooms are requested at the same time with `async`/`awaitAll` inside `coroutineScope`, and a `Semaphore(4)` lets at most 4 requests run at once, so a user with many chats waits much less than one room after another without flooding the server or the radio. A unit test with virtual time checks that no more than 4 run together | 4 | Carla González Mina |
| CPU work off the main thread, started ahead of time | Campus map (MO12) | Reading, parsing and projecting the campus runs on `Dispatchers.Default`; the chat starts it as soon as it opens, so the map is usually ready before the meeting point screen is opened, and the screen never waits on the main thread | 4 | Carla González Mina |
| Delayed writes in an app-wide scope | Chat drafts | Each change cancels the pending write of that conversation and schedules a new one 400 ms later in a `CoroutineScope(SupervisorJob() + Dispatchers.IO)` that lives as long as the app, so the last text is saved even after the chat screen is closed, and typing does not write to disk on every key | 4 | Carla González Mina |

## Flutter App 

| Strategy | Where | Why | Sprint | Author |
|---|---|---|---|---|
| Background JSON parsing via `Isolate.run` | `EditProfileScreen` (Uniandes majors/faculties catalog) | Parses and indexes the Uniandes programs asset off the UI thread so opening or filtering the picker never drops frames | 4 | Angie Gutiérrez |
| Parallel data loading | `SellerHubScreen` and `EditProfileScreen` | Loads BQ6 category metrics concurrently with Seller Hub data (`Future.wait`) and loads the programs catalog alongside current user state | 4 | Angie Gutiérrez |
| Lifecycle-bound background timers | `AnalyticsSyncService` and `ChatViewModel` | Cancels periodic sync and chat polling timers on `AppLifecycleState.paused` and resumes cleanly on `resumed` | 4 | Angie Gutiérrez |
| Parallel network requests (`Future.wait`) | `SellerProfileRepositoryImpl.getSellerProfile` (`GET /ratings/user/:id`, `GET /materials`, `GET /analytics/seller-reputation/`) | Launches seller ratings, listings, and BQ 17 reputation fetches concurrently so total latency equals the slowest request instead of the sum of all three. | 4 | Sabrina Noguera |
| Background isolate aggregation (`Isolate.run`) | `aggregateSellerProfileInIsolate` (`lib/core/isolates/seller_profile_aggregator.dart`) | Computes average rating, 5-to-1 star distribution, top 3 "Buyers say" tags, active/sold counts, and newest-first review sorting in a single pass off the UI isolate so transitions and scrolling stay jank-free. | 4 | Sabrina Noguera |
| Background isolate only when the result can change (`Isolate.run`) | `MeetingPlannerViewModel` → `RecommendMeetingPointUseCase.executeInBackground` | The safe-zone ranking runs off the UI thread, and is skipped when zones, location, density and meeting hour are the same as last time (MO8: 13 → 3 isolates) | 4 | Andrés Botero |


# Caching Strategies

## Kotlin App

The Sprint 3 caches (Room listings, two-level photo cache, saved server responses) still apply; see [Sprint 3](./Sprint-3). Added in Sprint 4:

| Where | Strategy | Tool | Why | Sprint | Author |
|---|---|---|---|---|---|
| Home's new listings, recommendations, featured sellers and banner counts; Search results; related items | Keep the last result and recalculate it only when its data changes | Jetpack Compose derived state | Redraws for unrelated reasons reuse the last result instead of recalculating it | 4 | Daniel Diab |
| Analytics queue size | Keep the count in memory and update it when events are added or sent | In-memory counter | Avoids reading the whole file every time an event is recorded | 4 | Daniel Diab |
| Text-cleaning rules for input fields and icons | Prepare once, reuse | Kept in memory for the whole app | Avoids building the same rules again on every key | 4 | Daniel Diab |
| Seller profile | Keep the last 20 profiles in memory; one opened less than 2 minutes ago is shown without network or disk. Pull to refresh skips the cache | `android.util.LruCache` | Going back and forth between a listing and its seller's profile is instant and doesn't repeat requests | 4 | Santiago Bernal |
| My meetups | Show the agenda saved in Room first, then replace it with the server answer (cache then network) | Room (`meetups`) | The view opens at once with the last known agenda instead of a spinner while every chat room is asked | 4 | Carla González Mina |
| Campus map on the meeting point screen (MO10) | Build the campus paths once per map size and keep them in their own drawing layer; only the selection is redrawn | Compose `drawWithCache` + `graphicsLayer` | The campus never changes while the screen is open, so rebuilding it on every redraw was wasted work | 4 | Carla González Mina |
| Chat thread | Show the thread saved in Room first, then replace it with the server answer (cache then network) | Room (`cached_responses`) | The conversation never looks empty while the network answers | 4 | Carla González Mina |
| Last thread saved (MO11) | Keep in memory the last thread written for each user and conversation, and write again only when the server answer is different | In-memory `ConcurrentHashMap` | A chat left open no longer rewrites the same thread every 5 seconds | 4 | Carla González Mina |
| Campus geometry (MO12) | Parsed and projected once per app run and kept in memory | In-memory object (`CampusGeometry`) | Opening the meeting point screen again reuses the campus without reading or parsing the file | 4 | Carla González Mina |

## Flutter App 

| Where | Strategy | Tool | Why | Sprint | Author |
|---|---|---|---|---|---|
| Signed-in user profile (`signed_in_profile`) | Write-through cache update in SQLite `ResponseCache` immediately after a successful `PATCH /users/:id` | `ResponseCache` (L1 memory + L2 SQLite) | Ensures Profile, Seller Hub, and new listings reflect the updated name/major immediately and persist across offline app restarts | 4 | Angie Gutiérrez |
| Uniandes programs catalog | In-memory singleton cache after first `Isolate.run` parse | In-memory cache in repository | Reopening `EditProfileScreen` or filtering majors requires zero disk I/O or re-parsing | 4 | Angie Gutiérrez |
| BQ6 category performance metrics | Network-first two-level cache (`networkFirst`), caching only successful responses | `ResponseCache` (L1 LRU + L2 SQLite) | Avoids redundant calls to `/analytics/categories/` when navigating Seller Hub and preserves offline visibility | 4 | Angie Gutiérrez |
| Seller profile (L1 memory cache) | Bounded **LRU cache with 2-minute TTL** (capacity 20 sellers). Reopening a seller within 2 minutes returns immediately with 0 network and 0 SQLite reads; pull-to-refresh (`forceRefresh: true`) skips L1, and `didHaveMemoryPressure()` clears it. | Custom `LruCache<String, SellerProfileData>` (`LinkedHashMap`, O(1) get/put) | Moving back and forth between a listing detail screen and its seller's profile is instant without redundant API calls or disk reads. | 4 | Sabrina Noguera |
| Search results & wishlist membership (`MarketplaceViewModel`) | Memoized `filteredSearchResults` keyed by source list identity + filter/sort state, plus lazily materialized `Set<String>` for `isFavorite()` (MO4) | In-memory ViewModel cache | Eliminates redundant `O(N log N)` filtering/sorting across rebuilds (50 → 1 computation) and speeds up favorite checks 9.2×. | 4 | Sabrina Noguera |
| Feed listing thumbnails (Home, Favorites, Seller Hub, Seller Profile) | Explicit `memCacheWidth: 360` and `maxWidthDiskCache: 720` limits on top of `ListingImageCacheManager` (150 files, 14 days) (MO5) | `CachedPhoto` + `cached_network_image` | Reduces decoded thumbnail RAM by 99.19% on 12 MP uploads and caps disk cache files to thumbnail resolution. | 4 | Sabrina Noguera |
| BQ 17 seller reputation benchmark | Network-first two-level cache (`networkFirst`) storing only successful `/analytics/seller-reputation/` answers | `ResponseCache` (L1 LRU + L2 SQLite) | Serves campus-wide reputation benchmarks offline and avoids repeated analytics failures degrading Seller Profile. | 4 | Sabrina Noguera |
| BQ 18 major & faculty activity metrics | Network-first two-level cache (`networkFirst`), storing only successful `/analytics/major-activity/` responses | `ResponseCache` (L1 LRU + L2 SQLite) | Serves campus major activity benchmarks offline and prevents redundant analytics requests while browsing profiles | 4 | Sabrina Noguera |
| BQ 19 most wanted courses | Network-first two-level cache (`networkFirst`) storing only successful `/analytics/course-demand/` answers | `ResponseCache` (L1 LRU + L2 SQLite) | The Seller Hub card shows at once when reopened and keeps working offline | 4 | Andrés Botero |
| Order lists (`AccountViewModel`) | Memo per orders version: purchases, sales and the chat header's order are filtered and sorted once, cleared when new orders arrive (MO9) | In-memory map keyed by list kind and user | 1000 rebuilds: 133 ms → 24 ms | 4 | Andrés Botero |