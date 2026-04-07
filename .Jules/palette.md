## 2024-05-24 - Accessibility for WinForms Visual Animations
**Learning:** WinForms controls that control visual animations (like a TrackBar controlling fluid speed) need explicit `AccessibleDescription`, `AccessibleName`, and `AccessibleRole` as the visual feedback is inherently inaccessible to screen readers.
**Action:** Always add ARIA-equivalent accessibility properties (`AccessibleName`, `AccessibleDescription`, `AccessibleRole`) to WinForms controls that drive animations or purely visual effects to explain their conceptual impact.
