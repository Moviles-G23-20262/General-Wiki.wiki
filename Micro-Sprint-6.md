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

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/5d8896b0-35ad-4455-8afe-c05dce2b1a7a" />

### 2.1 Colour Palette and Rationale

The visual identity uses a focused palette built around deep navy, multiple shades of blue, and soft blue-lavender tones. This combination creates a modern, polished, and approachable aesthetic while providing a clear visual hierarchy across the application's interface.

* **Deep Navy — `#0E122F`:** Used as the darkest foundational color for high-emphasis elements, primary text, headings, navigation components, and other areas requiring strong contrast. Its deep tone provides a sense of stability and gives the interface a strong visual foundation.

* **Primary Blue — `#202A6A`:** Used for primary interface elements such as buttons, important actions, active navigation states, and prominent UI components. It provides strong contrast while maintaining the application's blue visual identity.

* **Accent Blue — `#3B4DC4`:** Used as the primary accent color for interactive elements, links, highlights, selected states, and other components that need to attract the user's attention. Its brighter tone establishes a clear distinction from the darker primary colors.

* **Secondary Blue — `#8B94D0`:** Used for secondary interface elements, supporting text, borders, icons, inactive states, and other lower-emphasis components. This softer blue helps establish visual hierarchy without competing with primary actions.

* **Light Blue — `#C6C9E2`:** Used primarily for light surfaces, backgrounds, cards, subtle highlights, and decorative elements. Its pale tone provides visual separation while keeping the interface clean and lightweight.

The application should maintain these five colors as its core visual identity. Additional colors should be avoided unless they are required for functional states such as errors, warnings, or success indicators. Opacity and tonal variations of the established palette may be used when additional visual hierarchy is required.

### 2.2 Typography & Fonts

The typography system uses three dedicated typefaces, each assigned a specific role within the interface:

* **Heading Font — Fraunces:**

  * *Usage:* Screen titles, major headings, section headers, prominent metrics, and other high-emphasis display text.
  * *Rationale:* Fraunces is a distinctive serif typeface that gives the interface a refined and expressive character. Its strong contrast and organic forms create a visual identity that feels sophisticated while remaining approachable.

* **Body Font — Outfit:**

  * *Usage:* Paragraphs, item descriptions, form fields, buttons, navigation elements, labels, prices, and other general interface content.
  * *Rationale:* Outfit provides a clean, contemporary sans-serif appearance with excellent readability across digital interfaces. Its geometric construction complements the structured blue color palette while keeping the interface modern and accessible.

* **Monospace Font — JetBrains Mono:**

  * *Usage:* Source code, code snippets, technical identifiers, terminal commands, and other content that benefits from a fixed-width typeface.
  * *Rationale:* JetBrains Mono is specifically designed for programming and technical content. Its distinct character shapes and consistent spacing improve readability when displaying code and other monospaced information.

The typography hierarchy should therefore follow **Fraunces for headings, Outfit for body and interface text, and JetBrains Mono for monospace code**, maintaining consistent font usage throughout the application.


### 2.3 Icons and Imagery
* **Iconography:** Clean, modern line icons with rounded strokes (Material Design Icons / Feather Icons) representing essential navigation: *Home*, *Search*, *+ Sell*, *Cart*, and *Profile/Seller*. Specialized status badges (star ratings, condition tags, verified checks) feature consistent 2px stroke weighting.
* **Imagery Standard:** 
  * *Product Photography:* Displayed in fixed aspect-ratio rounded containers (12px border radius) to maintain uniform grid alignment.
  * *Brand Mascot:* Minimalist raccoon icon with a badge container serving as the platform identifier on splash and onboarding screens.

### 2.4 UI Prototype

