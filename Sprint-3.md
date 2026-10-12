In this sprint we made CampusSwap usable on unreliable campus Wi-Fi. Every core flow now has an answer for losing the connection, and we added local storage, caching, background synchronization and concurrency strategies to support it. We also completed features started in Sprint 2: the real backend chat, account registration and form validation.

# Eventual Connectivity Scenarios

Eventual connectivity means the app keeps working when the connection drops or comes and goes, which is common on campus Wi-Fi (elevators, basements, crowded classrooms). For each scenario we describe the event, how the app responds, the anti-patterns we avoid, and where data is stored. Storage types follow the classification from the lectures (Local > Private > DB / Preferences / Files / Cache).

## Kotlin App

### EC1. Browsing listings without a connection

| | |
|---|---|
| **Event description** | The user opens Home, or is already on it, and the phone has no internet or the server can't be reached. |
| **System response** | Home shows the last listings downloaded from the server instead of an empty screen. An amber banner says *"You're offline. Showing listings saved 5 min ago."* When the connection returns, the banner disappears and the feed refreshes on its own, with no user action. |
| **Possible anti-patterns** | Lost content (empty feed), Blocked application, Non-informative message |
| **Caching and retrieving strategy** | Network falling back to cache |
| **Storage type** | Local > Private > DB (Room, table `cached_materials`) |
| **Stored data type** | Rows with each listing's fields, its position in the feed and the time it was cached |
| **Author** | Daniel Diab |

### EC2. Publishing a listing without a connection

| | |
|---|---|
| **Event description** | The seller finishes the 4-step sell form and taps *Publish* while offline, or the connection drops while publishing. |
| **System response** | The listing is saved on the phone, and the confirmation screen says *"Saved on your phone. We'll publish it automatically as soon as you reconnect, even if you close the app."* The listing appears right away in the feed and in the seller's profile, labeled *"Waiting to publish"*. When there is a connection, a background job sends it (`POST /materials`) and the real listing replaces the local copy. If the server rejects it, the listing shows the server's reason and a *Discard* option. |
| **Possible anti-patterns** | Lost content (lost form data), Stuck progress notification, Blocked application |
| **Caching and retrieving strategy** | N/A |
| **Storage type** | Local > Private > DB (Room, table `pending_listings`) |
| **Stored data type** | One row per queued listing: title, description, course, price, condition, category, owner, attempts, failure reason |
| **Author** | Daniel Diab |

### EC3. Leaving the sell form unfinished (signal lost, app closed or killed)

| | |
|---|---|
| **Event description** | While writing a listing, the user loses signal, leaves the screen or the OS kills the app. |
| **System response** | The form saves itself while the user types, about 0.4 s after they stop. When the user opens *Sell* again, the draft is restored with the message *"We restored the draft you left unfinished."* Closing the form asks whether to keep the draft or discard it. |
| **Possible anti-patterns** | Lost content (lost text) |
| **Caching and retrieving strategy** | N/A |
| **Storage type** | Local > Private > Preferences (Jetpack DataStore, `sell_draft`) |
| **Stored data type** | The draft serialized as JSON (Gson) under one key |
| **Author** | Daniel Diab |

### EC4. Sending a chat message without a connection

| | |
|---|---|
| **Event description** | The buyer or seller writes a message, or sends a photo, while offline. |
| **System response** | The message appears in the thread right away, with a cloud icon (*"Waiting for connection"*), and a banner explains it will be sent on reconnect. Messages wait in the outbox and are sent in order once the network is back (open room → `POST /messages`). The icon changes to a tick when the server has the message. Queued messages survive an app restart. |
| **Possible anti-patterns** | Lost content (lost message), Stuck progress notification, Non-informative message |
| **Caching and retrieving strategy** | N/A |
| **Storage type** | Local > Private > DB (Room, table `pending_messages`) |
| **Stored data type** | One row per message: local id, owner, listing, content (text or uploaded photo URL), attempts, failure reason |
| **Author** | Daniel Diab (outbox and sync), Carla González Mina (real chat screen and photos) |

