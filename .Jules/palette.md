## 2024-05-14 - Screen Reader Support for Animation Trackbars
**Learning:** Visual animation controls (like a trackbar adjusting fill rate) provide zero context to screen readers without explicit `AccessibleName` and `AccessibleDescription`. The visual feedback is inherently inaccessible.
**Action:** Always provide explicit accessibility properties explaining the conceptual effect of value changes for purely visual controls.
