## 2026-04-09 - Adding accessibility attributes to Windows Forms controls
**Learning:** In Windows Forms projects, ARIA attributes do not apply. Instead, we must use `AccessibleName`, `AccessibleDescription`, and `AccessibleRole` to provide equivalent screen reader support.
**Action:** When working on Windows Forms, directly modify the `InitializeComponent` method in the `.Designer.cs` file to add these properties to the controls, ensuring native accessibility support without altering backend logic.
