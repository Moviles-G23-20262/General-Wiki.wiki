[<- Back to Home](./Home)
# Selected Problem

**Marketplace:** 
   > *"In the university communities there is usually a waste of resources, (i.e.) the academic materials required for the courses. Since frequently, these are bought for a class and once the course is over, they are never used again and instead they are kept and forgotten or thrown away. Additionally, it is sometimes hard to find these resources and buying them brand-new can be very expensive and many students are willing to use second-hand materials provided by their peers. The existing marketplaces do not provide the required alternatives to find the specific elements for the courses, at least not to the extent at which a university community itself can. Currently used alternatives, such as groups in social networks are not organized nor trustworthy enough."*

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