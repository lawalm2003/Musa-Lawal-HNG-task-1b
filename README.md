# Profile Card – Stage 1B

A semantic, accessible, responsive profile card component built with vanilla HTML, CSS, and JavaScript. No frameworks, no build step — just one HTML file.

## Running locally

No build step required. Just open `index.html` in any browser:

```bash
# Option 1 — open directly
open index.html

# Option 2 — serve with any static server
npx serve .
# or
python3 -m http.server
```

---

## What's in the card

| Element                 | `data-testid`               |
| ----------------------- | --------------------------- |
| Card root               | `test-profile-card`         |
| Name                    | `test-user-name`            |
| Biography               | `test-user-bio`             |
| Current epoch time (ms) | `test-user-time`            |
| Avatar image            | `test-user-avatar`          |
| Social links container  | `test-user-social-links`    |
| Twitter link            | `test-user-social-twitter`  |
| GitHub link             | `test-user-social-github`   |
| LinkedIn link           | `test-user-social-linkedin` |
| Hobbies list            | `test-user-hobbies`         |
| Dislikes list           | `test-user-dislikes`        |

---

## Design decisions

- **IBM Plex Sans + IBM Plex Mono** — humanist sans for body, mono for labels and the epoch timestamp, giving the card a developer-profile feel.
- **Epoch time** updates every 1000ms via `setInterval`. `aria-live` is intentionally omitted on the time element — updating it every second with `polite` would cause screen readers to announce continuously, which is disruptive. The value is readable on demand by navigating to it.
- **Avatar** uses `https://i.pravatar.cc` — a reliable placeholder avatar service, replacing the dead `via.placeholder.com`.
- **Hobbies and Dislikes** rendered side by side in a two-column grid on tablet/desktop; stacks vertically on mobile.
- **Social links** open in a new tab with `rel="noopener noreferrer"` for security, and each has an `aria-label` noting "(opens in new tab)" for screen reader users.

---

## Accessibility notes

- Avatar has a descriptive `alt` attribute: _"Portrait of Lawal Musa, a frontend developer"_.
- Social `<nav>` has `aria-label="Social links"` for landmark identification.
- All link focus states use `outline: 2px solid #fff` (`:focus-visible` only) — visible and WCAG AA compliant.
- `<div role="separator" aria-hidden="true">` used for decorative dividers.
- Text contrast: main text (`#f1f0ed`) on card background (`#111827`) passes WCAG AA at all sizes. Muted text (`#b0b8c8`) on `#111827` passes AA for normal text (contrast ratio ~6.5:1).
- Keyboard flow: Tab moves through avatar section → bio → Twitter → GitHub → LinkedIn.

---

## Known limitations

- Social links point to homepage URLs (`twitter.com`, etc.) — replace with real profile URLs before submitting.
- Avatar is a placeholder image from pravatar.cc — replace `src` with a real photo URL if desired.
- No dark/light mode toggle; card is dark-only.
