## 2026-08-29 - Adding Accessible Interactions to Custom Elements
**Learning:** When adding `role="button"` and `tabindex="0"` to non-button elements (like `div` or `span`) to make them accessible, it is critical to also bind keyboard event listeners (Enter and Space keys) in JavaScript. Screen readers expect these keys to activate elements with `role="button"`.
**Action:** Always verify and implement keyboard event listeners (`keypress` or `keydown`) when transforming a non-interactive HTML element into a custom button, in addition to providing an `aria-label`.
