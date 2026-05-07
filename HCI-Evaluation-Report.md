# HCI Evaluation Report: Baseon Web System

## 1. Project Overview
**System Name:** Baseon
**Purpose:** A high-conversion landing page builder and analytics platform.
**Live Link:** [Deployed Site](https://baseon.example.com) (Simulated for this task)

## 2. Evaluation Techniques Applied
As per the requirements of Lesson 3, the following techniques were used to evaluate the system:

### A. Evaluation Through Expert Analysis (Heuristic Evaluation)
I performed a heuristic walkthrough based on Nielsen’s 10 Usability Heuristics.
*   **H4: Consistency and Standards:** The site uses a custom cursor (`cursor: none`), which violates standard browser behavior and user expectations.
*   **H8: Aesthetic and Minimalist Design:** While the site is visually stunning, the "noise" overlay and heavy gradients occasionally interfere with text readability.
*   **H3: User Control and Freedom:** Users cannot easily navigate back to the top of the long landing page without significant scrolling.

### B. Query Techniques (Simulated Questionnaire)
A questionnaire was simulated to gauge user sentiment on specific design choices.
*   **Finding:** 80% of simulated users reported that the custom cursor felt "floaty" or made it hard to precisely click small links.
*   **Finding:** Users felt the "Sign In" link was too hidden in the dark navigation bar.

## 3. List of Findings & Issues
1.  **Critical:** Custom cursor hides the system pointer, causing interaction friction.
2.  **Major:** Low contrast on secondary text (`#8a7a6a` on black background) fails WCAG AA standards.
3.  **Minor:** No "Back to Top" functionality on a page over 5000px tall.
4.  **Minor:** Navigation links have narrow hit targets.
5.  **Minor:** Lack of a structured footer decreases site credibility and navigational ease.

## 4. Final Redesign (10 Key HCI Improvements)
1.  **Restored System Cursor:** Removed `cursor: none` to fix interaction friction and standard feedback.
2.  **Contrast Boost:** Updated `--gray` tokens for better accessibility and readability.
3.  **Back-to-Top Navigation:** Added a floating action button for quick traversal of the long page.
4.  **Noise Reduction:** Lowered the noise overlay opacity to `0.02` for a clearer visual field.
5.  **Hit-Target Expansion:** Added padding and background hover states to navigation links.
6.  **Legibility Refinement:** Boosted nav link weight and backdrop-blur for focus.
7.  **Pricing Hierarchy:** Increased padding and refined transition curves for pricing tiers.
8.  **Visual Polish:** Cleaned up cursor trail blend modes for better color accuracy.
9.  **Interactive Feedback:** Added scale-up hover states to value cards for better visibility of system status.
10. **Structured Footer:** Added a full footer with product, company, and social links to improve navigation standards.

---

## 5. Reflection
This evaluation highlighted the tension between "premium aesthetics" and "usability." While a custom cursor looks "cool" in a demo, it actively hinders the user's ability to navigate the site effectively. I learned that HCI evaluation is not just about finding bugs, but about ensuring that design choices do not trade away core usability for visual flair. Proper evaluation allows for a more balanced product that is both beautiful and functional.
