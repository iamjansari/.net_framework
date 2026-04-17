## 2026-04-17 - Added Accessibility Attributes to Trackbar for Flow Rate Control
**Learning:** For purely visual animations controlled by trackbars in Windows Forms, standard accessibility attributes aren't sufficient because the visual feedback is inherently inaccessible to screen readers.
**Action:** When adding accessibility to interactive UI elements controlling visual simulations, always provide an explicit `AccessibleDescription` explaining the conceptual effect of the value change, in addition to `AccessibleName` and `AccessibleRole`.
