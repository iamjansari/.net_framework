## 2024-03-24 - Accessibility for Visual Animations
**Learning:** For purely visual animation effects (e.g., trackbars controlling animation speed), screen readers do not provide automatic context since the effect is visual.
**Action:** Always provide an explicit `AccessibleDescription` (along with an `AccessibleName`) explaining the conceptual effect of the value change on the controls that govern the animation.
