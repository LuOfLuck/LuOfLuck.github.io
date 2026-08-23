
## 2026-08-23 - Adding accessibility labels and roles to interactive elements
**Learning:** Native `<button>` tags naturally provide keyboard interaction (focus and activation via Space/Enter keys) that `<div>` elements lack, but changing a `<div>` to a `<button>` may introduce default browser styling borders that need to be mitigated (e.g. using a utility class like `border-0`).
**Action:** Always prefer native semantic tags for interactive elements. When converting `<div>` to `<button>`, explicitly check for and remove default border/background styling to avoid visual regressions.
