# Oakridge Community School Homepage

A responsive, semantic HTML5 and CSS3 homepage for **Oakridge Community School** (Grades K–12), designed with a soft cream palette, navy blue and forest green accents, and a strong focus on CSS typography.

## Project Structure

```text
.
├── index.html                    # Semantic HTML5 homepage
├── styles.css                    # External stylesheet (typography, layout, responsive rules)
└── assets/
    └── images/
        └── school-campus.jpg     # Hero campus photograph
```

## Features & Sections

- **Navigation Bar**: School SVG crest, brand title, section links (`Home`, `About Us`, `Academics`, `Admissions`, `Events`, `Contact`), highlighted `Apply Now` CTA, and a zero-JavaScript responsive mobile menu built with `<details>`.
- **Hero Section**: Headline (*"Learning Today, Leading Tomorrow."*), school introduction, `Explore Our School` and `Admissions` CTAs, key metrics, and framed campus photography.
- **About Our School**: School overview, side-by-side **Our Mission** and **Our Vision** cards, and four **Core School Values** (`Integrity`, `Curiosity`, `Belonging`, `Stewardship`).
- **Academic Programs & Admissions**: Three program cards (`Primary Education`, `Middle School`, `Secondary Education`) with curriculum pillars plus an admissions callout banner.
- **Why Choose Us**: Four feature pillars (`Experienced Teachers`, `Student-Centered Learning`, `Safe Learning Environment`, `Extracurricular Activities`) on a high-contrast navy band.
- **Upcoming Events**: Three event cards with `<time>` date blocks, categories, schedules, and descriptions.
- **Contact Section**: Campus `<address>`, email, phone, office hours, and an accessible HTML5 inquiry form.
- **Footer**: School summary, quick navigation, program links, social links, and copyright notice.

## Typography & Design Highlights

- **Font Pairing**: `Newsreader` (serif) for headings (`h1`–`h3`) and stat values; `Plus Jakarta Sans` (sans-serif) for body copy, navigation, forms, and sub-headings (`h4`–`h6`).
- **Color Palette**: Soft cream (`#FAF7F0` / `#F1EBE0`), deep navy (`#14284B` / `#0E1D38`), and forest green (`#246A4D`).
- **CSS Text Styling**: Fluid `clamp()` type scale, complete `H1`–`H6` hierarchy, `max-width: 64ch` paragraph measure, custom `letter-spacing` and `word-spacing`, purposeful `text-transform: uppercase`, subtle `text-shadow` on selected headings, and animated `text-decoration-color` / `text-underline-offset` link underlines.
- **Responsive Design**: Built with CSS Grid and Flexbox across breakpoints at `1024px`, `900px`, and `680px`, plus `prefers-reduced-motion` support.

## Preview Locally

Open `index.html` directly in a browser, or serve the directory with any static server:

```bash
python -m http.server 8080
```

Then visit `http://localhost:8080/`.

## Image Attribution

- Campus photograph (`assets/images/school-campus.jpg`): Wikimedia Commons (*Lane Technical High School, Chicago, IL*), licensed under **CC BY-SA 2.0**.
