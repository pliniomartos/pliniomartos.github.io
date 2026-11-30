# Front Of House downloads

This folder holds the public Windows builds of Front Of House, served from
`https://pliniomartos.dev/downloads/front-of-house/`.

## TODO: add the builds and enable the buttons

1. When the builds are ready, put them in this folder with these exact filenames:
   - `FrontOfHouse-0.1.0-win64.exe` (installer)
   - `FrontOfHouse-0.1.0-win64.zip` (portable ZIP, ~3 MB)
2. In `projects/front-of-house/index.html`, enable both buttons in the `#download` section:
   - add `href="../../downloads/front-of-house/FrontOfHouse-0.1.0-win64.exe"` (and the `.zip` equivalent) plus `download`;
   - remove `is-disabled`, `aria-disabled="true"`, `role="link"` and `tabindex="-1"`;
   - replace the "Coming soon" labels (e.g. "Download installer" / "Download ZIP").
3. Update the "Windows download coming soon" text on the Front Of House cards in `index.html` and `projects/index.html`.

## Hosting

- Files are served as static assets from this repository.
- If they grow too large for the repository, move them to Cloudflare R2 and point the buttons there.
- Do **not** publish them as GitHub Releases.
- Do not commit placeholder or fake binaries.
