## 2026-04-24 - [Accessible Animation Feedback]
**Learning:** Visual animation controls in Windows Forms, such as trackbars controlling animation speed or liquid flow rates, require explicit `AccessibleDescription`s explaining their conceptual effect because their visual feedback is inherently inaccessible to screen readers.
**Action:** Always add explicit `AccessibleDescription` properties to Windows Forms controls that drive purely visual effects.
