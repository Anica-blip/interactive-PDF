<!-- Repo path: SETUP.md (interactive-PDF) -->
# Interactive PDF Builder — SETUP

Names only. No secret values are written in this file. Written to the Cooking Lab Standard, section G (v1.4), on 23.12.2026. It replaces the older SETUP.md (last dated 5 January 2026), whose two history entries are kept in section 10.

---

## 1. What it is

Repo: `Anica-blip/interactive-PDF`. An owner-only builder for interactive PDF flipbooks, with public viewers.

- **Builder** (`public/index.html`): owner signs in, builds pages with buttons, hotspots and media, saves the project, generates the PDF.
- **Projects** (`public/projects.html`): its own page. It lists everything in the `pdf_projects` table; a click opens that project in the builder (`index.html?project=<id>`) for editing. The builder's **Export** button works from the screen only: it downloads what is open in the builder as a `.json` file, without reading R2 or Supabase (it needs the project to have been saved once).
- **Viewers** (`flipbook.html`, `viewer.html`, `presentation-viewer.html`): public, no sign-in.
- **Worker** `interactive-pdf-api`: owner-only API for uploads to R2 (it also has Cloudflare Stream routes that the builder does not call).

## 2. Addresses

| What | Address |
|---|---|
| Builder (owner only) | `https://builder.3c-public-library.org/` |
| Sign-in page | `https://builder.3c-public-library.org/login.html` |
| Projects | `https://builder.3c-public-library.org/projects.html` |
| Flipbook viewer (public) | `https://builder.3c-public-library.org/flipbook.html?pdf=<PDF address>` |
| Standard viewer (public) | `https://builder.3c-public-library.org/viewer.html?pdf=<PDF address>&manifest=<manifest address>` |
| Presentation viewer (public) | `https://builder.3c-public-library.org/presentation-viewer.html` |
| Worker | `https://api.3c-public-library.org/pdf/` (route `api.3c-public-library.org/pdf/*`) |
| Files (R2, public) | `https://files.3c-public-library.org/` |
| Cloudflare Pages preview address | `https://interactive-pdf.pages.dev` (allowed by the Worker) |

## 3. External services

| Service | Used for |
|---|---|
| Cloudflare Pages | Hosts the `public/` folder. Project name `interactive-pdf` (from the old SETUP.md) |
| Cloudflare Workers | The API, Worker `interactive-pdf-api` (section 5) |
| Cloudflare R2, bucket `3c-library-files` | PDFs, project files (`interactive-pdf/2026/drafts/<id>.json`), uploaded media. Public at `files.3c-public-library.org`. Shared with the library |
| Cloudflare Stream | Not used for uploads: `uploadToStream` in `app.js` is defined but never called, and the code says videos go to R2. The Worker still has the Stream routes, and the three viewers load the Stream player script (`embed.cloudflarestream.com/embed/sdk.latest.js`). **This is the one outside script left**; it is the player of Cloudflare's service and is not copied into the repo |
| Supabase project Aurion 3C Mascot (`cgxjqsbrditbteqhdyus`) | Sign-in, the owner check `is_owner()`, and the table `pdf_projects` |
| GitHub | Sign-in provider (through Supabase) and Worker deployment (GitHub Actions) |
| YouTube, Vimeo | Embedded video players, only when a project links a video from there |

**Self-hosted since 23.12.2026** (all inside `public/`, nothing is loaded from a CDN, Google or GitHub Pages any more):

| What | Where | Version |
|---|---|---|
| Supabase sign-in library | `vendor/supabase/supabase.js` | supabase-js 2.121.0 |
| jQuery | `vendor/jquery/jquery-3.6.0.min.js` | 3.6.0 |
| turn.js (page turning) | `vendor/turnjs/turn.min.js` | r3 (from the turn.js project on GitHub) |
| pdf.js and its worker | `vendor/pdfjs/pdf.min.js`, `pdf.worker.min.js` | 3.11.174 |
| jsPDF | `vendor/jspdf/jspdf.umd.min.js` | 2.5.1 |
| Font Awesome Free (icons) | `vendor/fontawesome/css/all.min.css` and `webfonts/*.woff2` | 6.4.0 |
| Tailwind CSS | `vendor/tailwind.css`, built from `tailwind/` | 3.4.19 |
| Open Sans (sign-in page) | `fonts.css`, `fonts/open-sans-latin-wght-normal.woff2` | variable, latin |
| 3C button and emoji images | `3C Buttons/` (the pages used to read them from `anica-blip.github.io`; they now use `https://builder.3c-public-library.org/3C Buttons/…`) | |

Licences: jQuery, turn.js, pdf.js, jsPDF, supabase-js, Tailwind (MIT or BSD style); Font Awesome Free (icons CC BY 4.0, fonts SIL OFL 1.1, code MIT; the notice stays at the top of `all.min.css`); Open Sans (SIL OFL 1.1).

**Tailwind needs a rebuild when a page gets a new class name.** The Tailwind file used to be generated in the browser by the Tailwind CDN script; it is now a ready-made file, so a class that is not in it has no effect. Rebuild from the repo root (Node needed):

