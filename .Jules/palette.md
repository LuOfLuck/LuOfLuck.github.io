## 2026-08-26 - Back to top button accessibility
**Learning:** Found an interactive 'back to top' icon implemented as a `<div>` which makes it inaccessible via keyboard navigation and lacks semantics for screen readers.
**Action:** Always use semantic `<button>` tags with `aria-label` for interactive icons instead of `<div>` elements.
