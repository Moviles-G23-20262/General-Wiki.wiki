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