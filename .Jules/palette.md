## 2024-05-02 - Explain Conceptual Effects of Visual Controls to Screen Readers
**Learning:** For purely visual animation effects (e.g., trackbars controlling animation speed or flow rate in Windows Forms), the visual feedback is inherently inaccessible to screen readers.
**Action:** Always provide an explicit `AccessibleDescription` explaining the conceptual effect of the value change (e.g., "Higher values fill the bucket faster"), rather than just labeling the control type.