```
npx tailwindcss@3 -c tailwind/tailwind.config.js -i tailwind/input.css -o public/vendor/tailwind.css --minify
```

The empty stand-in picture for a video without a thumbnail (`app.js`) is now a small picture inside the code, not a request to via.placeholder.com.

## 4. Supabase

- **Project:** Aurion 3C Mascot (`cgxjqsbrditbteqhdyus`).
- **Table used by the live app:** `pdf_projects` (18 columns, row-level security on, 5 policies; read from the live project on 23.12.2026). The page reads and writes it directly, with the owner's login token. Policy wording was not read.
- **Other tables:** `DOC/supabase-schema.sql` describes five tables (`pdf_projects`, `pdf_pages`, `pdf_elements`, `pdf_templates`, `pdf_assets`). Only `pdf_projects` exists in the live project; the others are not used by the code. `DOC/supabase-owner-access.sql` holds the owner-only rules for `pdf_projects`.
- **Function:** `is_owner()` (SQL function, used by the page and the Worker).
- **Edge Functions:** none exist in the project (checked 23.12.2026). The Delete button on the Projects page was removed on 23.12.2026 because the function it called does not exist.
- **Sign-in:** GitHub provider. Redirect address used by the login page: `https://builder.3c-public-library.org/login.html`. That address must be in Supabase's redirect URL list; **not read from here**.
- **Public values in code:** the Supabase URL and anon key (`config.js`, `auth-guard.js`, `login.html`, `worker.js`), as designed.

## 5. Workers

| | |
|---|---|
| Name | `interactive-pdf-api` |
| Address | `https://api.3c-public-library.org/pdf/*` (zone `3c-public-library.org`) |
| Code | `worker.js`; config `wrangler.toml` |
| Deploy | GitHub Actions, `.github/workflows/cloudflare-worker.yml`, on a push to `main` that changes `worker.js`, `wrangler.toml`, `worker-api.js` or `r2-storage.js`; or run by hand (`workflow_dispatch`). Actions secrets, names only: `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID` |
| Bindings | R2 bucket `3c-library-files` as `R2_BUCKET` |
| Variables | `R2_PUBLIC_URL` (`https://files.3c-public-library.org`), `ENVIRONMENT` |
| Secrets the code reads, names only | `CLOUDFLARE_STREAM_TOKEN`, `CLOUDFLARE_ACCOUNT_ID` |
| Routes | `GET /api/health` (open); owner only: `POST /api/upload-pdf`, `POST /api/upload-media`, `POST /api/upload-stream`, `GET` and `DELETE /api/stream/…`, `DELETE /api/delete`, `GET /api/list`, `GET /api/info/…` |
| Browsers allowed | `https://builder.3c-public-library.org`, `https://interactive-pdf.pages.dev` (health answers all) |
| Register | Row B-3 in the Workers and Logins register: all routes owner-only except health; six unused secrets removed; done 18 Nov 2026 |

**Checked 23.12.2026:** the deployed code (read through Cloudflare) has the same routes, the same owner check through `is_owner()` and the same allowed addresses as `worker.js` in this repo. **Not checked:** the version id, Observability, and which secrets are set right now (no tool shows them).

## 6. Login

Owner only. GitHub sign-in through Supabase.

1. `public/index.html` loads the Supabase library and `./auth-guard.js` first. The page is hidden at once.
2. No session: the visitor is sent to `login.html` with a `next` address.
3. A session exists: the guard calls `is_owner()`. Only `true` lets the page show. Anything else signs that account out of the page (local session) and sends it to `login.html?reason=not_owner`. An error also goes to the login page (fails closed).
4. `login.html` shows "GitHub Access Connection". After sign-in the owner is sent to `next` if that address is on `builder.3c-public-library.org`; any other address, or none, goes to the builder. (Limited to this site on 23.12.2026.)
5. The guard shares its signed-in client as `window.sbAuthClient`; `supabaseAPI.js` sends the owner's token with every save, and the Worker asks `is_owner()` again for each owner route.

**Session name:** none of its own. The pages use the Supabase library's default session name. The newer 3C tools each have their own `storageKey`; this one does not. It runs on its own address (`builder.3c-public-library.org`), so it does not share a session with the GitHub Pages apps.

**Public pages:** `projects.html`, `viewer.html`, `flipbook.html` and `presentation-viewer.html` have no page-level guard. What they can read is decided by Supabase's rules on `pdf_projects` and by R2 being public.

## 7. Deploy

- **Worker:** push to `main`; GitHub Actions deploys when the listed files change (section 5).
- **Pages:** deploys the `public/` folder. The old SETUP.md says two things: that Cloudflare's own Git connection builds on every push to `main`, and that this connection is unreliable, so `npx wrangler pages deploy public --project-name=interactive-pdf` is used instead. **Which of the two is in use now was not checked.** The file `.deployment-trigger` in the root was once used to force a rebuild.
- After a deploy, hard-refresh the browser (Ctrl+Shift+R).
- **Live check:** open the builder address signed out (it should go to the sign-in page), sign in as the owner, open Projects, open the flipbook viewer with a known PDF.

