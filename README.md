# CCSD Application Style Guide

A single-file HTML/CSS reference guide documenting the visual design system used across Clark County School District (CCSD) web applications. All colors, typography, button styles, card layouts, and component patterns are sourced directly from the live [ccsd.net](https://www.ccsd.net) website.

---

## Purpose

This style guide exists so CCSD development teams have a single reference point when building custom applications. Instead of inspecting the live site or guessing at values, developers can open `apps.html` and copy exact class names, hex colors, CSS variables, and HTML patterns that are already in use on ccsd.net.

---

## Project Structure

```
appStyleGuide/
├── apps.html               # The style guide (single self-contained file)
├── img/
│   └── ccsd-main-logo-white.svg   # Official CCSD logo (white version)
├── .gitignore
└── README.md
```

---

## Usage

Open `apps.html` directly in any modern browser — no build step, no server, no dependencies required. All external assets (Google Fonts, Font Awesome) are loaded from CDN.

```bash
# Serve locally with any static server, e.g.:
npx serve .
# or
python3 -m http.server 8080
```

Then visit `http://localhost:8080/apps.html`.

---

## Navigation

The style guide mirrors the exact navigation structure of [ccsd.net/about](https://www.ccsd.net/about):

- **Top header bar** — primary blue (`#2D5B96`) background with the official CCSD white logo and utility links (Enroll, Parents, Students)
- **Main nav bar** — white background with all top-level nav items matching the live site: About, Calendars, Directory, Departments, Employees, Get Involved, Infinite Campus, Schools, Transportation, Zoning
- **Dropdown submenus** — hover-activated, dark navy (`#002B49`) background with gold (`#F1AF1C`) top border

A sticky style guide table of contents bar sits below the nav for quick in-page jumping between component sections.

---

## Components Documented

### Colors
All CSS variables are set via `:root` on every ccsd.net page through the Finalsite HSL color system.

| Token | Hex | Usage |
|---|---|---|
| `--primary-color` | `#2D5B96` | Header bg, buttons, links |
| `--secondary-color` | `#002B49` | Dark header, footer bg, nav dropdowns |
| `--tertiary-color` | `#F1AF1C` | Gold accents, `button-7`, nav hover border |
| `--blue-accent` | `#004E92` | Timeline, accordion headings |
| `--blue-light` | `#f0f5f9` | Card backgrounds, section shading |
| `--cream` | `#fdfbd5` | Highlight / callout boxes |
| `--badge-red` | `#ca0d1d` | Numbered badge step 1 |
| `--badge-orange` | `#ff944f` | Numbered badge step 2 |
| `--badge-blue` | `#0471bf` | Numbered badge step 3 |
| `--badge-green` | `#449a73` | Numbered badge step 4 |
| Mission box bg | `#0d3a5d` | Dark blue box (Our Mission) |

---

### Typography

| Element | Font | Size | Weight | Color |
|---|---|---|---|---|
| `h1` | Roboto | 2.75rem | 700 | `--secondary-color` |
| `h2` | Roboto | 2rem | 700 | `--secondary-color` |
| `h3` | Montserrat | 1.5rem | 700 | `#004E92` |
| `h4` (card title) | Roboto | 20px | 700 | `--secondary-color` |
| Body | Roboto | 0.95em / 16px | 400 | `#333` |
| Footer links | Roboto | 14px | 400 | `#cecece` |

- **Body font:** `Roboto` via Google Fonts (`var(--main-font)`)
- **Accent/heading font:** `Montserrat` via Google Fonts (`var(--accent-font)`)
- **Icons:** Font Awesome 6.5.0 via cdnjs — same CDN URL used by ccsd.net

---

### Buttons

All buttons share: `border-radius: 60px`, `font-size: 12px`, `font-weight: 700`, `text-transform: uppercase`, `letter-spacing: 2px`, `transition: .3s all`.

| Class | Background | Text | Border | Hover |
|---|---|---|---|---|
| `.button-0` | `#f0f5f9` | `#262626` | `#f0f5f9` | Slightly darker bg |
| `.button-1` | `--primary-color` | `#fff` | `--primary-color` | White bg, blue text |
| `.button-2` | Transparent | `--primary-color` | `--primary-color` | Solid blue bg, white text |
| `.button-3` | `#171717` | `#fff` | `#171717` | White bg, black text |
| `.button-4` | Transparent | `#171717` | `#171717` | Solid black bg, white text |
| `.button-5` | `--secondary-color` | `#fff` | `--secondary-color` | White bg, dark text |
| `.button-6` | Transparent | `#262626` | `--secondary-color` | Solid navy bg, white text |
| `.button-7` | `#f1af1c` (gold) | `--secondary-color` | `#f1af1c` | White bg, navy text |
| `.fsStyleDefaultButton` | `#2d5b96` | `#fff` | — | Darker blue |

> `button-7` is used for the "Ask CCSD" CTA throughout ccsd.net.  
> `button-1` is the standard "View" / "Learn More" action button on content cards.

---

### Cards

#### `.job-card`
Used on the Parents, Students, and Employees pages for tool/resource listings.

```css
.job-card {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  background-color: #f0f5f9;
  border: 1px solid #ddd;
  border-radius: 5px;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
  margin: 10px;
  padding: 20px;
}
```

Height modifier classes:

| Class | Min-height |
|---|---|
| `.sm-card` | 250px |
| `.lg-card` | 315px |
| `.lger-card` | 350px |
| `.lg-4-card` | 400px |

#### `.light-blue-card`
Used for centered icon-and-title cards in section grids.

```css
.light-blue-card {
  text-align: center;
  font-weight: bold;
  background-color: #f0f5f9;
  border-radius: 5px;
  padding: 30px 10px;
  box-shadow: 0 2px 2px rgba(211, 211, 211, 0.5);
  min-height: 500px;
}
.light-blue-card h4 {
  font-size: 20px;
  padding-top: 30px;
  border-bottom: 1px dotted lightgrey;
  color: #012c4b;
}
```

#### Mission Box
Dark blue centered callout block from the About page.

```html
<div style="background-color: #0d3a5d; color: white; padding: 20px; text-align:center; border-radius: 5px; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
  <h2 style="color:white;">Our Mission</h2>
  <p>All students progress in school...</p>
</div>
```

#### Cream Box
Highlight / announcement callout.

```html
<div style="background:#fdfbd5; border-radius:5px; padding:20px;">
  ...
</div>
```

#### Left Yellow Accent Line
```css
.left-yellow {
  border-left: 4px solid #f1af1c;
  padding-right: 15px;
}
```

---

### Number Badges

36px circles with white text used to label numbered steps or categories.

```html
<div class="number-title">
  <div class="badge-circle badge-red">1</div>
  <span>Step label here</span>
</div>
```

| Class | Color |
|---|---|
| `.badge-red` | `#ca0d1d` |
| `.badge-orange` | `#ff944f` |
| `.badge-blue` | `#0471bf` |
| `.badge-green` | `#449a73` |

---

### Social Media Icons

Exact CSS from ccsd.net — 40×40px dark navy circles that link to CCSD's official accounts.

```css
.facebook-icon, .instagram-icon, .x-icon, .linkedin-icon, .youtube-icon {
  width: 40px;
  height: 40px;
  background-color: #002b49;
  color: #ffffff;
  font-size: 16px;
  border-radius: 50%;
}
```

Real CCSD social links used in the footer:

| Platform | URL |
|---|---|
| Facebook | https://www.facebook.com/ClarkCountySchoolDistrict/ |
| Twitter / X | https://x.com/ClarkCountySch |
| Instagram | https://www.instagram.com/clarkcountysch/ |
| LinkedIn | https://www.linkedin.com/company/clark-county-school-district |
| YouTube | https://www.youtube.com/channel/UCb8dUIsat7U7lTjXYPFs_Ww |

---

### Timeline

Vertical two-column timeline taken from the Cybersecurity section on ccsd.net.

```css
.timeline::after {
  width: 6px;
  background-color: #004E92;
  left: 50%;
}
.timeline-item::after {
  width: 20px;
  height: 20px;
  background-color: #004E92;
  border: 4px solid #fff;
  border-radius: 50%;
}
```

Items alternate `.left` (5% from left) and `.right` (50% from left).

---

### Accordion

Expandable panels used on the About page for Diverse Community, Academic Excellence, and Community Services. Toggle with `onclick` on the trigger button.

---

### Navigation Patterns

- **Section tab nav** — used on the Parents page for Tools / Support / Programs / Resources anchors. Active tab highlighted with `border-bottom: 2px solid var(--tertiary-color)`.
- **Utility nav links** — uppercase pill-shaped links in the header.
- **Livestream / announcement box** — `background: #F5FBFF; color: #1771b7; border: 1px solid #ddd`.

---

### Forms

Standard HTML controls with:
- `border: 1px solid #ddd; border-radius: 4px`
- Focus ring: `border-color: var(--primary-color); box-shadow: 0 0 0 3px rgba(45,91,150,.12)`
- Search input uses `border-radius: 60px` to match the pill button style

---

### Footer

Mirrors the ccsd.net footer exactly:

- Background: `var(--secondary-color)` = `#002B49`
- Radial gradient blur overlay: `radial-gradient(50% 50% at 50% 50%, #2d5b96 0%, #4a709f 100%)` with `filter: blur(250px)`
- Footer link color: `#cecece`, `font-size: 14px`
- Sections: Logo, address (5100 W Sahara Ave., Las Vegas NV 89146, 702-799-CCSD), Useful Links nav, Connect & Share social icons, footer utility nav (Privacy Policy, Accessibility, Legal, Report a Website Issue)

---

## External Dependencies

| Dependency | Version | CDN | Notes |
|---|---|---|---|
| Google Fonts — Roboto | — | fonts.googleapis.com | Body font (`--main-font`) |
| Google Fonts — Montserrat | — | fonts.googleapis.com | Accent/heading font (`--accent-font`) |
| Font Awesome | 6.5.0 | cdnjs.cloudflare.com | Icons — same CDN as ccsd.net |

No JavaScript frameworks. No build tools. No package manager.

---

## Logo

The official CCSD white logo is stored locally at `img/ccsd-main-logo-white.svg`. It is used in both the header (220×90px) and the footer (180px wide).

Do not replace this file with a rasterized version — SVG scales cleanly at all resolutions including high-DPI displays.

---

## Browser Support

Targets all modern browsers (Chrome, Firefox, Edge, Safari). No IE support required. Uses CSS custom properties, flexbox, and `scroll-behavior: smooth`.
