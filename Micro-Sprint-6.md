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

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/5d338fd2-b19d-44a7-a252-1cba792a26d5" />

### 2.1 Colour Palette and Rationale

The visual identity uses a focused palette built around soft lilac, purple, deep violet, and a warm light green. The combination creates a modern, friendly, and approachable student-oriented aesthetic while maintaining sufficient contrast for functional UI elements.

* **Primary Light Purple — `#E0B0FF`:** Used as the main expressive brand color for prominent visual elements, selected highlights, illustrations, and decorative UI components. Its soft appearance reinforces the friendly and youthful character of the application.

* **Secondary Purple — `#A87BC7`:** Used as a supporting brand color for secondary actions, interface accents, selected states, and visual hierarchy. It bridges the lighter primary purple with the darker functional color.

* **Primary Deep Violet — `#734A91`:** Used for primary actions, important interactive elements, headings, icons, and high-emphasis UI components. The darker tone provides strong visual contrast while maintaining consistency with the purple-based identity.

* **Soft Green — `#EAF0CE`:** Used as a complementary accent and light surface color for highlighted sections, informational cards, positive states, and special content. Its warm, muted character balances the purple palette without introducing a visually aggressive accent.

The application should maintain a restrained use of these colors rather than introducing additional brand colors. Different shades may be produced through opacity or standard UI-state treatments when necessary, but the four colors above constitute the core visual identity.

### 2.2 Typography & Fonts

The typography system uses three dedicated typefaces, each with a clearly defined role:

* **Title Font — Outfit:**

  * *Usage:* Screen titles, major headings, prominent metrics, and other high-level display text.
  * *Rationale:* Outfit's geometric and contemporary appearance gives the interface a distinctive visual identity while remaining clean and highly legible.

* **Label Font — Nunito:**

  * *Usage:* Form labels, buttons, navigation labels, category labels, badges, and other short interface elements.
  * *Rationale:* Nunito's rounded forms complement the soft purple palette and contribute to the approachable and friendly character of the application.

* **Body Font — Inter:**

  * *Usage:* Item descriptions, paragraphs, search text, supporting information, prices, and other longer-form content.
  * *Rationale:* Inter provides excellent readability at small sizes and is optimized for dense digital interfaces, making it suitable for the application's functional and informational content.

The typography hierarchy should therefore follow **Outfit for titles, Nunito for UI labels, and Inter for body content**, maintaining consistent font usage throughout the application.


### 2.3 Icons and Imagery
* **Iconography:** Clean, modern line icons with rounded strokes (Material Design Icons / Feather Icons) representing essential navigation: *Home*, *Search*, *+ Sell*, *Cart*, and *Profile/Seller*. Specialized status badges (star ratings, condition tags, verified checks) feature consistent 2px stroke weighting.
* **Imagery Standard:** 
  * *Product Photography:* Displayed in fixed aspect-ratio rounded containers (12px border radius) to maintain uniform grid alignment.
  * *Brand Mascot:* Minimalist raccoon icon with a badge container serving as the platform identifier on splash and onboarding screens.

### 2.4 UI Prototype

The UI prototype was made with Figma Make, you can see it [here](https://lilac-jazz-20250877.figma.site/)

### 2.5 Navigational Patterns
The mobile app leverages established, ergonomic Android/iOS interaction patterns:
* **Persistent Bottom Navigation Bar (BottomNav):** Anchors the 5 primary destinations (*Home*, *Search*, *+ Sell*, *Cart*, *Seller*). The central *+ Sell* action uses an elevated Floating Action Button (FAB) style to give primary affordance to item publication.
* **Direct Category Filtering (Horizontal Chips):** A single-tap horizontal scrolling chip container allows quick context switching across inventory domains (*All*, *Calculators*, *Textbooks*, *Lab Supplies*).
* **Hierarchical Stack Navigation:** Drill-down interactions (e.g., selecting a product card from the search grid) push to a full-screen detailed product view with a top-left back navigation chevron (`←`).
* **Modal Sheets for Fast Action:** Search refinement and filtering parameters open via bottom sheets, allowing users to apply filters without losing context.