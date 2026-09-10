# Micro Sprint 6: Value Proposition & UI/UX Design Foundations

## 1. Value Proposition

### 1.1 Core Problem & Market Gap
University students frequently retain high-cost academic gear (calculators, lab coats, technical textbooks) that falls out of use after a single semester. Conversely, incoming students face prohibitive retail prices. Existing channels—primarily informal WhatsApp groups, general Facebook groups, and generic e-commerce platforms—present major frictions:
* **High Information Decay:** Postings in chat groups are volatile, get buried immediately, and offer no structured filtering by faculty, major, or course code.
* **Trust & Safety Vacuum:** Open platforms leave buyers vulnerable to counterfeit accounts, unverified item conditions, and unsafe off-campus transaction logistics.
* **Frictional Pricing & Matching:** Students struggle to assess fair second-hand valuation and spend excessive time coordinating meetups.

### 1.2 The Student Raccoon Value Proposition
**"One student's junk is another student's survival."**

Student Raccoon is a hyper-localized, closed-loop academic marketplace designed strictly for verified university peers. It differentiates itself from generic alternatives through three foundational pillars:
1. **Academic-Specific Taxonomy:** Items are mapped directly to university faculties, study programs, and course syllabi, eliminating irrelevant noise.
2. **Community-Grounded Trust:** Verification through institutional email ensures accountability, reinforced by peer ratings and explicit condition badges (*Like New*, *Good*, *Fair*).
3. **Smart Friction Reduction:** Automated wishlist matching, AI-assisted valuation suggestions, and designated safe on-campus meeting locations minimize communication friction.

---

## 2. UI/UX Design Specification

### 2.1 Colour Palette and Rationale
The visual identity transitions from informal notebook themes into a modern, accessible, and friendly campus ecosystem built on shades of lilac, deep violet, and warm neutrals:

* **Primary Color — Deep Violet (`#5A3E85` / `#6C4F8D`):** Applied to primary call-to-actions (e.g., *Log In*, *+ Sell* FAB button) and active states. Deep violet conveys stability, community focus, and visual authority while avoiding clinical or corporate stiffness.
* **Secondary Surface — Soft Lavender (`#EAE2F8` / `#F3EDFD`):** Used across application backgrounds, card containers, and category chips. This light hue reduces eye strain during prolonged browsing and creates a comfortable, approachable student aesthetic.
* **Accent & Notification Tone — Soft Butter Yellow (`#F3F9D2` / `#FDF4C8`):** Applied to highlight cards, demo credential blocks, and special offer banners (*Weekly Deal*). It provides contrast without aggressive visual alarm.
* **Functional States & Badges:**
  * *Condition Badges (`#E2F5E9` / `#4E9F6E`):* Soft green indicator for items tagged *Like New* or *Good*, reinforcing buyer confidence.
  * *Text / Contrast (`#2B2338`):* High-contrast dark charcoal violet for primary labels, ensuring compliance with mobile accessibility guidelines (WCAG AA).

### 2.2 Typography & Fonts
* **Brand & Display Header Font — Baloo 2 / Fredoka (Rounded Sans-Serif):**
  * *Usage:* Screen titles, logo treatment (*Student Raccoon*), category headers, and prominent metric tags.
  * *Rationale:* The soft, rounded geometric terminals convey friendliness, warmth, and playfulness without losing structural legibility.
* **Body & Functional UI Font — Inter / Roboto (System Sans-Serif):**
  * *Usage:* Form input labels, search fields, item descriptions, price tags, and ratings.
  * *Rationale:* Provides neutral horizontal pacing, optimal kerning, and crisp legibility on small mobile displays across various screen densities.

### 2.3 Icons and Imagery
* **Iconography:** Clean, modern line icons with rounded strokes (Material Design Icons / Feather Icons) representing essential navigation: *Home*, *Search*, *+ Sell*, *Cart*, and *Profile/Seller*. Specialized status badges (star ratings, condition tags, verified checks) feature consistent 2px stroke weighting.
* **Imagery Standard:** 
  * *Product Photography:* Displayed in fixed aspect-ratio rounded containers (12px border radius) to maintain uniform grid alignment.
  * *Brand Mascot:* Minimalist raccoon icon with a badge container serving as the platform identifier on splash and onboarding screens.

### 2.4 UI Prototype
The current UI prototype embodies the first iterative pass of key user flows:

| Screen Flow | Visual Reference | Key UI Elements |
| :--- | :---: | :--- |
| **Authentication & Onboarding** | ![Login Screen](imagen_4.png) | High-contrast input fields, branded mascot icon, clear CTA button, and accessible demo access panel. |
| **Home & Discovery Feed** | ![Home Screen](Captura_de_pantalla_2026-09-10_181802.jpg) | Dynamic search bar, persistent notifications & wishlist header, deal hero carousel, and academic category filters. |
| **Search Results & Catalog Grid** | ![Search Screen](Captura_de_pantalla_2026-09-10_181852.jpg) | Two-column product grid with condition tags, aggregate peer ratings, price labels, and fast filter triggers. |

### 2.5 Navigational Patterns
The mobile app leverages established, ergonomic Android/iOS interaction patterns:
* **Persistent Bottom Navigation Bar (BottomNav):** Anchors the 5 primary destinations (*Home*, *Search*, *+ Sell*, *Cart*, *Seller*). The central *+ Sell* action uses an elevated Floating Action Button (FAB) style to give primary affordance to item publication.
* **Direct Category Filtering (Horizontal Chips):** A single-tap horizontal scrolling chip container allows quick context switching across inventory domains (*All*, *Calculators*, *Textbooks*, *Lab Supplies*).
* **Hierarchical Stack Navigation:** Drill-down interactions (e.g., selecting a product card from the search grid) push to a full-screen detailed product view with a top-left back navigation chevron (`←`).
* **Modal Sheets for Fast Action:** Search refinement and filtering parameters open via bottom sheets, allowing users to apply filters without losing context.