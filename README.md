# pliniomartos.dev — Portfolio

Personal portfolio for **Plinio Hernandez Martos** (BEng Software Engineering student, Edinburgh).
Static HTML, CSS and vanilla JavaScript — no build step, no bundler, no external JS dependencies.

## Structure

- `index.html` — Homepage (Hero, About, Featured projects, Education, Technical skills, Experience, Contact)
- `projects/index.html` — Projects index, served as `/projects/` (all project cards, Front Of House first)
- `projects/front-of-house/index.html` — BEng Games Engineering game page, served as `/projects/front-of-house/` (screenshots, trailer slot, download section, requirements, controls, credits)
- `projects/sustain-energy.html` — HND Graded Unit project page
- `projects/ec-cinema.html` — HNC final project page (repo is private; code available on request)
- `projects/bus-network.html` — BEng desktop route-planner project page
- `projects/ai-ml-modules.html` — BEng Python AI / ML coursework page
- `404.html` — Custom not-found page for GitHub Pages
- `downloads/front-of-house/` — Static home for the Front Of House Windows builds (currently empty; see its `README.md`)
- `css/styles.css` — Light/dark theme tokens, layout, components and responsive styles
- `js/main.js` — Accessible mobile navigation, optional light/dark theme toggle, footer year and optional trailer embeds (`.video-frame`)
- `assets/Plinio_Hernandez_Martos_CV.pdf` — Downloadable CV
- `assets/favicon.svg` — Site icon
- `assets/screenshots/` — Project screenshots (Front Of House, EC Cinema and Sustain Energy are live; others still use placeholders)
- `CNAME` — Custom domain (`pliniomartos.dev`)
- `robots.txt` & `sitemap.xml` — Search engine directives for `https://pliniomartos.dev`

## Local preview

Serve the site root locally (the Projects index and Front Of House page use directory URLs such as `projects/` and `projects/front-of-house/`, which only resolve to `index.html` through a web server):

```bash
python3 -m http.server 8080
# then visit http://localhost:8080
```

## Front Of House downloads and trailer

- **Downloads (TODO):** when `FrontOfHouse-0.1.0-win64.exe` and `FrontOfHouse-0.1.0-win64.zip` are ready, put them in `downloads/front-of-house/` with exactly those filenames, then enable the two buttons in the `#download` section of `projects/front-of-house/index.html` (add `href` + `download`; remove `is-disabled`, `aria-disabled`, `role="link"`, `tabindex="-1"` and the "Coming soon" labels). Also update the "Windows download coming soon" text on the Front Of House cards. Full steps in `downloads/front-of-house/README.md`.
- **Hosting:** the builds are served as static files from this repository, or from Cloudflare R2 if they grow too large. They are never published as GitHub Releases.
- **Trailer:** set `data-youtube-id` (11-character YouTube ID) or `data-video-src` (path to an MP4) on the `.video-frame` element on the Front Of House page and `js/main.js` swaps the placeholder for the player. Paste-in `<iframe>` and `<video>` snippets are in an HTML comment next to it.
- **System requirements (TODO):** add minimum RAM, disk and GPU only after they have been checked on a named test machine.

## Replacing screenshot placeholders

EC Cinema uses real screenshots from the `cinema-hnc` repository (now private). Sustain Energy uses screenshots from the HND Graded Unit assessment folder (hero plus a small gallery). The remaining project cards still use styled `.shot` window placeholders. When you are ready to add the others:

1. Save screenshots (suggested ~1600px wide PNG/WebP) under `assets/screenshots/` using these exact filenames:
   - `assets/screenshots/bus-network.png` (or `.webp`)
   - `assets/screenshots/ai-ml-modules.png` (or `.webp`)
2. On `index.html`, replace the `<div class="shot ...">...</div>` inside each `.project-card` with:

   ```html
   <img class="shot-img"
        src="assets/screenshots/ec-cinema.png"
        alt="EC Cinema booking interface showing film listings and checkout"
        width="1600" height="1000"
        loading="lazy">
   ```

3. On each `projects/*.html` page, replace the `<div class="shot shot--lg ...">...</div>` inside `.detail-shot` with:

   ```html
   <img class="shot-img shot-img--lg"
        src="../assets/screenshots/ec-cinema.png"
        alt="EC Cinema booking interface showing film listings and checkout"
        width="1600" height="900">
   ```

## Deploy on GitHub Pages (with Cloudflare DNS)

1. Create a public GitHub repository — preferably a user site repo named `pliniomartos.github.io` (or a project repo; relative paths are used throughout so both work).
2. Push the contents of this folder to the `main` branch so `index.html` sits at the repository root (not inside a nested `portfolio/` folder).
3. In the GitHub repository go to **Settings → Pages**:
   - Source: **Deploy from a branch**
   - Branch: `main`, folder: `/ (root)`
   - Custom domain: `pliniomartos.dev` (matches the existing `CNAME` file)
4. In **Cloudflare DNS** for `pliniomartos.dev`, configure the required records as **DNS-only (grey cloud)** — do **not** proxy them through Cloudflare (orange cloud interferes with GitHub Pages TLS verification):

   | Type | Name | Target / IPv4 | Proxy status |
   |------|------|---------------|--------------|
   | `A` | `@` | `185.199.108.153` | DNS-only (grey cloud) |
   | `A` | `@` | `185.199.109.153` | DNS-only (grey cloud) |
   | `A` | `@` | `185.199.110.153` | DNS-only (grey cloud) |
   | `A` | `@` | `185.199.111.153` | DNS-only (grey cloud) |
   | `CNAME` | `www` | `pliniomartos.github.io` | DNS-only (grey cloud) |

   *(Optional IPv6 `AAAA` records for `@`: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`, also DNS-only.)*

5. Once DNS has propagated and GitHub issues the TLS certificate, tick **Enforce HTTPS** in **Settings → Pages**.

## Updating the CV download

Replace `assets/Plinio_Hernandez_Martos_CV.pdf` using the exact same filename so all download links remain valid.

## Privacy notes

- No phone number is included anywhere on the site.
- No project repository is linked publicly; all coursework repos (including `cinema-hnc`) are private and offered on request. The `https://github.com/pliniomartos` profile link stays in the footer and contact section.
- Front Of House source is private: never link, name or mention its repository, and do not offer it "on request". Only the Windows build will be published.
- Sustain Energy, Bus Network App and AI / ML modules remain private and state **Code available on request**.
