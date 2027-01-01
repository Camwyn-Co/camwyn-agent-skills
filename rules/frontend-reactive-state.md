# Frontend Reactive State & Modern CSS Protocol

## Purpose
Enforces a strict **Native CSS First** methodology paired with **`prop-for-that`** for runtime browser state. Prevents JavaScript event listener bloat, inline style thrashing, and unnecessary framework reactivity across all frontend and web applications.

---

## Step 1: Check Native CSS First (The Absolute Rule)

Before writing any JavaScript or adding library dependencies, determine if modern CSS can already handle the state natively. **Never write JavaScript or import libraries for the following:**

| Desired Behavior | Native Platform Solution (Required) | JavaScript / Libraries |
|---|---|---|
| **Scroll position & progress** | `animation-timeline: scroll()` / `view()` | ❌ Forbidden |
| **Element size → Layout** | Container queries (`@container`) + `cqw/cqh` | ❌ Forbidden |
| **Viewport size → Layout** | Media queries + `dvh/svh/lvh` units | ❌ Forbidden |
| **Dark / Light themes** | `prefers-color-scheme`, `light-dark()` | ❌ Forbidden |
| **Hover & pointer precision** | `@media (hover: hover)`, `@media (pointer: fine)` | ❌ Forbidden |
| **Form validity states** | `:user-valid`, `:user-invalid`, `:required` | ❌ Forbidden |
| **Container has invalid inputs** | `form:has(:invalid)` | ❌ Forbidden |
| **Reduced motion preferences** | `@media (prefers-reduced-motion: reduce)` | ❌ Forbidden |

---

## Step 2: Runtime State Bridge (`prop-for-that`)

When a UI element must react to browser runtime state that the CSS platform **genuinely cannot read**, use `prop-for-that` to bridge that state into CSS custom properties (`--live-*` and `--const-*`):

### Permitted Runtime State Scenarios
1. **Pointer Coordinates:** Cursor x/y, local element offset, tilt ratios (`pointer`, `pointer-local`).
2. **Connectivity:** Device online/offline state, save-data mode, effective connection type (`online`, `network`).
3. **Form & Textarea Metrics:** Numeric char counts, fill percentages, valid/invalid counts (`field`, `form-state`).
4. **Visual Viewport:** Pinch-zoom scale and offset (`visual-viewport`).
5. **Element Size as a Continuous Variable:** Exact measured pixel width/height in a custom property (`size`).

### Implementation Rules
* **No Ad-Hoc Listeners:** Do not attach custom `mousemove`, `resize`, `online`, or `input` listeners just to toggle CSS classes or inline style strings (e.g. avoiding Alpine `:style="... ? 'border: ...' : ''"`).
* **Declarative HTML First:** Apply `data-props-for="<source>"` to the element or common ancestor (globals like `online` go on `<html>`).
* **Unitless Math:** Values are unitless numbers. Multiply by units in CSS:
  ```css
  /* Example: pointer tilt */
  transform: rotateY(calc((var(--live-pointer-x-ratio) - 0.5) * 8deg));
  
  /* Example: field fill hairline */
  width: calc(var(--live-fill-pct) * 100%);
  ```
* **Discrete States:** Use container style queries for booleans and equality:
  ```css
  @container style(--live-online: 0) {
    .c-offline-badge { display: flex; }
    .c-submit-btn { opacity: 0.6; pointer-events: none; }
  }
  ```
* **Motion Safety:** All transforms driven by continuous pointer or scroll variables must be disabled under `@media (prefers-reduced-motion: reduce)`.
