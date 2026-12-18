# CLAUDE.md

TLnagarut (TL נגרות) — a small, fast showcase site in three languages (English / Hebrew / Russian) for
Tomas Janulionis' custom woodworking and cabinetry workshop in Haifa, Israel.
Plain HTML/CSS/JS, **no build framework**, hosted on GitHub Pages.

Live address: **https://tlnagarut.co.il/** (English),
**https://tlnagarut.co.il/he/** (Hebrew) and **https://tlnagarut.co.il/ru/**
(Russian). The old address
https://tlnagarut.github.io/workshop/ redirects there. The address is set once,
as `siteUrl` in `content/contact.yml`; the build writes it into every page,
`sitemap.xml` and `robots.txt`.

## What this site is for

It is a shop window, not a web shop. It has three jobs:

1. Be **found** — on Google and by AI assistants — when someone looks for custom
   cabinets or solid wood doors in Haifa.
2. Build **trust** — clients and interior designers check the site before they call.
3. Make it **easy to get in touch**.

Keep it lean: a short intro, the best project photos, the workshop's equipment,
and contact details. Do not add pages, sections, blogs or features unless the
owner asks.

## About the business — use only these facts

- Names: "TLnagarut" in English, "TL נגרות" in Hebrew. Use exactly these
  spellings everywhere (pages, titles, metadata, structured data).
- Custom cabinetry and furniture, solid wood doors, cabinet panel production,
  hardware installation.
- Workshop address: Arye Shenkar Street 35, Haifa, Israel.
- Everything is done in-house: design, cutting, assembly, spray finishing,
  installation.
- Equipment worth showing: SCM Minimax edgebander, Blum hardware systems,
  Fuji HVLP spray finishing.
- Busellato Jet Optima RT21A CNC nesting machine: installed and working (owner,
  November 2026). Shown first in the equipment list and in the "CNC cutting"
  section (text: `cnc:` in `content/workshop.*.yml`), which also offers CNC
  cutting as a service to carpenters, designers and contractors. Do not add
  machine figures (sheet size, spindle power, speeds) unless the owner gives
  them.
- Phone, email, Instagram and any other contact details live in
  `content/contact.yml`. That file is the **single source of truth**.
- Google Business Profile: exists and is verified (name "TLnagarut"). Its two
  links are in `content/contact.yml`: `googleProfile` (the profile with its
  reviews — the "Google reviews" button and links go there) and `googleMaps`
  (given to Google in the home page's business data). Do not show a star
  rating or a number of reviews on the site: they change, and the site would
  go out of date.
- Hebrew wording: the Hebrew pages are written for what people type into
  Google — "נגר בחיפה", "מטבחים בהתאמה אישית", "ארונות קיר בהתאמה אישית".
  In Hebrew text say "בהתאמה אישית" (not "בהזמנה אישית") and "ארונות קיר"
  for built-in wardrobes, and keep those words in the Hebrew titles.

**Never invent** a phone number, email, price, client name, years in business,
award, certificate or business registration number. If something is missing,
leave it out and tell the owner what's missing.

## Audience — the person editing this is non-technical

The site owner uses Claude Code to make changes and **is not a programmer**.
Keep this in mind:

- Explain what you're doing in plain language — avoid jargon, or define it when
  you must use it. Skip the deep technical detail unless asked.
- Default to making the change yourself rather than handing back instructions or
  code snippets for them to run.
- Most requests will be about **content** (text, photos, project entries, contact
  details) — these live in `content/*.yml` and the photos folder (see Photos). Make the edit,
  then run the build for them (see below); don't ask them to run commands.
- After a change, tell them how to see the result (e.g. "run `./preview.sh`" or
  describe what changed) and confirm it looks right.
- Before anything irreversible (deleting files, removing a project, force-pushing),
  pause and explain in plain terms what will happen, and ask first.

## Which files you may open

Only open files inside the site folder, the photo folders
(`~/dev/tl-nagarut-photos/`), or files the owner names. Never browse
Downloads, Desktop or other personal folders.

## Start of session — sync with git first

The owner won't think to do this, so **do it for them**. At the start of a
session, before making changes, run `git pull` (after a `git fetch`) to make
sure you're working on the latest version of the site. The site may have been
updated from another computer or by the deploy process, and editing a stale
copy causes conflicts later.

- If the working copy has uncommitted changes or the pull would conflict, **stop
  and explain in plain terms** before doing anything — don't force it.
- Mention briefly that you synced (e.g. "I pulled the latest version first"),
  so they know it happened.

## Layout

- `templates/index.html`, `workshop.html`, `in-the-workshop.html`,
  `projects.html` — the four pages' structure. **Edit these, not the generated
  HTML files.**
- `index.html`, `workshop.html`, `in-the-workshop.html`, `projects.html` (repo
  root, English), the same four in `he/` (Hebrew) and `ru/` (Russian), `sitemap.xml` and
  `robots.txt` —
  **generated** by `tools/build-pages.mjs` from the templates + `content/`.
  Never edit by hand.
- **Kitchens and Wardrobes pages** (`kitchens.html`, `wardrobes.html`, and in
  `he/` and `ru/`): one page per main service, built from
  `templates/service.html`; text in `content/services.*.yml`, photos chosen in
  `PAGES` in `tools/build-pages.mjs` (from `assets/projects/`). Added at the
  owner's request (Dec 2026) so Google has a page for "מטבחים בהתאמה אישית"
  and "ארונות קיר בהתאמה אישית". No town names in their photo captions.
- `content/*.yml` — all text (`about.en.yml` / `about.he.yml` / `about.ru.yml`,
  `workshop.*.yml`), contact details, and the photo list. `content/home.yml`
  chooses the home page's photos (top photo, "What we make" cards, "Recent
  work" tiles, the moving workshop row). `content/photos.ru.yml` holds the
  Russian photo captions. In `contact.yml`, `answers:` says who answers each
  language (Lina for Hebrew, Tomas for English and Russian); the WhatsApp and
  call buttons on that language's pages go to that person.
- **Design:** the layout and motion are Ethan's design (dark photo-led top,
  things that appear as you scroll, floating top bar, WhatsApp bar on phones);
  the colours, the "TLnagarut" / "TL נגרות" logo and the wording are the
  owner's. Colours are set once at the top of `assets/css/styles.css`.
