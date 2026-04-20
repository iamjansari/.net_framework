## 2024-05-23 - Accessibility Descriptions for Visual Animation Controls
**Learning:** When using controls for visual animation effects (like trackbars controlling animation speed), always provide an explicit `AccessibleDescription` explaining the conceptual effect of the value change. The visual feedback is inherently inaccessible to screen readers, so this description is crucial.
**Action:** Always verify that controls interacting with visual animations have an `AccessibleDescription`.
