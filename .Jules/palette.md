## 2024-05-24 - Provide Context for Visual Animations
**Learning:** For purely visual animation effects (e.g., trackbars controlling animation speed), always provide an explicit `AccessibleDescription` explaining the conceptual effect of the value change, as the visual feedback is inherently inaccessible to screen readers.
**Action:** When adding accessible properties to controls affecting animations, ensure `AccessibleDescription` clarifies what changing the value conceptually achieves (e.g., "Controls the flow rate...").