The UI prototype was made with Figma Make, you can see it [here](https://lilac-jazz-20250877.figma.site/)

The proposed wireframes standardize authentication, profile information, and product publication through shared components and consistent interactions. These flows follow the colour palette, typography hierarchy, and imagery standards defined in Sections 2.1 until 2.3. 

**Authentication and Login Assets**
* **Brand Identity:** The login screen should use the CampusSwap mascot and badge container consistently with the application's visual identity. Outfit is used for headings, Nunito for labels and buttons, and Inter for supporting information.
* **Email Access:** The proposed form includes *email* and *password* fields, aligning the interface with the verified university community described in the value proposition. Verified status requires a separate verification step.
* **Primary Action:** The *Log in* button uses deep violet (`#734A91`) and a consistent rounded shape. Password visibility controls and persistent field labels support form completion.
* **Feedback:** Empty, loading, and error states provide clear guidance. Validation messages appear beside the relevant fields, and demonstration access remains separate from the intended login experience.
* **Supporting Navigation:** Registration and password-recovery links should connect to their corresponding flows when available. Successful simulated authentication leads to *Home*.

<p align="center">
<img width="500" height="600" alt="image" src="https://github.com/user-attachments/assets/8bfdd32b-e078-4818-ae07-f644d2462172" />
</p>

**Profile and Seller Interface**

* **User Identity:** The proposed profile displays an avatar, display name, and institutional verification status without publicly exposing the full institutional email address.
* **Community Trust:** Ratings follow a consistent visual treatment. Users without reviews receive a *No reviews yet* state instead of a fabricated score.
* **Listing Overview:** A *My listings* section provides access to the user's published items. Cards reuse the image containers, prices, and condition badges defined for product publication.
* **Visual Consistency:** The profile reuses the typography and components of the authentication and publishing screens. A single label should be agreed for the existing *Profile/Seller* navigation destination.

<p align="center">
<img width="500" height="600" alt="image" src="https://github.com/user-attachments/assets/6a5c7618-c4fe-4cd6-92ea-fff6f66278b9" />
</p>

**Sell Product Publishing Flow**

The proposed flow organizes publication into product information, academic classification, review, and confirmation:

1. **Product Information and Photo Upload:** An *Add photos* area offers camera and gallery options, image previews, removal controls, and cover-photo selection. The form includes title, description, category, and price with an explicit currency label. Failed uploads should allow a retry without losing the remaining form data.
2. **Course Selection and Condition:** A searchable selector displays course codes and names to support academic classification. A *Not associated with a course* option is proposed for general-purpose items, subject to the team's classification rules. Sellers select exactly one condition badge: *Like New*, *Good*, or *Fair*.
3. **Listing Review:** A preview displays photos, title, price, description, category, course, condition, and seller information. An *Edit* action allows corrections while preserving previously entered information.
4. **Publication Feedback:** The *Publish listing* action displays a loading state followed by confirmation or a recoverable error. Successful simulated publication offers *View listing* and *Back to Home* actions.

<p align="center">
<img width="500" height="600" alt="image" src="https://github.com/user-attachments/assets/15613054-5c0f-4094-a366-cff261561bd5" />
</p>

**Flow Consistency and Navigation**

* **Entry Point:** The central *Sell* action opens the publishing flow.
* **Sequential Navigation:** *Continue*, *Back*, and *Review listing* actions use consistent placement and preserve information when moving between steps.
* **Exit Behaviour:** Leaving an unfinished listing should request confirmation before discarding changes. The proposed focused form temporarily hides BottomNav and restores it when returning to a main destination.
* **Profile Integration:** Listing previews, product details, and *My listings* should share the same product presentation and condition labels.
* **Prototype Scope:** Authentication, image upload, and publication may be simulated for this design deliverable. Evidence should clearly distinguish completed frames from planned interactions.

### 2.5 Navigational Patterns
The mobile app leverages established, ergonomic Android/iOS interaction patterns:
* **Persistent Bottom Navigation Bar (BottomNav):** Anchors the 5 primary destinations (*Home*, *Search*, *+ Sell*, *Cart*, *Seller*). The central *+ Sell* action uses an elevated Floating Action Button (FAB) style to give primary affordance to item publication.
* **Direct Category Filtering (Horizontal Chips):** A single-tap horizontal scrolling chip container allows quick context switching across inventory domains (*All*, *Calculators*, *Textbooks*, *Lab Supplies*).
* **Hierarchical Stack Navigation:** Drill-down interactions (e.g., selecting a product card from the search grid) push to a full-screen detailed product view with a top-left back navigation chevron (`←`).
* **Modal Sheets for Fast Action:** Search refinement and filtering parameters open via bottom sheets, allowing users to apply filters without losing context.