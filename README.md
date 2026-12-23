# 📄 Interactive PDF Builder

> ⚖️ This repository is protected under a binding [Legal Disclaimer](./LEGAL_DISCLAIMER.md) that governs all use, cloning, and forking from the date of inception. Please read before use.

> Web-based PDF builder for creating interactive flipbooks with embedded media, buttons, and hotspots. Built for 3C Public Library to create engaging course materials and training documents.
> Live at [builder.3c-public-library.org](https://builder.3c-public-library.org).

---

**⚠️ Intellectual Property Notice**
This repository is open source under the MIT License — the code skeleton is free to clone and adapt.
The 3C Thread To Success™ brand, including its name, structure, characters (Caelum, Aurion, Jan, Casey, Anica), persona system (Falcon, Panther, Wolf, Lion), philosophy, and overall ecosystem identity remains the intellectual property of the creator and is **not** included in this license.
Commercial use of the brand or replication of the ecosystem identity is not permitted without permission.

---

## 🎭 The 3C Ecosystem

This project is part of a larger system built around five core identities:

**Aurion** → Engagement & Experience — 3C Mascot, community voice, diamond-energy guide
**Caelum** → Structure & Direction — Chief Advisor, PR Manager, Brand Integrity Officer
**Jan** → Clarity & Support — Writing Director, Lifeline Mentor & Anchor
**Casey** → Story & Play — Creative Director, Lifeline Playmaker & Ace Maven
**Anica (Founder)** → Authority & Vision — Systems Strategist, Project Architect, the Chef

Together, they create a balanced environment for growth, learning, and progression.

---

## 🎯 What It Does

[![Cloudflare Pages](https://img.shields.io/badge/Cloudflare-Pages-orange)](https://pages.cloudflare.com/)
[![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-orange)](https://workers.cloudflare.com/)

An owner-only builder for interactive PDF flipbooks. The owner signs in, builds the pages, saves the project, generates the PDF, and readers open it in a public viewer.

- **Page builder** - Add pages, upload a background image per page, navigate by thumbnails
- **Interactive elements** - Buttons, invisible hotspots, links
- **Embedded media** - Videos, images and audio, uploaded to R2 (up to about 100 MB each; a larger file is put in the bucket and added by its link)
- **3C branded assets** - Pre-loaded 3C buttons and emoji badges, plus custom uploads
- **Version number** - A version field (v1.0) with a button that raises it (v1.0 to v1.1)
- **Saved projects** - Save a project; the Projects page lists them and opens one in the builder to keep editing
- **Live preview** - Preview before generating
- **Viewers** - Flipbook viewer, standard viewer and presentation viewer (public, no sign-in)

---

## 🚀 How to Use

### 0. Sign in
The builder is owner only. Opening `https://builder.3c-public-library.org` signs you in with GitHub through Supabase; any other account is signed out again.

### 1. Create Pages
- Click "Add Page" to create a new page
- Upload background images for each page
- Use page thumbnails to navigate between pages

### 2. Add Interactive Elements

**3C Buttons:**
- Generic, ClubHouse, Training, Reframe
- Click button, enter a URL, button added to the library

**3C Emoji Badges:**
- ClubHouse, Training, Diamond (and more under the emoji folders)
- Decorative or clickable

**Media:**
- Upload videos: stored in R2 (the builder does not use Cloudflare Stream for uploads)
- Upload images: stored in R2
- Add media URLs directly

**Interactive Elements:**
- Add Button: visible clickable button
- Add Hotspot: invisible click area

### 3. Position Elements
- Drag elements anywhere on the page
- Resize using the corner handle
- Delete using the trash icon

### 4. Configure Settings
- **Title and Author** - required to save
- **Version Number** - raise it with the button next to the field
- **Folder and Subfolder** - decide where the PDF is filed in R2 (a path preview is shown)
- **Page Size** - A4, Letter, Legal
- **Orientation** - Portrait or Landscape

### 5. Generate PDF
- Click "Preview" to review all pages
- Click "Generate PDF" when ready
- View it in the flipbook viewer

---

## 📁 Projects & Storage

### Save Draft, Projects and Export
- **Save Draft** is manual. Title, author and folder name are required, and at least one page. Auto-save is switched off in the code (large projects timed out the database).
- Saving puts the project file (JSON) in R2 as `interactive-pdf/2026/drafts/<project id>.json` and writes a row for it in the Supabase table `pdf_projects`. The table is the list of projects; the file in R2 is the project itself.
- **Projects** (`projects.html`) is its own page. It lists everything in the `pdf_projects` table. Click a project and it opens in the builder (`index.html?project=<id>`) for editing.
- **Export** (top bar of the builder) works from the screen only: it downloads what is open in the builder as a `.json` file. It reads nothing from R2 or Supabase, and it is not connected to the save process. The project must have been saved once.
- The old "Load Draft" button is switched off; projects are opened from Projects.

### R2 Storage (bucket `3c-library-files`)
```
interactive-pdf/2026/drafts/<project id>.json
interactive-pdf/2026/flipbook/<folder>/<subfolder>/<title>-v1.0.pdf
```
The second line is the path the builder shows before generating. Media uploads go to the same bucket through the Worker.

---

## 🎬 Viewing Interactive PDFs

All viewers are public (no sign-in). Readers get the files straight from `files.3c-public-library.org`.

### Flipbook Viewer
`https://builder.3c-public-library.org/flipbook.html?pdf=YOUR_PDF_URL`

- Magazine-style page turning, touch and swipe, fullscreen
- Embedded video playback, interactive hotspots

### Standard Viewer
`https://builder.3c-public-library.org/viewer.html?pdf=YOUR_PDF_URL&manifest=YOUR_MANIFEST_URL`

- Single-page navigation, video overlay player
- Keyboard shortcuts, zoom controls, hotspot detection

### Presentation Viewer
`https://builder.3c-public-library.org/presentation-viewer.html` - the presentation view, opened from the builder's "View Presentation" button.

---

## 📂 Repository Structure

```
interactive-PDF/
├── public/                    # Frontend (Cloudflare Pages serves this folder)
│   ├── index.html            # The builder (owner only)
│   ├── login.html            # GitHub sign-in
│   ├── auth-guard.js         # Owner check for the builder
│   ├── app.js                # Builder logic
│   ├── supabaseAPI.js        # Saving and loading projects
│   ├── config.js             # Public settings (Supabase URL and anon key, R2 address)
│   ├── projects.html         # Projects (lists saved projects, opens one in the builder)
│   ├── viewer.html / viewer.js
│   ├── flipbook.html / flipbook.js
│   ├── presentation-viewer.html / presentation-viewer.js
│   ├── manifest-generator.js
│   ├── _headers              # Cloudflare Pages headers
│   ├── fonts.css, fonts/     # Open Sans for the sign-in page
│   ├── vendor/               # Self-hosted libraries, icons and Tailwind CSS
│   ├── favicon.png
│   └── 3C Buttons/           # Brand assets
│
├── worker.js                 # Cloudflare Worker (API, owner only)
├── wrangler.toml             # Worker config
├── .github/workflows/
│   └── cloudflare-worker.yml # Worker deployment
│
├── tailwind/                 # Tailwind build settings (see SETUP.md)
├── DOC/                      # Reference docs and Supabase SQL (supabase-schema.sql is here)
├── Cloudflare/               # Older copies of the Worker files
├── 3C Buttons/               # Brand assets (root copy)
├── auth-guard.js, login.html # Older sign-in copies in the repo root (not in public/)
├── interactive-PDF-mainFINAL.zip  # Archive copy in the root
│
├── LEGAL_DISCLAIMER.md
├── LICENSE
├── README.md                 # This file
└── SETUP.md                  # Infrastructure, sign-in and deployment guide
```

The repo root also holds older helper files (`pdf-generator.js`, `pdf-creator.js`, `server.js`, `dev-server.js` and others) that the live builder does not load.

---

## ⚙️ How It Is Built

- **Frontend:** vanilla JavaScript on Cloudflare Pages at `builder.3c-public-library.org`. Tailwind styling, icons, fonts and all libraries (jQuery, turn.js, pdf.js, jsPDF, the Supabase sign-in library) are copied into `public/vendor` and `public/fonts` and served from the app itself. The only outside script left is the Cloudflare Stream player in the viewers (SETUP.md section 3). New Tailwind class names need a rebuild of `vendor/tailwind.css` (command in SETUP.md).
- **Worker:** `interactive-pdf-api` at `api.3c-public-library.org/pdf/*`. It handles uploads to R2 and lists and deletes files. It also has Cloudflare Stream routes, which the builder does not call. Deployed by GitHub Actions on a push that changes `worker.js` or `wrangler.toml`.
- **Storage:** R2 bucket `3c-library-files`, public at `files.3c-public-library.org`.
- **Database:** Supabase project Aurion 3C Mascot, table `pdf_projects`. The pages talk to it directly (the builder with the signed-in owner's login); there is no Edge Function.
- **Sign-in:** GitHub through Supabase, owner only (see Security and Privacy).

---

## 🔐 Security and Privacy

- **Owner only.** The builder hides itself until it has checked, through the Supabase function `is_owner()`, that the signed-in GitHub account is the owner. Anyone else is signed out and sent back to the sign-in page.
- **The Worker is owner only too.** Every route except `/api/health` needs the owner's login token and asks `is_owner()` again. It only answers browsers on `builder.3c-public-library.org` and `interactive-pdf.pages.dev`.
- **Database.** `pdf_projects` has row-level security switched on, with its policies set in Supabase (the SQL is in `DOC/supabase-owner-access.sql`).
- **No secrets in the repo.** Only the public Supabase URL and anon key appear in the code, as designed. The Worker's own keys (Cloudflare Stream) are stored as Worker secrets.
- **No third-party hosts for fonts, icons or libraries.** Visitors' browsers do not contact Google, a CDN or GitHub Pages to show the pages. The exceptions are video players: the Cloudflare Stream player script in the viewers, and YouTube or Vimeo when a project links a video from there.
- **Public viewers.** Readers need no account. The builder keeps nothing about readers.

---

## 📖 Documentation

- **[SETUP.md](./SETUP.md)** - Addresses, outside services, Supabase, Worker, sign-in, deployment, tests, open points
- **[DOC/supabase-schema.sql](./DOC/supabase-schema.sql)** - Database schema (older design: five tables; only `pdf_projects` is used by the live app)
- **[DOC/supabase-owner-access.sql](./DOC/supabase-owner-access.sql)** - Owner-only access rules for `pdf_projects`
- **DOC/** - Other older reference notes
- **[LEGAL_DISCLAIMER.md](./LEGAL_DISCLAIMER.md)** and **[LICENSE](./LICENSE)** - MIT License, see LICENSE for details

---

## 🔗 Links

- **Live App:** https://builder.3c-public-library.org
- **API:** https://api.3c-public-library.org/pdf/
- **Files:** https://files.3c-public-library.org
- **Viewer:** https://builder.3c-public-library.org/viewer.html
- **Flipbook:** https://builder.3c-public-library.org/flipbook.html

---

## 🧱 Build Highlights

- Interactive PDF Editor & Flipbook System
- Custom Emoji System with Dynamic Loading
- Event Delegation & Video Playback Integration
- Zoom Controls & Dark Mode Enhancements

---

**Built for 3C Public Library**
**Deployed on Cloudflare**
**Last Updated:** 23 December 2026

---

## 🎨 Credits

*Designed and Built with ❤️ by Claude (Anthropic) × Chef Anica · 3C Thread To Success™ Cooking Lab* 🧪👨‍🍳

*"Think Smarter, Not Harder — Zero Shortcuts"*

---

## 👤 Creator

**Anica-blip ("Chef")**
Founder of 3C Thread To Success™ ("Cooking Lab")
Independent Creator | Community Builder

---

## 🧠 Philosophy

*"Think it. Do it. Own it."*

This project was built from vision, persistence, and a commitment to creating meaningful and structured experiences — even with minimal resources. The Interactive PDF Builder exists so that a plain document can become something people want to explore.
