[<- Back to Home](./Home)
# Problem, Solution, Revenue Model & Value Proposition

## Selected Problem

In university communities there is a massive waste of academic resources. Students frequently buy materials like textbooks, calculators, lab equipment, design tools; for a single course and never use them again once it ends, so items pile up in bedrooms or get thrown away. At the same time, other students in the same institution need those exact items for courses they are currently taking.

Today this exchange happens through disorganized, informal channels: Facebook Marketplace, WhatsApp groups, MercadoLibre; that are unorganized, open to non-students, and give buyers no reliable way to verify whether an item matches the exact edition or condition their course actually requires. This creates friction on both sides: sellers give up trying to find a buyer and let items go to waste, while buyers waste time scrolling through irrelevant posts, hesitate to commit to purchases they can't verify, and often default to buying new out of distrust, even when a used option would be cheaper and just as good.

Our user research (interviews and empathy maps with students such as Isabella, Maria, Valentina, Mateo, and Camilo) validated this across both sides of the transaction: sellers waste time answering repetitive questions from non-serious buyers and worry about sharing personal contact information; buyers treat every purchase as a manual research task, cross-referencing tabs and screening seller history because no shared trust standard exists.

## Proposed Solution

**CampusSwap** is a peer-to-peer marketplace restricted to verified students of Universidad de los Andes, built to turn wasted academic materials into a trustworthy, organized, course-specific exchange for books, calculators, lab equipment, and design tools.

The solution is organized around three core fronts, drawn directly from our personas and Context Canvas:

- **Course-specific search.** Listings are filtered by faculty, degree, and course code, so students find exactly what their syllabus requires instead of scrolling through irrelevant posts.
- **Trust and safety.** Access is gated by institutional email (OAuth with the University Identity Provider), every listing requires real photos and a condition tag, and both sides rate each other after the exchange.
- **Privacy and safe coordination.** Buyers and sellers negotiate through in-app messaging — never exposing a personal phone number — and agree on a pre-mapped, safe, on-campus meeting point for the handoff.

On top of this core, smart features differentiate the product further: an **AI price suggestion** that proposes a fair price range from a photo of the item, and **smart matching** that notifies a student when a new listing matches their wishlist or current courses. Payments always stay outside the platform; the exchange happens in person on campus, so CampusSwap never stores payment credentials.

## Revenue Model

Because payments are intentionally kept off-platform (in-person, cash or peer-to-peer transfer, for trust and safety reasons), CampusSwap cannot monetize through transaction fees or payment processing. The proposed model is therefore **freemium**, monetizing visibility and convenience rather than the exchange itself:

- **Free core experience:** publishing listings, course-based search, in-app messaging, ratings, and meeting-point coordination remain free for all verified students; this protects adoption and trust, which are the platform's main value drivers.
- **Boosted/featured listings:** sellers under time pressure (e.g., graduating students like Camilo) can pay a small fee to promote a listing or bundle to the top of search results and category pages for a limited time.
- **Premium seller tools:** an optional subscription for frequent sellers (e.g., Mateo) offering advanced analytics on their own listings (views, contact rate), unlimited AI price suggestions, and priority placement in smart-matching notifications.
- **Institutional partnerships:** potential future revenue from partnering with the university (e.g., co-sponsored sustainability initiatives, bookstore buy-back integration) rather than charging students directly, aligned with the platform's non-profit, community-first positioning.

## Value Proposition

For university students who need affordable, specific academic materials and want to responsibly get rid of the ones they no longer use, **CampusSwap** is a peer-to-peer marketplace exclusive to verified students that makes buying and selling academic materials organized, trustworthy, and course-specific, unlike general marketplaces or informal WhatsApp groups, which are disorganized, open to non-students, and offer no way to verify condition or edition.

CampusSwap gives:
- **Buyers** (Maria, Valentina) confidence to purchase used items through verified sellers, structured condition proof, and course/edition-specific filtering, replacing manual, tab-by-tab research with a single trustworthy view.
- **Sellers** (Isabella, Mateo, Camilo) a fast, privacy-preserving way to reach the exact students who need their items, without the inefficiency and repetitive back-and-forth of WhatsApp groups.
- **The university community** a more sustainable, lower-waste ecosystem for academic materials, with data (Section 5 & 7) that lets the platform continuously validate and improve trust, pricing, and matching over time.

