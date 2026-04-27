## 2024-03-20 - Adding Accessibility to Purely Visual Controls
**Learning:** Purely visual animation effects controlled by UI elements (like a TrackBar controlling flow rate or animation speed) are inherently inaccessible to screen readers without explicit descriptions. Users with visual impairments receive no context from the visual change alone.
**Action:** When an interactive UI element controls a visual animation, always provide an explicit `AccessibleDescription` (or equivalent ARIA property) explaining the conceptual effect of the value change.
