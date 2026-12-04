# Upgrade brief for Google AI Studio

This site is a single-file static website (`index.html`) for a private piano and violin teacher.
The preview is hosted on **GitHub Pages** from the `main` branch of `jstats/music-studio-site`.
Keep it a zero-build site: plain HTML, CSS and JavaScript in `index.html`, no frameworks, no build step.

## Rules
- Work on a new branch and open a pull request; don't push straight to `main`.
- Keep the English | Kiswahili toggle working for every new piece of text (add both languages to the `translations` object).
- No made-up facts about the teacher. Where real details are missing, leave a clearly marked `<!-- EDIT: ... -->` placeholder.
- Keep the page light: images under 300 KB each, no heavy libraries.

## Upgrades, in order

1. **Booking form that works on GitHub Pages.**
   The form currently posts to Netlify Forms, which does not exist on GitHub Pages, so submissions show the error message.
   Add a WhatsApp button beside the form that opens `https://wa.me/<number>?text=...` with the form's answers pre-filled.
   Use a placeholder number marked `<!-- EDIT: WhatsApp number -->`.
   Keep the Netlify code so it still works if the site later moves to Netlify.

2. **Testimonials are invented placeholders.**
   Mark the section clearly as sample text (e.g. a small "Sample — to be replaced" note) until real parent quotes are added, or hide the section with a simple switch at the top of the script.

3. **Placeholders still to fill** (search for `EDIT:`): studio name, teacher name, city/area, bio, email, phone/WhatsApp, `images/hero.jpg`, `images/teacher.jpg`.
   Collect these from the teacher; don't invent them.

4. **Accessibility check.** Keyboard focus visible on all buttons, `aria-pressed` on the Lesson Finder and language toggle buttons, colour contrast of the gold text on the navy background at least 4.5:1.

5. **Kiswahili review.** Make the phrasing natural for Kenyan parents (e.g. "Masomo ya piano na violin kwa watoto").

6. **SEO and sharing.** Add a meta description, Open Graph title/description/image (`images/hero.jpg`), and a favicon.

7. **Optional later:** fees section (placeholder amounts marked `EDIT:`), lesson timetable, and a small gallery of recital photos (only with parents' permission for any child shown).