# Context Canvas
<img width="2398" height="800" alt="Context-Canvas MOVILES drawio" src="https://github.com/user-attachments/assets/de801518-e85c-45a1-8a11-30a9ec4404a4" />
Link: 

# Functional Scenarios

Personas used: Isabella (seller/buyer), Maria (comparison-driven buyer), Valentina (budget-conscious first-year buyer), Mateo (frequent seller/opportunistic buyer), Camilo (graduating bulk seller).

---

## Scenario 1 Publishing a Course-Tagged Listing
**Related to:** PAS 1 (Unused materials with no organized resale channel)

| Element | Description |
|---|---|
| **Persona action** | Isabella opens CampusSwap between classes and creates a new listing for her unused Introduction to Economics calculator. She selects her faculty, degree, and the exact course code (ECON-1101) from a dropdown instead of typing free text. |
| **System reaction** | The app validates the course code against the Course Catalog Service, auto-fills the faculty/degree fields from her verified student profile, and publishes the listing to the Listing Service, making it immediately visible in ECON-1101 filtered searches. |
| **Execution context** | Isabella is on campus Wi-Fi, has 6 minutes between classes, is using a mid-range Android phone, and is logged in with her verified institutional session. |

---

## Scenario 2 Adding Condition Proof to a Listing
**Related to:** PAS 2 (Buyers distrust used items with no proof of condition)

| Element | Description |
|---|---|
| **Persona action** | Isabella attaches three real photos of her book (cover, spine, and a page with highlighting) and selects the "Fair" condition tag before publishing. |
| **System reaction** | The app compresses and uploads the photos to the Media Storage Service, blocks submission if fewer than the minimum required photos are attached, and displays the condition tag prominently on the listing card in search results. |
| **Execution context** | Isabella is in a dorm room with average lighting and a stable but not fast home Wi-Fi connection; storage on her phone is limited, so photo compression matters. |

---

## Scenario 3 Comparing Listings Side by Side
**Related to:** PAS 3 (Buyers manually cross-reference listings and sellers across tabs)

| Element | Description |
|---|---|
| **Persona action** | Maria searches for "Calculus I textbook" and opens the comparison view to see three matching listings from different sellers at once. |
| **System reaction** | The Search & Ranking Service returns matching listings ranked by relevance and displays price, condition, and seller rating together in a single comparison screen, without needing Maria to open separate listing pages. |
| **Execution context** | It is the first week of the semester, so search volume is high; Maria is on campus Wi-Fi during a break between classes. |

---

## Scenario 4 Checking Seller Reputation Before Messaging
**Related to:** PAS 4 (No shared trust/reputation standard across sellers)

| Element | Description |
|---|---|
| **Persona action** | Before contacting a seller, Maria taps on the seller's profile to check their star rating, number of completed sales, and average response time. |
| **System reaction** | The Reputation Service returns the aggregated score computed only from verified completed transactions and flags the profile as "New seller" if there is not yet enough transaction history to generate a meaningful score. |
| **Execution context** | Maria is deciding between two sellers with similar prices; one is a first-time seller, so the cold-start case is triggered. |

---

## Scenario 5 Filtering by Exact Edition
**Related to:** PAS 5 (Uncertainty about exact textbook edition required)

| Element | Description |
|---|---|
| **Persona action** | Valentina filters listings for her Finance course by the exact edition (6th) required in her syllabus, instead of scrolling through all "Finance textbook" posts. |
| **System reaction** | The Course Catalog Service cross-references the course code with its required edition/ISBN, and the app hides listings that don't match that edition unless Valentina explicitly expands the filter to "all editions." |
| **Execution context** | It's the start of the semester, catalog data was just refreshed for the new term, and Valentina is on a tight book-buying budget. |

---

## Scenario 6 Verified-Only Access and Safe Meeting Point
**Related to:** PAS 6 (Fear of scams when paying upfront to strangers)