### EC5. Opening a conversation without a connection

| | |
|---|---|
| **Event description** | The user opens a chat or the conversations inbox while offline. |
| **System response** | Instead of an infinite spinner, the screen shows an offline state. Messages still waiting to be sent are shown from the outbox. The thread refreshes when the connection comes back. |
| **Possible anti-patterns** | Stuck progress notification, Blocked application |
| **Caching and retrieving strategy** | N/A |
| **Storage type** | Local > Private > DB (outbox only) |
| **Stored data type** | Pending messages |
| **Author** | Carla González Mina |

### EC6. Meeting points without a connection

| | |
|---|---|
| **Event description** | The user opens the meeting point screen and the meeting points can't be downloaded. |
| **System response** | The app uses the last meeting points it loaded, or the pre-mapped safe campus points bundled with the app, so the user can still pick a place. |
| **Possible anti-patterns** | Lost content (blank map), Blocked application |
| **Caching and retrieving strategy** | Network falling back to cache, then to bundled data |
| **Storage type** | Local > Private > Cache (memory) + bundled app data |
| **Stored data type** | List of meeting points |
| **Author** | Carla González Mina |

### EC7. Analytics events while offline

| | |
|---|---|
| **Event description** | The app records analytics events (screen views, listings opened, messages, smart matches) while there is no connection, or the app crashes. |
| **System response** | Events are written to disk first and sent to the backend in batches of 20, or every 15 s. A batch that fails stays queued for the next attempt, so no business-question data is lost. |
| **Possible anti-patterns** | Lost content (lost data) |
| **Caching and retrieving strategy** | N/A |
| **Storage type** | Local > Private > Files (`pending.jsonl`) |
| **Stored data type** | One JSON line per event |
| **Author** | Daniel Diab (disk queue), Carla González Mina (HTTP sink to the backend) |

### EC8. Logging in or creating an account without a connection

| | |
|---|---|
| **Event description** | The user tries to log in or register while offline. |
| **System response** | The button shows progress only while the request is in flight. Then a clear message appears (*"Can't reach the server. Check your connection and try again."*) and the typed data stays in the form. |
| **Possible anti-patterns** | Stuck progress notification, Non-informative message, Lost content (lost text) |
| **Caching and retrieving strategy** | N/A |
| **Storage type** | N/A |
| **Stored data type** | N/A |
| **Author** | Daniel Diab |

# Eventual Connectivity Strategies

## Kotlin App

