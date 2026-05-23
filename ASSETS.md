# Asset Map — Casa Brunelli Case Study

This file maps each `assets/` slot referenced in the README to its source file.
Run the copy commands below to populate the `assets/` directory before pushing to GitHub.

The source directory is:
```
/Users/hamiltonposada/Developments/hamiltonGithugProjects/casa-brunelli/casa-brunelli/
```

---

## Villa photos (owner-supplied, © Erik van der Elst)

| Asset slot | Source filename | What it shows |
|------------|----------------|---------------|
| `assets/hero-pool-villa.jpg` | `WhatsApp Image 2025-09-06 at 21.14.28 (1).jpeg` | Pool in foreground, full villa building behind, cypress trees and blue sky. Strong hero image. |
| `assets/terrace-hills-view.jpg` | `WhatsApp Image 2025-09-06 at 21.14.28.jpeg` | Covered terrace, stone table, looking out over the Cecina valley. Communicates the view guests are paying for. |
| `assets/terrace-evening.jpg` | `WhatsApp Image 2025-09-06 at 21.14.27 (10).jpeg` | Al fresco dining table laid for a meal, golden-hour light on the stone facade. Warm and inviting. |
| `assets/pool-edge-cocktails.jpg` | `WhatsApp Image 2025-09-06 at 21.13.01.jpeg` | Two cocktail glasses on the pool edge, Tuscan hills behind. Lifestyle shot — September light. |

Optional — use if you want a fifth villa photo:

| Asset slot | Source filename | What it shows |
|------------|----------------|---------------|
| `assets/exterior-facade.jpg` | `WhatsApp Image 2025-09-06 at 21.14.25 (9).jpeg` | Full exterior of the building — stone base, terracotta brick upper floor, green shutters, garden in front. |

---

## App screenshots

<!-- TODO: These do NOT exist yet. The PNG files dated Oct 11 2025 in the source directory are
design mood-board references (competitor/inspiration sites), not actual Casa Brunelli app screens.
Capture the following from https://casa-brunelli.vercel.app and the admin panel: -->

| Asset slot | What to capture |
|------------|----------------|
| `assets/screen-enquiry.png` | Guest-facing enquiry / booking request form |
| `assets/screen-admin.png` | Admin dashboard — list of pending enquiries and bookings |
| `assets/screen-booking-detail.png` | Single booking detail view (admin) — enquiry promotion + payment link section |
| `assets/screen-pricing.png` | Seasonal pricing configuration panel |

Recommended: capture at 1280×800 or 1440×900, light mode, with realistic test data visible.

---

## One-liner copy command (villa photos)

```bash
SRC="/Users/hamiltonposada/Developments/hamiltonGithugProjects/casa-brunelli/casa-brunelli"
DEST="./assets"
mkdir -p "$DEST"
cp "$SRC/WhatsApp Image 2025-09-06 at 21.14.28 (1).jpeg" "$DEST/hero-pool-villa.jpg"
cp "$SRC/WhatsApp Image 2025-09-06 at 21.14.28.jpeg"     "$DEST/terrace-hills-view.jpg"
cp "$SRC/WhatsApp Image 2025-09-06 at 21.14.27 (10).jpeg" "$DEST/terrace-evening.jpg"
cp "$SRC/WhatsApp Image 2025-09-06 at 21.13.01.jpeg"     "$DEST/pool-edge-cocktails.jpg"
```

Run this from the `foundation/casa-brunelli-case-study/` directory.