| Element | Description |
|---|---|
| **Persona action** | Valentina, a first-year student, tries to message a seller for the first time and is prompted to verify her institutional email before any chat is enabled. |
| **System reaction** | The Authentication & Verification Service confirms her @uniandes.edu.co address via OAuth, activates her account, and only then does the app suggest a pre-mapped, public, on-campus meeting point for the eventual handoff; no payment credentials are requested at any point. |
| **Execution context** | Valentina is a new user opening the app for the first time on her personal device; she is nervous about the transaction and reads the verification and safety messaging carefully. |

---

## Scenario 7 Persistent, Searchable Listing Feed
**Related to:** PAS 7 (Listings get buried in disorganized WhatsApp groups)

| Element | Description |
|---|---|
| **Persona action** | Mateo publishes a listing for a drafting set and does not have to repost it days later because messages don't get buried like in his old WhatsApp group. |
| **System reaction** | The Listing Service keeps the listing indexed and searchable until Mateo marks it sold or removes it, and the app automatically archives listings that remain unsold beyond a configurable time window. |
| **Execution context** | It's mid-semester, so listing turnover is moderate; Mateo expects the whole publishing flow to take under 2 minutes. |

---

## Scenario 8 Messaging Without Sharing a Phone Number
**Related to:** PAS 8 (Privacy concerns from sharing personal contact info)

| Element | Description |
|---|---|
| **Persona action** | A buyer messages Mateo about his drafting set through the in-app chat; Mateo replies and negotiates pickup details without giving out his personal phone number. |
| **System reaction** | The Messaging Service delivers messages in real time over WebSocket, sends a push notification for new messages, and never surfaces either party's phone number in the conversation by default. |
| **Execution context** | Mateo is walking between the Mario Laserna building and his next class, on patchy campus Wi-Fi, so the chat needs to degrade gracefully and sync once connectivity returns. |

---