- **Network monitoring.** `NetworkConnectivityObserver` listens to Android's `ConnectivityManager` default network and exposes `isOnline` as a `StateFlow`. The UI collects it to show offline banners in Home, Sell and Chat, and the app uses it to react when the connection comes back.
- **Online-first with cache fallback (Home, meeting points).** The app always asks the server first. If that fails, it shows the last saved copy and says how old it is.
- **Offline-first writes with an outbox (publishing, chat).** User actions are first written to Room and shown in the UI immediately. Sending them is a separate step, so the user never waits on the network or loses what they did.
- **Background synchronization with WorkManager.** `OutboxWorker` runs only with a `CONNECTED` network constraint. It retries with exponential backoff and survives app restarts and reboots, so queued items are sent even if the app is closed when the signal returns. The work is unique (`APPEND_OR_REPLACE`), so a sync that is already running is never duplicated.
- **Clear ending for every item.** Each queued item ends as *sent* (removed), *retry later* (no network, 5xx, expired session) or *refused* (4xx, shown with the server's reason). Messages to the same conversation stop at the first failure, so they never arrive out of order.
- **Per-user outbox.** Each queued row stores its owner. Only that user's session sends it, so another account logging in on the same phone never posts in someone else's name.
- **Refresh on reconnect.** When the connection returns, Home reloads its listings and the outbox is flushed immediately.

# Caching Strategies

## Kotlin App

| Where | Strategy | Tool | Why | Author |
|---|---|---|---|---|
| Home listings | Network falling back to cache. Every successful response replaces the cache, so sold or removed listings disappear. | Room (`cached_materials`) | Listings change often, so the server is the source of truth. The cache only guarantees the feed is never empty offline and keeps the same order as the server. | Daniel Diab |
| Chat photos | Cache first, then network. Each URL is downloaded once per session. | In-memory map of `ImageBitmap` (`RemoteImage`) | Scrolling a conversation shouldn't download the same photo again, which saves mobile data and battery. | Carla González Mina |
| Meeting points | Network falling back to the last response, then to bundled data | In-memory repository cache + bundled points | Safe campus spots rarely change, and the meeting flow must always offer a place. | Carla González Mina |
| Notifications | Network falling back to the last response for the same user | In-memory repository cache | Notifications stay visible after a failed refresh, and are never shown to another user. | Carla González Mina |

# Multi-Threading / Concurrency Strategies

## Kotlin App

Android allows real multi-threading. We use **Kotlin coroutines** with dispatchers so the main (UI) thread only renders, and any work that may block runs on another thread.

- **`Dispatchers.Default` for CPU work.** Mapping server DTOs to Room entities and to UI models runs on Default (`MaterialRepository`), so large lists don't freeze scrolling.
- **`Dispatchers.IO` for blocking I/O.** Image downloads and decoding (`RemoteImage`) and session persistence (`SessionManager` scope) run on IO.
- **Room's own executor.** All DAO calls are `suspend` functions or `Flow`s, so Room runs them off the main thread and the UI observes the outbox reactively.
- **Reactive streams (`Flow` / `StateFlow`).** The network state, the outbox tables and the chat state are streams. The ViewModels collect them in `viewModelScope`, and Compose recomposes only what changed.
- **Background worker (WorkManager + `CoroutineWorker`).** Outbox sync runs outside the UI lifecycle, in its own worker thread, with constraints and retries managed by the OS.
- **Debouncing with `collectLatest`.** Draft auto-save waits 400 ms after the user stops typing, and cancels the previous pending write, instead of writing to disk on every key.
- **Periodic polling in a coroutine.** The open chat refreshes on a timer inside `viewModelScope`, and the job is cancelled when the screen closes.
- **Batching.** Analytics events are sent in batches by size or time instead of one request per event.
- **Thread-safe callbacks.** The `ConnectivityManager` callback runs on a system thread and only writes to a `StateFlow`, which is safe to read from the main thread.

# Local Storage Strategies

## Kotlin App

| Type | What is stored | Tool | Feature | Author |
|---|---|---|---|---|
| **Local > Private > DB** | Cached listings (`cached_materials`), queued listings (`pending_listings`), queued chat messages (`pending_messages`) | Room (SQLite) + KSP | Offline Home, offline publishing, offline chat | Daniel Diab |
| **Local > Private > Preferences** | Session (JWT, user id, email, name) | Jetpack DataStore (`session`) | Persistent login | Carla González Mina |
| **Local > Private > Preferences** | Unfinished listing draft as JSON | Jetpack DataStore (`sell_draft`) + Gson | Sell draft auto-save | Daniel Diab |
| **Local > Private > Files** | Pending analytics events (`pending.jsonl`) | App-specific files | Analytics pipeline | Daniel Diab |

We chose Room for data that is structured, queried and observed (lists of listings and messages with states). DataStore is for small key-value data that is read whole: the session and a single draft. A file is for an append-only log of events.

# Features implemented this sprint, by author

## Kotlin App

| # | Feature | What it does | Files | Author |
|:-:|---|---|---|---|
| 1 | Account registration | Name, major, institutional email (`.edu` / `.edu.co`), password with confirmation, against `POST /auth/register`. Errors such as "email already taken" appear in the form, and a successful registration starts the session. | `screens/auth/RegisterScreen`, `data/auth/AuthRepository`, `data/remote/AuthApi`, `navigation/CampusSwapApp` | Daniel Diab |
| 2 | Input validation and limits | Shared rules for every form: names letters-only, emails without spaces, passwords 8–72 characters with letters and numbers, prices $1.000–$5.000.000 COP formatted while typing, title and description minimums with counters, length limits in search, alerts, address and chat, max 5 units per cart item, address required for home delivery. | `domain/InputValidation`, `components/Formatting`, `screens/sell/SellScreen`, `screens/cart/*`, `screens/search/SearchScreen`, `screens/home/AlertsScreen` | Daniel Diab |
| 3 | Copy/paste blocking | No copy, cut or paste menu in the auth and sell fields; passwords also reject pasting from the keyboard clipboard. | `components/NoClipboard`, `screens/auth/*`, `screens/sell/SellScreen` | Daniel Diab |
| 4 | Filled bottom-bar icons | The active tab shows a filled icon and a bold label. | `components/CampusIcons`, `navigation/BottomNavBar`, `navigation/Destinations` | Daniel Diab |
| 5 | Offline Home | Room cache of listings, offline banner showing the age of the saved copy, automatic refresh on reconnect. | `data/local/CampusSwapDatabase`, `data/materials/MaterialRepository`, `data/connectivity/ConnectivityObserver`, `components/OfflineBanner`, `screens/home/HomeScreen` | Daniel Diab |
| 6 | Offline publishing | Outbox in Room plus `OutboxWorker` (WorkManager) that sends listings with `POST /materials`; "Waiting to publish" and "Not published" states with Discard. | `data/sync/*`, `data/local/CampusSwapDatabase`, `data/materials/MaterialRemoteDataSource`, `screens/sell/SellScreen`, `screens/product/ProductDetailScreen`, `components/ProductCard` | Daniel Diab |
| 7 | Sell draft auto-save | The draft is saved to DataStore while typing and restored when the form is opened again. | `data/local/DraftStore`, `screens/sell/SellScreen` | Daniel Diab |
| 8 | Real chat with the backend | Replaces the simulated chat: messages and meeting proposals come from `/chatrooms` and `/messages`, the open thread refreshes by polling, and messages are sent through the offline outbox. | `data/ChatRepository`, `data/ChatRoomRepository`, `data/remote/ChatRoomsApi`, `data/remote/MessagesApi`, `screens/chat/ChatViewModel`, `screens/chat/ChatScreen` | Carla González Mina |
| 9 | Conversations inbox | List of the user's conversations with the last message and unread count, so sellers can open and answer conversations. | `data/ConversationsRepository`, `screens/chat/ConversationsViewModel`, `screens/chat/MessagesScreen` | Carla González Mina |
| 10 | Photos in the chat | Send a photo from the camera or the gallery; it is uploaded with `POST /uploads` and shown with an in-memory image cache. | `data/remote/UploadsApi`, `components/RemoteImage`, `screens/chat/ChatScreen`, `res/xml/file_paths.xml` | Carla González Mina |
| 11 | Campus map | The meeting point screen draws the real campus, with buildings, streets, paths and green areas. | `screens/meeting/CampusGeometry`, `screens/meeting/CampusMapProjection`, `res/raw/campus_buildings.json`, `screens/meeting/MeetingPointScreen` | Carla González Mina |
| 12 | Shared meeting point | The other person is anchored to a meeting point both sides can see, and the screen explains the point that is on screen. | `data/location/CounterpartLocationSource`, `screens/meeting/MeetingPointViewModel`, `domain/MeetingPointRanking` | Carla González Mina |
| 13 | Contact-seller event | The first chat message is reported to the backend as contacting the seller, completing the data for BQ2. | `analytics/AnalyticsEvent`, `analytics/BackendEventMapper`, `screens/chat/ChatViewModel` | Carla González Mina |

## Summary by person

| Author | Features owned |
|---|---|
| **Daniel Diab** | Account registration, input validation and limits, copy/paste blocking, filled bottom-bar icons, offline Home (Room cache, network monitor, banners), offline publishing (outbox and WorkManager), sell draft auto-save |
| **Carla González Mina** | Real chat with the backend, conversations inbox, photos in the chat with image cache, campus map, shared meeting point, contact-seller analytics event |