- **Russian** is translated from the English text. A missing Russian line
  falls back to English (the build prints a warning). Russian project photos
  use the project's `title_ru` as their caption unless a photo has `alt_ru`.
- `assets/css/styles.css`, `assets/js/main.js` — styles and the small script
  (mobile menu, photo viewer), loaded directly.
- `assets/img/photos/` — **generated** web-ready photos + `manifest.json`.
- `assets/projects/<slug>/` — one folder per project on the Projects page:
  the owner's already web-ready photos (used as they are, not processed) and
  a `project.md` with `order`, titles, description and per-photo alt
  text (EN/HE). **Projects never show a town, city or place name** — not in
  titles, descriptions, alt text, folder or file names (owner's rule). "Haifa"
  stays where it describes the business itself. Photo 01 is the cover; 6 show, the rest behind "Show all
  photos". `tiles/` inside each folder holds **generated** 800 px copies for
  the small tiles (`tools/make-project-tiles.mjs`); tapping opens the full
  photo. The Projects page shows only these folders.
- `tools/*.mjs` — the build steps. `build.sh` runs them all. `preview.sh` opens
  the site in a browser.

## How pages are built

Each template is built three times: an English page in the repo root, a Hebrew
page (right-to-left) at the same name in `he/` and a Russian page in `ru/` — e.g. `workshop.html` and
`he/workshop.html`. Each has its own address, title and description in its
language, `hreflang` links to its twins, and is listed in `sitemap.xml`. The
language buttons (EN / עב / RU) are plain links to the twin pages. All text is written into the
HTML at build time, so search engines see full pages without running scripts.
In a template, `<h1 data-i18n="hero.title"></h1>` becomes that text in the
page's language; `data-i18n-aria="key"` gives a translated `aria-label`. `<!-- @name -->`
marks a generated block (head tags, Google business data, contact list,
equipment cards, photo grids, footer …) — see `BLOCKS` in `tools/build-pages.mjs`.

After editing any `content/*.yml`, a template, or the photo list, **run
`./build.sh`** (or use the **`rebuild-content` skill**). Skip the build for
edits to CSS or `assets/js/main.js`.

## Photos

The owner's **original photos live outside the site folder**, in
`~/dev/tl-nagarut-photos/<group>/` (groups: `hero`, `workshop`, `spray`,
`process` = the "In the workshop" page, `people` = the owners' portraits in
Contact: square, 600 px, under 100 KB; the Projects page uses
`assets/projects/` instead, see Layout), and
are never modified. `content/photos.yml` lists which photos are used, with a
descriptive file `name`, `alt_en`/`alt_he` and `caption_en`/`caption_he`.
`./build.sh` runs `tools/process-photos.mjs` (needs libvips: `brew install
vips`), which applies these rules to **every** photo — follow them for any photo
the owner adds later:

- **Upright:** rotate using the phone's rotation (EXIF orientation) tag.
- **Fixed shape per place:** gallery tiles **4:3**, big banner photos (`hero`)
  **16:9**. Crop so the important part of the piece stays in frame
  (libvips "attention" crop by default; set `focus:` — top / bottom / left /
  right / centre — when it picks wrong). Look at the result and check.
- **Sizes:** 480, 800, 1200 and 1600 px wide (never upscaled), **WebP + JPEG
  fallback**, each file **under ~300 KB**. Colours converted to sRGB; camera and
  GPS metadata stripped.
- **No filters or editing** — only rotate, crop, resize, compress, so the work
  looks the way it really looks.
- **Descriptive file names and alt text in both languages** — never `IMG_1234`.
- The build writes `width`/`height` on every image (no layout jumps), loads
  photos lazily except the top banner, and shows galleries as a grid of equal
  tiles; tapping opens a larger view (swipe on phones) with a bilingual caption.
- Processed files are **committed**, so the deploy needs no extra steps.
- Only use photos of the owner's real shop and work — no stock photos, no
  manufacturer screenshots.

The link-preview image (`assets/img/tlnagarut-custom-cabinets-solid-wood-doors-haifa.jpg`,
1200×630 JPG) is made by `tools/make-social-card.mjs`; replace it with a real
workshop photo when there is one.

## Deploy — keep `.github/workflows/deploy.yml` in sync with `build.sh`

The deploy workflow does **not** call `build.sh`. It re-runs the build steps
itself, so its list of `node tools/*.mjs` steps is a hand-kept copy of what
`build.sh` runs. **Whenever you add, remove, or reorder a step in `build.sh`,
mirror that change in `deploy.yml`** — otherwise the deployed site is built
differently from local. (Exceptions: `generate-placeholders.mjs`,
`process-photos.mjs` and `make-project-tiles.mjs` are local-only — their
output is committed.) Keep
`stamp-versions.mjs` last so it hashes the freshly generated files.

## Preview
- in VS Code: right click on `index.html` -> `Open in Integrated Browser`
- in Terminal: `./preview.sh` (opens index.html directly in the default browser)

- Never mention Lebanon or the Lebanese border anywhere on the site, in any language (owner, Dec 18 2026). Say "the north and the center, all the way to Tel Aviv" for the service area.