## 8. Tests

| Check | Result |
|---|---|
| Deployed Worker against `worker.js` | Same routes, owner check and allowed addresses (read through Cloudflare, 23.12.2026) |
| Supabase | Table `pdf_projects` present, row-level security on, 5 policies; no Edge Functions (read-only query, 23.12.2026) |
| Script syntax | `worker.js`, `public/auth-guard.js`, `public/supabaseAPI.js` and the script of `login.html` parse without errors |
| Pages in a headless Chrome (23.12.2026, desktop 1280 px and phone 390 px, with stand-ins for Supabase, the Worker and R2): builder, Projects, sign-in, flipbook, presentation view, standard viewer | All load with no page errors. The only request leaving the site is the Cloudflare Stream player script. Libraries, icons, Tailwind styling and the font all come from `public/vendor` and `public/fonts`. Icons show; the 3C button images load from the builder address; the pdf.js worker loads from `vendor`; jQuery, turn.js, pdf.js and jsPDF are present on the pages that use them |
| Builder with a signed-in stand-in owner | Page shows; both pages of a sample project listed on Projects; the Projects card has Edit and no Delete |
| Sign-in `next` address | Another website and `javascript:` go to the builder; an address on the builder site is followed |
| Tailwind build | Every Tailwind class used in the HTML and in the JavaScript strings is in `vendor/tailwind.css` (checked by script) |
| Real sign-in as owner and as another account | Not tested |
| Saving, loading, generating a PDF, uploads, Export | Not tested |
| Look of the pages against the live site (the old pages used the Tailwind CDN script) | Not compared: the CDN is not reachable from here, so only the new pages were looked at |
| Pages deploy method, Supabase redirect list, Worker secrets | Not checked |

## 9. Open points

- `deleteProjectDB` in `public/supabaseAPI.js` is still in the file but nothing calls it any more (the Delete button on Projects was removed on 23.12.2026, Chef). To delete a project now, remove its row in Supabase and its file in R2.
- A malformed `next` address (for example broken percent-codes) is read as a path on the builder site, so it can land on a missing page there. It cannot leave the site.
- No session name of its own (section 6); the Workers and Logins register needs the login details of this app (section 6) in its login table.
- The repo root holds an older `auth-guard.js` and `login.html` (addresses at `anica-blip.github.io/interactive-PDF/…`, no owner check). They are not in `public/`, so the Pages build does not serve them. Left alone.
- `public/presentation-viewer.html` links `favicon1.png`, which is not in `public/`.
- The builder's "View Presentation" button uses the icon `fa-presentation`, which is not part of Font Awesome Free, so that button shows no icon (same before and after the self-hosting).
- On a phone, the header of Projects has a fixed height of 70 px and its two text lines spill below it. This is in the page itself, not new.
- The Cloudflare Stream player script (section 3) is the one outside script left. Removing it would need the Stream code taken out of the three viewers; Chef to decide.
- `wrangler.toml` comments tell the reader to set secrets `SUPABASE_URL`, `SUPABASE_SERVICE_KEY` and `CLOUDFLARE_STREAM_SUBDOMAIN`; the Worker code does not read them (section 5 lists what it reads). The workflow's job title still says "builder…/api/*", and its trigger list names two files (`worker-api.js`, `r2-storage.js`) that are not in the repo.
- `interactive-PDF-mainFINAL.zip` is in the repo root. Removing it is Chef's word only.
- `DOC/supabase-schema.sql` describes tables that do not exist live (section 4).

## 10. Change log

| Date | Change | By |
|---|---|---|
| 23.12.2026 | SETUP.md rewritten to section G. README brought to the full template: the owner-only login, the Worker, the real tables, the real file list (`DOC/supabase-schema.sql` is in `DOC/`, not the root), the "Last Updated" date corrected from 2 December 2025, and wrong statements removed (Save Draft is not browser storage and auto-save is switched off; the version number is raised by a button, not automatically; no `pdf-lib`) | Champ, on Chef's word (Chief's report 23.12) |
| 23.12.2026 | Everything self-hosted: libraries, icons, Tailwind and the sign-in font now come from `public/vendor` and `public/fonts` (section 3); 3C button images read from the builder address, not `anica-blip.github.io`; placeholder picture built in. Delete button, its dialog and its code removed from `projects.html`. Sign-in `next` limited to this site | Champ, on Chef's word |
| 5.1.2026 | Custom uploaded 3C buttons and emojis (types `3c-custom` and `3c-custom-decoration`) now show their images in the editor, the asset library and the flipbook viewer (`app.js`, `flipbook.js`). Carried over from the old SETUP.md | Earlier SETUP.md |
| 2.12.2025 | Elements drag freely in all directions; page spacing 10 px to 5 px; preview window overflow fixed; Worker and Pages deploys confirmed working. Carried over from the old SETUP.md and README | Earlier SETUP.md |
