# Mica Design System

Brand design system for [Mica](https://mica.rent) — fintech/proptech infrastructure for rental advisors in Mexico.

## What's included

| Path | Contents |
|---|---|
| `colors_and_type.css` | All CSS custom properties: colors, typography, spacing, radii, shadows, transitions |
| `fonts/` | Fraunces variable font + static weights (Normal, Soft, SuperSoft) |
| `assets/` | Mica wordmark (dark + white variants) |
| `preview/` | Live HTML specimens for every design token and component |
| `ui_kits/advisor-app/` | Interactive click-through prototype of the advisor dashboard |

## Quick start

### Via CDN (HTML projects)

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/stajulian5/mica-design-system@main/colors_and_type.css">
```

### Download

Clone or download this repo and copy `colors_and_type.css` + `fonts/` into your project.

---

## Design tokens

All tokens are CSS custom properties on `:root`.

### Colors

```css
/* Brand */
--green-primary:    #21a484;   /* Primary actions, success */
--green-accent:     #72dda3;   /* Hover states, accent */
--baby-blue:        #bbe3e3;   /* Info backgrounds */
--baby-pink:        #f9d3cd;   /* Warning-soft */
--orange-mica:      #f3ce98;   /* Warm accent */

/* Neutrals: --neutral-900 … --neutral-50 */

/* Semantic: --success / --warning / --error / --info */
```

### Typography

```css
--font-display:     'Fraunces', Georgia, serif;     /* Headers */
--font-body:        'Inter', system-ui, sans-serif; /* UI text */
--font-wordmark:    'Rubik', system-ui, sans-serif; /* Logo */
```

### Spacing

4px base unit: `--space-1` (4px) → `--space-24` (96px)

### Radius

`--radius-sm` (6px) · `--radius-md` (10px) · `--radius-lg` (16px) · `--radius-full` (9999px)

---

## Component previews

Open any file in `preview/` in a browser:

- `colors-primary.html` / `colors-neutrals.html` — color swatches
- `type-scale.html` — full typography specimen
- `btn-primary.html` / `btn-states.html` — buttons
- `form-inputs.html` — input fields
- `badges-chips.html` — status badges
- `cards.html` — card variants
- `radii-shadows.html` — elevation system

## Advisor app prototype

`ui_kits/advisor-app/index.html` — interactive mobile prototype (375px):
1. Dashboard — active tenants + tasks
2. KYC / tenant investigation wizard
3. Contract view
4. Tenant profile

---

## Brand guidelines (summary)

- **Language:** Spanish (Mexico), tú form
- **Voice:** Professional but approachable, direct and result-focused
- **Icons:** Lucide Icons (1.5px stroke, no fills)
- **No emoji in UI**
- **Animations:** 150–200ms ease-out, subtle fade/lift only

See `BRAND.md` for the full brand brief and design decisions.
