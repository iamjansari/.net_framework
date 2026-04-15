## 2024-05-15 - [Add Explicit Description for Animation Speed Controls]
**Learning:** For purely visual animation effects (like a trackbar controlling liquid flow rate), screen readers need explicit descriptions of the conceptual effect of the value change, because the visual feedback is inherently inaccessible.
**Action:** When adding accessibility attributes to controls managing visual animations, always provide an `AccessibleDescription` that explains what changing the value actually does to the animation speed or visual state.
