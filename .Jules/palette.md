## 2026-04-02 - [WinForms Accessibility Equivalents]
**Learning:** WinForms doesn't use HTML/ARIA attributes like `aria-label`. Instead, accessibility for screen readers is achieved using `AccessibleName`, `AccessibleDescription`, and `AccessibleRole` properties on the control.
**Action:** Always check and utilize the `Accessible*` properties natively supported by Windows Forms controls to ensure proper screen reader support.
