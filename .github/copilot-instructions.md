**Repository Summary**
- **Type:** Static website (plain HTML/CSS with image assets) in repository root.
- **Key files:** `reservation.html`, `gallerie.html`, `casamance.html`, `contact.html`, `à visiter.html`, `casa.CSS`, `reserv.CSS`.

**Big Picture / Architecture**
- **Single-purpose pages:** Each `.html` file is a standalone page (no SPA framework, no server-side code). Changes are local to files and their referenced assets (images, CSS).
- **Assets colocated:** Images and CSS live at repository root (not in `assets/`); expect relative paths like `./plat.jpg` and `./casa.CSS` used across pages.
- **Styling split:** There are two distinct style sheets: `casa.CSS` (general site styles) and `reserv.CSS` (reservation page styles). When editing page layout or form appearance, update the corresponding CSS file.

**Developer Workflows**
- **Preview locally:** Open HTML files directly in a browser or run a simple HTTP server. Example (PowerShell):
  - `cd "c:\Users\biran\OneDrive\Desktop\Huggingface web\Casa"`
  - `python -m http.server 8000` (then open `http://localhost:8000/reservation.html`)
- **No build/test system:** There are no build tools or automated tests in the repo — changes are validated by visual inspection in a browser. Search-and-replace across files may be necessary for cross-page updates.

**Project-specific Conventions & Patterns**
- **Filename casing and accents:** Several files use uppercase extensions (`.CSS`) and accented characters (`à visiter.html`). Preserve original filenames and casing when editing or referencing files — some deployment environments may be case-sensitive.
- **Relative links:** Pages use direct relative links (e.g., `href="reservation.html"` or `src="plat.jpg"`). When moving files, update all referencing pages.
- **CSS split-by-purpose:** Use `casa.CSS` for global layout changes and `reserv.CSS` for reservation-specific styles. Example: if modifying reservation form markup in `reservation.html`, mirror style changes in `reserv.CSS`.
- **Images in root:** Images are referenced directly from the repo root. When adding new images, follow existing naming patterns and update any gallery markup in `gallerie.html`.

**Integration Points & External Dependencies**
- **None external:** This repository contains no external services, APIs, or package manifests. Typical integrations (analytics, payment gateways) are not present.
- **Local tooling assumption:** Commands for local preview assume Python or Node may be available. If using `npx http-server` or similar tools, ensure they are installed on the developer machine.

**Common Tasks & Where To Edit**
- **Change site-wide header/footer:** Edit the header/footer markup in each `.html` file (there's no shared template) and update `casa.CSS` for styles.
- **Update reservation form:** Edit form markup in `reservation.html` and styles in `reserv.CSS`.
- **Update gallery images:** Edit `gallerie.html` and add/remove image files at repo root.

**Guidance for AI code edits**
- **Be conservative with renames:** Do not rename files or change casing unless also updating every reference. Prefer editing content in-place.
- **Keep paths exact:** Use the exact filename (including accents and `.CSS` casing) when generating or updating HTML `href`/`src` attributes.
- **Minimal diffs:** Make focused, minimal edits per PR — e.g., a layout fix should touch only the affected `.html` and the relevant `.CSS` file.
- **Document non-obvious changes in PR description:** When a change affects multiple pages (e.g., header markup), list the files modified and any manual follow-ups (image moves, path updates).

**Examples (concrete snippets)**
- Preserve a link to the reservation page exactly as used in the repo:
  - ` <a href="reservation.html">Réserver</a>`
- Edit the reservation stylesheet when changing the form layout in `reservation.html`:
  - File to edit: `reservation.html`
  - Styles to update: `reserv.CSS`

**What I couldn’t discover**
- There are no build/test scripts, contributor guidelines, or CI configuration to reference. If you use a specific dev server or deployment steps, please add them to `README.md` or this file and I will merge them into these instructions.

If any sections are unclear or you want more detail (for example: a recommended local dev server, or conventions for adding images), tell me which area to expand and I will iterate.
