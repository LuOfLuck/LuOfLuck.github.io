## 2025-08-31 - [Icon-only Buttons Accessibility]
**Learning:** Found an accessibility issue pattern in the app's components where interactive icon-only elements (like the mobile navigation toggler and the "Back to top" button) lack accessible names. The "Back to top" element was also using a non-semantic `div` tag instead of a `button` tag.
**Action:** Always ensure that icon-only buttons include an `aria-label` attribute and use semantic HTML elements (e.g., `<button>` instead of `<div>`) to improve screen reader accessibility and keyboard focusability.
