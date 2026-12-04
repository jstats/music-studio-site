# Music Studio Website (Piano & Violin)

A lightweight, zero-build static website for a private piano and violin teacher serving children, graded music exam candidates (ABRSM/Trinity), and school/youth orchestra audition students. Designed for free static hosting on **Netlify** via **GitHub**.

## Folder Structure
```text
music-studio-site/
├── index.html          # Complete single-file site (HTML + CSS + JS)
├── netlify.toml        # Netlify static publish & security headers config
├── .gitignore          # Standard Git ignores
├── README.md           # Project overview & deployment checklist
└── images/
    └── README.txt      # Instructions for adding hero.jpg and teacher.jpg
```

## Preview
Live preview (GitHub Pages): https://jstats.github.io/music-studio-site/

Next upgrades for AI Studio: see `UPGRADE_BRIEF.md`.

## Key Features Included
- **English | Kiswahili Toggle:** Instant client-side translation saved in `localStorage`.
- **3-Question Lesson & Level Finder:** Recommends a program and weekly lesson length (30/45/60 min) and pre-fills the trial booking form.
- **Netlify Forms Integration:** `data-netlify="true"` with honeypot spam protection and bilingual AJAX confirmation messages.
- **Floating Studio Assistant:** Built-in bilingual FAQ widget plus a clearly marked placeholder before `</body>` for dropping in a free AI chatbot script (e.g., Asyntai, Botpress, or Tawk.to).

## Quick Checklist Before Deploying
1. Search `index.html` for `<!-- EDIT:` and replace placeholder studio name, teacher name, city, email, phone/WhatsApp, and bio.
2. Add `images/hero.jpg` and `images/teacher.jpg`.
3. Push this folder to a GitHub repository.
4. Import the repository in Netlify (leave Build Command blank, Publish Directory `.`).
5. Enable **Form detection** in Netlify (**Project configuration -> Forms**) and add the teacher's email under **Form notifications**.

## Notes for Code Review (Claude)
If reviewing before pushing to GitHub, suggested checks:
- Accessibility (ARIA attributes, contrast ratios, keyboard navigation)
- Swahili phrasing naturalness for Kenyan/East African parents
- Netlify Forms AJAX POST behavior and fallback handling
- Optional SEO / Open Graph meta tags once the custom domain is finalized