## Scenario 9 Bundling Multiple Items Before Moving Out
**Related to:** PAS 9 (Bulk sellers under time pressure can't bundle items)

| Element | Description |
|---|---|
| **Persona action** | Camilo, moving out in two weeks, selects his drafting table, cutting mats, and scale rulers and groups them into a single bundle listing with one combined discounted price. |
| **System reaction** | The extended Listing Service stores the bundle as one grouped record with a combined price, while still keeping each item individually searchable so buyers looking for just a scale ruler can still find it inside the bundle. |
| **Execution context** | Camilo is under a strict move-out deadline, has many items to list quickly, and needs the bundling flow to stay fast so it doesn't slow down his listing session. |

---

## Scenario 10 Confirming a Pickup Time and Place
**Related to:** PAS 10 (Unreliable buyers reschedule pickups at the last minute)

| Element | Description |
|---|---|
| **Persona action** | Camilo agrees on a price with a buyer and uses the in-app scheduling feature to propose a specific pickup time and an on-campus location. |
| **System reaction** | The Meeting Coordination Service checks the suggested time against known class-schedule conflicts, requires both parties to confirm the appointment in-app, and sends a reminder notification to both shortly before the scheduled time. |
| **Execution context** | Camilo has already been burned by no-shows before, so he wants an explicit two-sided confirmation rather than an informal verbal agreement. |

---

## Scenario 11 Getting an AI-Suggested Price
**Related to:** PAS 11 (Sellers don't know how to price their items fairly)

| Element | Description |
|---|---|
| **Persona action** | Mateo takes a photo of his used scientific calculator while creating a listing and taps "Suggest a price." |
| **System reaction** | The AI Price Estimation Service analyzes the photo, cross-references similar past listings and their sale prices, and returns a suggested fair price range that Mateo can accept, adjust, or ignore — the final price is always his choice. |
| **Execution context** | Mateo has never sold this type of item before and has no reference for pricing it; the suggestion quality depends on there being enough historical listings for that item category. |

---

## Scenario 12 Getting Notified of a Matching Listing
**Related to:** PAS 12 (Students miss relevant listings buried among irrelevant ones)

| Element | Description |
|---|---|
| **Persona action** | Isabella had earlier saved "French textbook, any edition" to her wishlist. Days later, without opening the app, she receives a push notification that a matching listing was just published. |
| **System reaction** | The Smart Matching Service compares the new listing against all active wishlists and course/degree profiles, and triggers a push notification only for the students whose saved criteria match, avoiding notifying the whole user base. |
| **Execution context** | Isabella has notification permissions enabled and hasn't opened the app in three days; the match must be precise enough that she doesn't feel spammed by irrelevant alerts. |

# Quality Scenarios

| **Scenario Name**               | **Quality Attributes**            | **App Status and Context**                                                               | **Changes in the Context**                                                                            | **System Reaction**                                                                                                             |
| ------------------------------- | --------------------------------- | ---------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Image Upload Timeout**        | Eventual connectivity, Resilience | The user is uploading 5 high-res photos of a textbook to create a new listing.           | The user walks into an elevator and entirely loses their Wi-Fi and mobile data connection.            | The app saves the listing draft locally, alerts the user, and auto-resumes the upload silently once the connection is restored. |
| **Start of Semester Rush**      | Scalability, Performance          | The app is running with standard traffic loads during the summer break.                  | The first day of class hits, and active user traffic spikes by 1000% as everyone lists materials.     | The backend auto-scales its server instances to handle the concurrent load without degrading search query response times.       |
| **Payment Gateway Timeout**     | Security, Resilience              | A user is initiating a digital peer-to-peer payment via Nequi to secure a lab coat.      | The payment API takes longer than 15 seconds to respond due to external network issues.               | The app safely cancels the transaction block, informs the user of the timeout, and prevents double-charging.                    |
| **High Sun Glare**              | Usability, Accessibility          | The app is displaying the barcode scanner interface to verify a textbook edition.        | The user steps outside into direct, harsh sunlight, making the screen almost unreadable.              | The UI provides high-contrast visual cues and haptic feedback (a distinct vibration) to confirm a successful scan.              |
| **Rapid Scrolling**             | GUI Responsiveness, Performance   | The user is browsing a massive list of available engineering materials.                  | The user swipes down vigorously to scroll through hundreds of listings in seconds.                    | The app uses lazy loading and placeholder images to keep the frame rate smooth without freezing the UI.                         |
| **Unauthorized Access Attempt** | Security                          | A new user is on the registration screen attempting to create an account.                | The user inputs a generic email address (e.g., @gmail.com) instead of a university one.               | The system immediately rejects the input, explicitly explaining that only verified institutional emails are accepted.           |
| **Memory Pressure**             | Performance, Resilience           | The user has 15 other heavy apps open while writing a description for a used calculator. | The OS begins killing background tasks to reclaim memory while the user briefly switches to WhatsApp. | The app saves the text input state locally so it restores instantly when the user brings the app back to the foreground.        |
| **Screen Reader Navigation**    | Accessibility                     | The app is open on the main marketplace feed.                                            | A visually impaired user navigates the app using native OS screen reading tools (VoiceOver/TalkBack). | All UI elements, images, and buttons have descriptive alt-text and logical focus ordering for seamless voice navigation.        |
| **Database Outage**             | Availability, Resilience          | Users are actively browsing active listings on the app.                                  | The primary cloud database experiences a sudden crash and goes offline.                               | The app displays a friendly "maintenance" screen and serves cached offline data rather than crashing completely.                |
| **Foreign Exchange Student**    | Internationalization              | The app is installed on a smartphone where the OS default language is set to English.    | An exchange student opens the app to look for course materials.                                       | The app detects the device language and dynamically translates the static UI elements (menus, buttons) to English.              |
| **Dead Battery Mid-Chat**       | Resilience                        | A buyer and seller are chatting in the app to finalize a campus meeting spot.            | The buyer's phone battery dies immediately after they hit "send" on a message.                        | The message remains in a local pending state; upon reboot, the app syncs with the cloud and sends the message successfully.     |
| **Spam Listing Attack**         | Security, Availability            | The app is operating normally.                                                           | A botnet attempts to create thousands of fake, duplicate textbook listings within seconds.            | Rate limiting triggers, blocking the suspicious IP addresses and requiring a CAPTCHA challenge for rapid successive uploads.    |