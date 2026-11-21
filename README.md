# WaterFalls Event Center & Kitchen — Project README

A luxury, mobile-first, single-page marketing website for **WaterFalls Event Center & Kitchen** — a premier indoor & outdoor event venue and culinary kitchen in Ikeja, Lagos, Nigeria.

---

## 📋 Table of Contents

1. [Project Overview](#-project-overview)
2. [Business Context](#-business-context)
3. [Tech Stack](#-tech-stack)
4. [Project Structure](#-project-structure)
5. [Section-by-Section Breakdown](#-section-by-section-breakdown)
6. [Design System](#-design-system)
7. [JavaScript Architecture](#-javascript-architecture)
8. [Interactive Features](#-interactive-features)
9. [Form & WhatsApp Integration](#-form--whatsapp-integration)
10. [Setup & Installation](#-setup--installation)
11. [Customization Guide](#-customization-guide)
12. [Testing Checklist](#-testing-checklist)
13. [Browser Support](#-browser-support)
14. [Performance Notes](#-performance-notes)
15. [Accessibility](#-accessibility)
16. [Known Limitations & Future Improvements](#-known-limitations--future-improvements)
17. [License](#-license)

---

## 🎯 Project Overview

**WaterFalls Event Center & Kitchen** is a luxury hospitality brand positioned in the heart of Ikeja, Lagos. This website was designed and built with three core goals:

1. **Convert visitors into WhatsApp enquiries** — every CTA funnels toward a pre-filled WhatsApp message or the smart quote form.
2. **Showcase the dual advantage** — a premium event venue **plus** an on-site kitchen and outdoor grill, which is a rare combination in the Lagos events market.
3. **Deliver a mobile-first luxury experience** — generous whitespace, champagne-gold accents, Playfair Display serif headings, and glassmorphism details that feel premium on any device.

The site is a **true single-page application** (`index.html`) with anchor-based navigation, sticky glassmorphism navbar, and smooth scrolling — no page reloads, no frameworks, no build complexity.

---

## 🏢 Business Context

All content, contact details, and copy are grounded in real business data:

| Field | Value |
|---|---|
| **Business Name** | WaterFalls Event Center & Kitchen |
| **Positioning** | Premier Indoor & Outdoor Event Venue and Culinary Kitchen in Ikeja, Lagos |
| **Address** | 33 Billings Way, Oregun, Ikeja 101233, Lagos |
| **Primary Phone / WhatsApp** | +234 812 169 7167 |
| **Secondary Lines** | 0706 862 4629 · 0704 868 3853 |
| **Email** | waterfallsevent@gmail.com |
| **Instagram** | [@waterfallseventcenter](https://instagram.com/waterfallseventcenter) |
| **Google Rating** | 4.5 ★ (188+ verified reviews) |

### Venue Spaces & Capacities

| Space | Capacity | Best For |
|---|---|---|
| **Main Hall + VIP Gallery** | 500 banquet / 1,000 conference | Weddings, galas, large conferences |
| **Outdoor Space** | 400–450 | Cocktail receptions, evening parties |
| **Conference Room** | 30–40 | Trainings, seminars, workshops |
| **Executive Meeting Room** | 6–8 | Board meetings, VIP briefings |

### Key Amenities

- On-site kitchen & outdoor grills (full catering)
- ~100-car secure parking
- Full air conditioning throughout
- Backup power (uninterrupted events)
- Stage lighting & professional sound system
- Wheelchair accessibility
- Clean restrooms

---

## 🛠 Tech Stack

| Layer | Technology | Version / Notes |
|---|---|---|
| **Markup** | HTML5 (semantic) | Single file: `index.html` |
| **Styling** | Tailwind CSS v4 | **Locally compiled** → `./dist/output.css` (no CDN) |
| **Fonts** | Google Fonts | Playfair Display (serif) · Plus Jakarta Sans (sans) |
| **Icons** | Lucide Icons | CDN: `https://unpkg.com/lucide@latest` |
| **Interactivity** | Vanilla JavaScript (ES6) | Single IIFE, no dependencies |
| **Map** | Google Maps Embed | `output=embed` iframe (no API key required) |

### 🚫 Deliberately Excluded

- ❌ No Tailwind CDN script (production uses locally compiled CSS)
- ❌ No React/Vue/Svelte/Alpine
- ❌ No jQuery
- ❌ No build tools (Webpack/Vite/Parcel) — the HTML is deployable as-is
- ❌ No backend — form submits to WhatsApp via `wa.me`

---

## 📁 Project Structure
waterfalls-event-center/
├── index.html # Complete single-page website (all 7 sections)
├── README.md # This file
└── dist/
└── output.css # Locally compiled Tailwind CSS v4 (you provide this)

text

### What's in `index.html`

The file is organized top-to-bottom in the exact order sections appear on the page:
index.html
├── <head>
│ ├── Meta tags (SEO, viewport, description)
│ ├── Google Fonts preconnect + stylesheet
│ ├── Local Tailwind CSS link → ./dist/output.css
│ ├── Lucide Icons CDN script
│ └── <style> block (glassmorphism, nav-link underline, shimmer, keyframes)
│
├── <header> → SECTION 1: Sticky glassmorphism navbar
│ ├── Desktop nav links
│ ├── "Check Availability" gold CTA
│ ├── Mobile hamburger button
│ └── Slide-out mobile menu
│
├── <section> Hero → SECTION 1: Full-screen hero
│ ├── Background image + gradient overlay
│ ├── Eyebrow tag ("Ikeja, Lagos · Est. 2018")
│ ├── H1 headline (serif, gold italic accent)
│ ├── Subheadline
│ ├── Dual CTAs (gold pill + outline pill)
│ └── Trust badge (4.5★ + 1,000 capacity)
│
├── <section #highlights> → SECTION 2: Amenities strip (6 cards)
│
├── <section #about> → SECTION 2: About Us split layout
│ ├── Image cluster (large + floating small + floating rating badge)
│ └── Copy + 2 advantage cards + dual CTAs
│
├── <section #venues> → SECTION 3: Venue explorer
│ ├── 4 filter tabs
│ ├── 4 venue cards (with capacity badges + amenities + inquire buttons)
│ └── Empty state fallback
│
├── <section #catering> → SECTION 4: Kitchen & catering
│ ├── 2 feature cards (Indoor Kitchen + Outdoor Grills)
│ ├── 3 menu columns (Nigerian / Continental / Live Stations)
│ ├── 3 sample packages (Classic / Signature ⭐ featured / Grand Gala)
│ └── Bottom custom-menu CTA
│
├── <section #gallery> → SECTION 5: Gallery + testimonials
│ ├── 9-image masonry grid (CSS columns)
│ ├── 6 testimonial cards
│ └── Google rating summary pill
│
├── <div #lightbox> → Modal for gallery image zoom
│
├── <section #booking> → SECTION 6: Quote form + map
│ ├── 7-field form (3/5 grid)
│ └── Contact cards + Google Map iframe (2/5 grid)
│
├── <footer> → SECTION 7: Luxury footer
│ ├── 4 columns (Brand / Explore / Contact / Connect)
│ └── Bottom bar (auto-year copyright)
│
├── <a #whatsappFloat> → SECTION 7: Floating WhatsApp button
│
└── <script> × 3 → Vanilla JS (see JS Architecture below)

text

---

## 🧩 Section-by-Section Breakdown

### Section 1 — Boilerplate + Navbar + Hero

**Boilerplate:**
- Full HTML5 doctype, `lang="en"`, SEO meta tags
- Google Fonts (Playfair Display + Plus Jakarta Sans)
- Local Tailwind CSS link
- Lucide Icons CDN
- Inline `<style>` for custom animations (glassmorphism, nav underline, shimmer, trust-badge pulse)

**Navbar (sticky, glassmorphism):**
- `position: fixed`, `backdrop-filter: blur(16px)`, semi-transparent navy background
- Gold hairline bottom border
- Logo (serif "WaterFalls." with gold period)
- Desktop nav: Venues · Catering · Gallery · Contact (with animated gold underline on hover)
- "Check Availability" gold pill CTA (desktop ≥ `sm`)
- Mobile hamburger (visible < `lg`) → opens slide-out menu from right

**Mobile Menu:**
- 288px-wide panel sliding from right (`translateX(100%)` → `translateX(0)`)
- Close button + backdrop overlay
- Full-width gold CTA
- Body scroll locked while open
- Closes on: link click, overlay click, X button, Escape key

**Hero:**
- `min-h-screen` with full-bleed Unsplash background (elegant banquet hall)
- Layered gradient overlay (`from-navy/80 via-navy/50 to-navy/90`) + radial gold glow
- Eyebrow badge: "Ikeja, Lagos · Est. 2018"
- H1: "Where Elegance **Meets Celebration**" (serif, gold italic accent)
- Subheadline about the venue + kitchen
- Dual CTAs: gold "Book Your Event" + outline "Explore Venues"
- Trust badge: 4.5★ (188+ reviews) + "Up to 1,000 Conference Capacity"
- Desktop scroll hint (bouncing chevron)

---

### Section 2 — Highlights Strip + About Us

**Highlights Strip (navy band):**
- 6 amenity cards in a responsive 2 → 3 → 6 column grid
- Icons: chef-hat, car, snowflake, zap, music, accessibility
- Hover: gold circle fills, icon inverts to navy

**About Us (cream band):**
- Split layout: image cluster left, copy right (stacks on mobile)
- **Image cluster:**
  - Large main image (banquet setup) with gold corner accent
  - Floating small image (kitchen/grill) overlapping bottom-left
  - Floating 4.5★ rating badge top-right
- **Copy:** Focuses on the "dual Venue + Kitchen advantage" in Oregun, Ikeja
- **Two advantage cards:**
  - Venue Spaces (navy icon) — indoor halls, VIP gallery, outdoor garden, boardrooms
  - On-Site Kitchen (gold icon) — Nigerian & continental menus, fresh grills
- Dual CTAs: navy "View Our Venues" + gold-underline "Plan Your Visit"

---

### Section 3 — Interactive Venue Spaces & Capacity Explorer

**Filter Tabs (4):**

| Filter | Data attribute | Cards shown |
|---|---|---|
| All Spaces | `all` | All 4 |
| Weddings & Parties | `social` | Main Hall, Outdoor Space |
| Corporate & Conferences | `corporate` | Main Hall, Conference Room, Executive Room |
| Executive Meetings | `executive` | Executive Room, Conference Room |

Active tab styling: navy fill + cream text. Inactive: white + navy + gold hover.

**4 Venue Cards:**

| Card | Capacity Badge | Category Tag | Categories |
|---|---|---|---|
| **Main Hall + VIP Gallery** | 500 banquet / 1,000 conference | Signature (gold) | `social corporate` |
| **Outdoor Space** | 400–450 | Outdoor | `social` |
| **Conference Room** | 30–40 | Corporate | `corporate` |
| **Executive Meeting Room** | 6–8 | Private | `executive corporate` |

Each card has:
- Image (Unsplash placeholder, hover zoom)
- Capacity badge (top-left, gold icon)
- Category tag (top-right)
- 4-item amenity list with gold icons
- "Inquire About This Space" button → pre-selects space in the Section 6 form + scrolls to it

**Empty state:** Hidden `search-x` message appears if no cards match (defensive edge case).

---

### Section 4 — On-Site Kitchen & Catering Showcase

**Navy band** — deliberately flips the visual rhythm from the cream sections above/below, making the culinary content feel like a premium "menu card" moment.

**Top Feature Row (2 large cards):**
- **Indoor Kitchen** — "Professional Culinary Suite" (chef-hat icon)
- **Outdoor Grills** — "Live Grill Stations" (flame icon)
- Both have bottom gradient overlay + image hover zoom

**Menu Highlights (3 columns):**
- **Nigerian Classics** — Jollof, egusi, efo riro, small chops, puff-puff
- **Continental Favourites** — grilled chicken, seafood pasta, canapés
- **Live Stations** — suya & asun grill, pasta bar, cocktail bar

**Sample Catering Packages (3 cards):**

| Package | Guests | CTA Style | Highlight |
|---|---|---|---|
| **Classic Celebration** | 100–250 | Outline gold | — |
| **Signature Affair** ⭐ | 250–500 | Filled gold | "Most Popular" ribbon, gold border, gradient fill |
| **Grand Gala** | 500+ | Outline gold | — |

The middle card is intentionally styled as the **conversion anchor** — filled gold CTA, thick gold border, subtle gold gradient, and a centered "Most Popular" ribbon.

**Bottom CTA:** "Want a fully custom menu?" + "Plan Your Menu" gold pill → `#booking`.

---

### Section 5 — Visual Gallery & Client Testimonials

**Gallery (CSS columns masonry):**
- 9 images across `columns-1 / sm:columns-2 / lg:columns-3`
- `break-inside-avoid` + `[column-fill:_balance]` for even column heights
- Each image: hover gradient overlay with contextual caption (Wedding Banquet, Conference Setup, Live Grill, Plated Dishes, etc.)
- Click any image → **full-screen lightbox modal**

**Lightbox:**
- `bg-navy/95 backdrop-blur-md` and `z-[100]` (above sticky navbar)
- `max-h-[85vh]` so images never overflow on mobile
- Closes via X button, backdrop click, or Escape key
- Body scroll locked while open
- Lucide icons re-init on open (for the X close icon)

**Testimonials (6 reviews):**

| # | Reviewer | Highlights |
|---|---|---|
| 1 | Adaeze O. | AC, parking, cleanliness |
| 2 | Tunde A. | Sound/lighting, backup power, on-site kitchen |
| 3 | Chiamaka N. | Outdoor space, live suya grill, clean restrooms |
| 4 | Ifeoma E. | Executive room, professional team, premium feel |
| 5 | Bola K. | Spaciousness, VIP gallery, elder-friendly |
| 6 | Funmi D. | Conference room, AC, catering freshness, value |

Mix of 5-star and 4.5-star ratings to mirror the real 4.5 Google rating.

**Google rating summary pill:** 4.5 / 5 · 188+ verified reviews.

---

### Section 6 — Smart Availability & Quote Request Form + Map

**Navy band** — high-contrast, form-focused.

**Left (3/5 of grid) — Quote Form:**

| Field | Type | Required | Validation |
|---|---|---|---|
| Full Name | text | ✅ | ≥ 2 chars |
| Phone / WhatsApp | tel | ✅ | ≥ 10 digits (flexible format) |
| Event Date | date | ✅ | Must be today or later |
| Event Type | select | ✅ | 8 options (Wedding, Birthday, Conference, etc.) |
| Estimated Guests | number | ✅ | 1–1000 |
| Preferred Space | select | ✅ | 5 options incl. "Combined / Custom" |
| Catering Needs | textarea | ❌ | Optional free text |

Every field has a leading Lucide icon, custom-styled inputs (dark theme with gold focus ring), and inline error messages.

**Validation behavior:**
- On submit: all fields checked
- Invalid fields get red border + red ring + inline error text
- First invalid field is auto-focused
- Errors clear on user input
- No WhatsApp opens if validation fails

**Right (2/5 of grid) — Contact & Map:**
- **Contact cards:** all 3 phone numbers as `tel:` links (primary marked "WhatsApp"), email, Instagram, address
- **Embedded Google Map:**
  - `output=embed` iframe (no API key)
  - Grayscale/contrast filter to blend with navy theme
  - "Directions" external link opens native Google Maps
  - `loading="lazy"` so it never blocks the hero

---

### Section 7 — Luxury Footer + Floating WhatsApp

**Footer (navy with gold hairline top accent):**

**4 columns:**
1. **Brand** — logo, tagline, 4.5★ mini badge
2. **Explore** — quick links to About, Venues, Catering, Gallery, Booking (with gold chevrons)
3. **Contact** — address, 3 phone numbers (tel: links), email
4. **Connect** — Instagram, WhatsApp, "Book Your Event" CTA

**Bottom bar:**
- Auto-updating copyright year (JS-driven `#currentYear`)
- "Proudly serving Ikeja & Greater Lagos" location tagline

**Floating WhatsApp Button:**
- Fixed bottom-right, `z-40`
- **Official WhatsApp SVG mark** (not Lucide — much more recognizable)
- Brand-green `#25D366` with hover scale + darker green
- Desktop: full "Chat on WhatsApp" pill
- Mobile: compact circular button with **pulsing red notification dot**
- Pre-filled message: *"Hello WaterFalls, I'd like to enquire about booking your venue."*

---

## 🎨 Design System

### Color Tokens (configured in `tailwind.config` / CSS theme)

| Token | Hex | Usage |
|---|---|---|
| `navy` | `#0F172A` | Primary dark background, body text |
| `gold` | `#D4AF37` | Primary accent, CTAs, icons, highlights |
| `cream` | `#FAF9F6` | Light section background, light text on navy |

### Typography

| Role | Font | Weights Used |
|---|---|---|
| **Headings (serif)** | Playfair Display | 400–900 (mostly 700–900) |
| **Body (sans)** | Plus Jakarta Sans | 300–800 (mostly 300–600) |

Heading style rule: **serif bold + gold italic accent** for emphasis words ("*Meets Celebration*", "*Kitchen Built In*", "*Fire & Finesse*", "*Every Occasion*", "*Your Day*", "*Hundreds*", "*Unforgettable Event*").

### Spacing Rhythm

Sections use a consistent vertical rhythm:
- Section padding: `py-20 md:py-28` (mobile → desktop)
- Header margin-bottom: `mb-12 md:mb-16`
- Grid gaps: `gap-4` to `gap-8` depending on density

### Custom Animations (inline `<style>`)

- `.glass-nav` — glassmorphism (backdrop blur + saturate)
- `.nav-link::after` — animated gold underline on hover
- `.mobile-menu` — slide-in transform
- `.btn-shimmer` — gold CTA shimmer sweep on hover + lift
- `.trust-badge` — subtle pulse (opacity 1 → 0.85 → 1)
- `@keyframes fadeInUp` — injected by JS for filter card transitions

### Visual Motifs

- **Gold hairlines** — top/bottom borders on premium sections
- **Blurred gold blobs** — decorative radial gradients behind sections
- **Floating badges** — rating badge, capacity badge, "Most Popular" ribbon
- **Image hover zoom** — `scale-105` on `group-hover` for all cards
- **Gold corner accents** — top-left corner border on the About main image

---

## ⚙️ JavaScript Architecture

All JS is written in **vanilla ES6** and wrapped in **IIFEs** (Immediately Invoked Function Expressions) to avoid polluting global scope.

### Script Blocks (4 total in `index.html`)

| Script | Location | Purpose |
|---|---|---|
| **Script 1** | After Section 1 | Initial Lucide init + mobile menu (early for above-the-fold responsiveness) |
| **Script 2** | After Section 3 | Adds venue filter + inquire handlers + keyframe injection |
| **Script 3** | After Section 6 | Adds lightbox, form validation + WhatsApp submission, session restore |
| **Script 4** | End of body | Final Lucide init + auto-year for footer |

> **Note:** Because sections were built incrementally, the final `index.html` contains four script blocks. A future refactor could consolidate them into one — but functionally they're all self-contained and non-conflicting.

### JS Modules (logical grouping)
┌─ Mobile Menu ─────────────────────────────────
│ • openMenu() / closeMenu()
│ • Listeners: hamburger, X, overlay, links, CTA, Escape
│ • Locks/unlocks body scroll
│
├─ Venue Filter ─────────────────────────────────
│ • applyFilter(filter)
│ • Reads card[data-category], splits by space
│ • Toggles .hidden class
│ • Updates tab aria-selected + active styling
│ • Re-triggers fadeInUp animation
│ • Empty state fallback
│
├─ Inquire Pre-Select ───────────────────────────
│ • Click .inquire-btn → reads data-space
│ • Saves to sessionStorage('waterfalls_selected_space')
│ • Sets #preferredSpace value + gold ring flash
│ • Scrolls to #booking
│ • Dispatches 'spaceSelected' CustomEvent
│
├─ Session Restore ──────────────────────────────
│ • On page load, reads sessionStorage
│ • Validates against actual <option> values
│ • Pre-fills #preferredSpace with gold ring flash
│
├─ Gallery Lightbox ─────────────────────────────
│ • openLightbox(src, caption) / closeLightbox()
│ • Body scroll lock
│ • Listeners: image click, X button, backdrop click, Escape
│ • Re-inits Lucide icons on open (for X icon)
│
├─ Quote Form ───────────────────────────────────
│ • setFieldError(field, hasError) — toggles red styling + error text
│ • Sets min date = today
│ • Clear-on-input handler
│ • Submit handler:
│ ├─ Validates all 7 fields
│ ├─ Builds WhatsApp-friendly message (bold labels)
│ ├─ Formats date → "Fri, 14 Mar 2025"
│ ├─ Opens https://wa.me/2348121697167?text=...
│ ├─ Disables submit button + shows spinner for 2.2s
│ └─ Clears sessionStorage space selection
│
├─ Keyframe Injection ───────────────────────────
│ • Injects @keyframes fadeInUp via <style> tag
│ • Keeps CSS file untouched
│
└─ Misc ─────────────────────────────────────────
• Lucide re-init on window.load
• Footer copyright year auto-update

text

---

## ✨ Interactive Features

### 1. Sticky Glassmorphism Navbar
- Fixed top, blur backdrop, gold hairline bottom border
- Animated gold underline on desktop nav links
- Mobile hamburger → slide-out panel

### 2. Venue Filter Tabs
- Client-side filtering (no page reload, no server call)
- Cards re-animate with `fadeInUp` on every filter change
- Active tab styling driven by JS

### 3. "Inquire About This Space" → Form Pre-Select
- Click any venue card's inquire button
- Space name saved to `sessionStorage` **and** applied to `#preferredSpace` if it exists
- Auto-scrolls to `#booking`
- On page reload, `sessionStorage` restores the selection
- Custom event `spaceSelected` fired for future integrations

### 4. Gallery Lightbox
- Click any gallery image → full-screen modal
- Caption shown below image
- Multiple close paths: X button, backdrop click, Escape
- Body scroll lock while open

### 5. Smart Quote Form
- Real-time error clearing
- Full client-side validation
- Pre-filled WhatsApp message (bold labels)
- Nice date formatting
- Spinner feedback on submit

### 6. Floating WhatsApp Button
- Always visible, bottom-right
- Pulsing red dot on mobile to draw attention
- Pre-filled message ready to go

---

## 💬 Form & WhatsApp Integration

### How It Works

1. User fills out the form.
2. Clicks **"Send Request via WhatsApp"**.
3. JS validates every field.
4. If valid, builds a formatted message:
Hello WaterFalls Event Center,

I'd like to check availability and request a quote for my event:

Name: Adaeze Okafor
Phone: 0812 169 7167
Event Date: Fri, 14 Mar 2025
Event Type: Wedding
Guests: 250
Preferred Space: Main Hall + VIP Gallery
Catering Needs: Jollof rice + grilled chicken for 250 guests, plus small chops station.

Please let me know if this date is available and share a quote. Thank you!

text

5. Opens `https://wa.me/2348121697167?text=<URL-encoded-message>` in a new tab.
6. Submit button shows a spinner + "Opening WhatsApp..." for 2.2 seconds.

### WhatsApp Number

The number is hardcoded in **three places**:

| Location | Format |
|---|---|
| Form submit handler (`WA_NUMBER` constant) | `2348121697167` (no +, no spaces) |
| Inline footer link | `https://wa.me/2348121697167?text=...` |
| Floating WhatsApp button | `https://wa.me/2348121697167?text=...` |

To change the number, update all three.

### No Backend Required

This site intentionally has **zero server-side code**. All submissions go through `wa.me` deep links — this means:
- ✅ Zero hosting cost for form handling
- ✅ Zero spam (no public form endpoint)
- ✅ Works on any static host (Netlify, Vercel, GitHub Pages, cPanel)
- ✅ Instant response to the business owner

---

## 🚀 Setup & Installation

### Prerequisites

- A modern browser
- Basic text editor
- **A compiled `./dist/output.css`** containing your Tailwind v4 theme tokens

### Step 1 — Clone / Download

Place `index.html` and `README.md` in your project root.

### Step 2 — Compile Tailwind CSS v4

This project uses **Tailwind CSS v4 with locally compiled output**. You must generate `dist/output.css` with the following theme tokens configured.

**Option A — Using `@theme` in CSS (v4 native):**

Create a source file, e.g. `src/input.css`:

```css
@import "tailwindcss";

@theme {
  --color-navy: #0F172A;
  --color-gold: #D4AF37;
  --color-cream: #FAF9F6;

  --font-serif: "Playfair Display", serif;
  --font-sans: "Plus Jakarta Sans", sans-serif;
}
Then run:

bash
npx @tailwindcss/cli -i ./src/input.css -o ./dist/output.css --watch
Option B — Using tailwind.config.js (v3 compatibility style):

js
// tailwind.config.js
module.exports = {
  content: ["./index.html"],
  theme: {
    extend: {
      colors: {
        navy: "#0F172A",
        gold: "#D4AF37",
        cream: "#FAF9F6",
      },
      fontFamily: {
        serif: ['"Playfair Display"', "serif"],
        sans: ['"Plus Jakarta Sans"', "sans-serif"],
      },
    },
  },
  plugins: [],
};
Step 3 — Open in Browser
Open index.html directly, or serve it via:

bash
# Python 3
python -m http.server 8000

# Node.js (http-server)
npx http-server

# VS Code
# Right-click index.html → "Open with Live Server"
Then visit http://localhost:8000.

Step 4 — Deploy
The site is fully static and can be deployed to any host with zero configuration:

Netlify — drag-and-drop the folder

Vercel — vercel deploy

GitHub Pages — push to gh-pages branch

cPanel / shared hosting — upload index.html + dist/output.css via FTP

AWS S3 + CloudFront — standard static site setup

🎨 Customization Guide
Change the WhatsApp Number
Search for 2348121697167 in index.html — there are 3 occurrences:

const WA_NUMBER = '2348121697167'; (form submit handler)

Footer WhatsApp link (https://wa.me/2348121697167?text=...)

Floating WhatsApp button (https://wa.me/2348121697167?text=...)

Update Business Contact Info
What to change	Search for
Primary phone	+234 812 169 7167 / +2348121697167
Secondary phones	0706 862 4629 / 0704 868 3853
Email	waterfallsevent@gmail.com
Address	33 Billings Way
Instagram	waterfallseventcenter
Update Gallery Images
Each gallery image is an <img> inside a <figure class="gallery-item">. To swap:

Change the src URL (use Unsplash, Cloudinary, or your own CDN)

Update the alt text

Update the <figcaption><span> text (appears on hover + in lightbox)

Update Testimonials
Testimonials live in <article> blocks inside the review grid. To add or edit:

Update the <p> quote

Change the avatar initial inside <div> (e.g. A)

Change the reviewer name and event context

Adjust the star rating icons if needed

Change the Sample Catering Packages
Three <div> blocks with class relative flex flex-col p-6 .... The middle one (Signature Affair) has a gold border, gradient fill, and a "Most Popular" ribbon — replicate that pattern to feature a different package.

Update the Google Map
The iframe src is:

text
https://www.google.com/maps?q=33+Billings+Way,+Oregun,+Ikeja+101233,+Lagos&output=embed
To change the location, replace the address after q=. To use specific coordinates:

text
https://www.google.com/maps?q=6.6085,3.3597&output=embed
Add a New Section
Follow the established pattern:

Wrap in <section id="your-id" class="relative bg-navy/cream py-20 md:py-28 overflow-hidden">

Use the same header block: eyebrow (text-gold uppercase tracking-[0.3em]) → <h2 font-serif> → subheadline

Add a link to it in the navbar (<a href="#your-id">) and footer (<a href="#your-id">)

If interactive, add a script block at the end of body (or extend the last IIFE)

Change Brand Colors
Update the theme tokens in your Tailwind source file (see Setup Step 2). Then recompile output.css.

✅ Testing Checklist
Before going live, verify:

Visual
□ All 7 sections render correctly on:
□ iPhone SE (375px)
□ iPhone 14 Pro (393px)
□ iPad (768px)
□ Desktop (1440px+)
□ Gold accents render consistently
□ Playfair Display + Plus Jakarta Sans load correctly
□ No horizontal scroll on any viewport
Navigation
□ Sticky navbar stays fixed on scroll
□ Glassmorphism effect visible (blur + semi-transparent)
□ All desktop nav links scroll smoothly to sections
□ Mobile hamburger opens slide-out menu
□ Mobile menu closes on: X, overlay click, link click, Escape
□ Body scroll locks when mobile menu is open
Section 2 (About)
□ Image cluster floats correctly (kitchen thumbnail, rating badge)
□ No overlap issues on mobile
Section 3 (Venues)
□ All 4 filter tabs work
□ Each tab shows the correct subset of cards
□ Cards animate in with fadeInUp on filter change
□ Clicking "Inquire About This Space" scrolls to #booking
□ The #preferredSpace dropdown auto-selects the clicked space
□ Reloading the page after clicking "Inquire" preserves the selection
Section 4 (Catering)
□ All 3 package CTAs link to #booking
□ Signature Affair card is visually featured (gold border + gradient)
Section 5 (Gallery + Testimonials)
□ Gallery masonry renders correctly at all breakpoints
□ Clicking any image opens the lightbox
□ Lightbox shows correct image + caption
□ Lightbox closes on: X, backdrop, Escape
□ Body scroll locks while lightbox is open
□ Testimonial star ratings match their quote
Section 6 (Form + Map)
□ All 7 fields render with icons
□ Date input shows today as the minimum
□ Submitting with empty fields shows all errors
□ Submitting with invalid phone (e.g. 123) shows error
□ Submitting with past date shows error
□ Submitting with valid data opens WhatsApp Web/App
□ Message is formatted correctly with all data
□ Submit button shows spinner for ~2.2s
□ Google Map iframe loads correctly
□ "Directions" link opens Google Maps
Section 7 (Footer + Float)
□ All footer links work
□ All 3 phone numbers are clickable tel: links
□ Email opens mail client
□ Instagram opens in new tab
□ Copyright year auto-updates
□ Floating WhatsApp button is visible
□ Clicking it opens WhatsApp with pre-filled message
□ Pulsing dot visible on mobile only
Technical
□ lucide.createIcons() renders all icons (no empty squares)
□ No console errors
□ No 404s for images
□ Page loads in < 3s on 3G
🌐 Browser Support
Tested against modern evergreen browsers:

Browser	Support
Chrome / Edge	✅ Full (latest 2 versions)
Firefox	✅ Full (latest 2 versions)
Safari (macOS + iOS)	✅ Full (latest 2 versions)
Samsung Internet	✅ Full
Opera	✅ Full
Known Limitations
backdrop-filter (glassmorphism navbar) — supported everywhere modern; renders as a solid fallback color on ancient browsers. No functionality loss.

CSS columns (masonry gallery) — full support everywhere modern.

CSS color-scheme: dark (date input) — full support in modern browsers, no-op on older ones (still usable, just default colored).

sessionStorage — used for the inquire → form pre-select. Wrapped in try/catch; if blocked (rare, e.g. Safari private mode), the rest of the site still works — the dropdown just won't auto-fill.

⚡ Performance Notes
What's optimized
No framework — vanilla JS + static HTML = near-instant TTI

No CSS build at runtime — locally compiled, single CSS file

Lazy-loaded images — all non-hero images use loading="lazy"

Lazy-loaded map — Google Map iframe uses loading="lazy" so it never blocks the hero

Font display=swap — Google Fonts load without blocking text render

Hero image loading="eager" — the most important visual loads first

Preconnect hints — preconnect to fonts.googleapis.com and fonts.gstatic.com

No render-blocking JS — all scripts are at the bottom of <body>

What could be improved
Self-host Lucide instead of using the CDN for production (removes a network round-trip and a third-party dependency).

Self-host Google Fonts (or use font-display: optional) for zero-CLS font loading.

Optimize Unsplash images — current URLs use ?q=80&w=1200, but production should use tighter parameters or a CDN (e.g. Cloudinary) with f_auto,q_auto.

Preload the hero image with <link rel="preload"> for faster LCP.

Consider a service worker for offline caching if you plan to expand to a PWA.

♿ Accessibility
The site has been built with accessibility in mind:

✅ Semantic HTML — <header>, <nav>, <section>, <article>, <footer>, <figure>, <figcaption>

✅ Alt text on every image, describing the scene

✅ aria-label on icon-only buttons (hamburger, close, floating WhatsApp)

✅ role="tab" + aria-selected on filter tabs

✅ aria-label on filter container (aria-label="Filter venues by category")

✅ Keyboard navigable — all CTAs and links are <a> or <button> elements

✅ Escape key closes mobile menu and lightbox

✅ Focus states — focus:ring-2 focus:ring-gold on interactive elements

✅ Form labels — every input has a <label for="...">

✅ Error messages — visually shown and clearly worded

✅ Color contrast — gold on navy, cream on navy, and navy on cream all meet WCAG AA for body text

✅ Body scroll lock prevents confusing scroll when modals/menus are open

Potential improvements
Add aria-live="polite" to the form error container for screen-reader announcements on validation.

Add aria-current="page" handling for the active nav link (currently not implemented — only gold underline is visual).

Consider a skip-to-content link for keyboard users.

🚧 Known Limitations & Future Improvements
Current Limitations
Limitation	Notes
No backend	Form opens WhatsApp — appropriate for the brief, but not a real database record.
Placeholder images	Unsplash URLs may break if the source removes them. Production should use your own CDN.
No CMS	Content is hardcoded in HTML. Editing requires touching the file.
No analytics	No Google Analytics / Plausible / Meta Pixel installed.
4 script blocks	Because sections were built incrementally; functionally fine, but could be consolidated.
No <noscript> fallback	If JS is disabled, the form, gallery lightbox, and mobile menu won't function.
No form data persistence	Closing the browser mid-fill loses everything except the pre-selected space (sessionStorage).
Instagram link is a placeholder	Uses the handle @waterfallseventcenter — verify the real URL.
Recommended Next Steps
Self-host Lucide + Google Fonts for zero third-party dependencies.

Compress images using Cloudinary or Cloudflare Images.

Add a <noscript> banner for users with JS disabled.

Add analytics (Plausible is privacy-friendly and lightweight).

Add a lightweight backend for form logging (Formspree, Netlify Forms, or a simple serverless function) — even if WhatsApp remains primary, a fallback record is useful.

Add a FAQ section before the form (common questions: cancellation policy, deposit, decor rules, outside catering policy).

Add structured data (JSON-LD) for LocalBusiness — improves SEO and Google Business visibility.

Add OG-image and Twitter card meta tags for social sharing.

Consolidate script blocks into one for cleanliness.

Consider adding a booking calendar (Calendly or a custom date-picker) if bookings become high-volume.

📄 License
This project was custom-built for WaterFalls Event Center & Kitchen.

Business content, copy, and brand identity belong to WaterFalls Event Center & Kitchen.

Placeholder images are sourced from Unsplash and are free to use under the Unsplash License.

Code (HTML/CSS/JS) — ownership transfers to WaterFalls upon delivery. Reuse by third parties requires permission.

📞 Contact & Support
For questions, updates, or feature requests:

Business: WaterFalls Event Center & Kitchen

Primary WhatsApp: +234 812 169 7167

Email: waterfallsevent@gmail.com

Location: 33 Billings Way, Oregun, Ikeja 101233, Lagos, Nigeria

Built with intention, shipped with love. ✨

WaterFalls Event Center & Kitchen — Where Elegance Meets Celebration.