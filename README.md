# bryan-truong.com

Personal portfolio for Bryan Truong. Plain HTML and CSS, no build step, hosted on GitHub Pages.

## Filling it in

- **Photos:** the gallery uses ten curated photographs from `images/originals/`. Only optimized JPEGs in `images/portfolio/` are loaded by the page; the originals are left unchanged. Each `<figure>` in `index.html` lists its image variants in `srcset` and a descriptive `alt`. To replace a photo, export web-sized copies, then update its `src`, `srcset`, `width`, `height`, and `alt`. Keep the `sizes` value matched to its layout.
- **Photo viewer:** clicking (or pressing Enter on) any gallery photo opens its largest `srcset` version full screen in a `<dialog>`. Close it with the × button, Escape, or by clicking the dark area. New `.frame` figures get this automatically.
- **Photo layout:** desktop uses large landscape/portrait pairs and rows of two landscapes. The `feature` class spans eight columns, `portrait` spans four, and regular frames span six. Keep each row's spans totaling twelve. Mobile stacks photos in the same order, showing landscapes at 3:2 and portraits at 2:3. Desktop portraits have a slight centered crop. Landscape exports are capped at 1920px wide, portraits at 1280px, and smaller originals are never enlarged. The 640px variants keep mobile downloads small; exports have location/EXIF metadata removed.
- **Music:** the Spotify player is an iframe in `index.html` (change the ID in its `src` to switch artist or album). Piano videos live in the `film-track` list under it, in the same format as Film & video.
- **Videos:** in `index.html`, put a YouTube video ID in each `data-youtube=""` (the part after `v=` in the link).
- **Placeholders:** search `index.html` for "Add" and "replace" to find the remaining text to fill in.

## Hosting (GitHub Pages + Cloudflare domain)

1. Push this folder to a public repo (for example `bryan-truong.com`).
2. Repo **Settings → Pages**: source "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Buy `bryan-truong.com` in Cloudflare Registrar. In Cloudflare **DNS**, add:
   - `A` records for `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` for `www` → `<your-github-username>.github.io`
   - Set these to **DNS only** (grey cloud) until GitHub issues the certificate.
4. Back in **Settings → Pages**, confirm the custom domain reads `bryan-truong.com` (the `CNAME` file sets it) and tick **Enforce HTTPS** once it's available.
5. Optional: Cloudflare **Email Routing** can forward `hello@bryan-truong.com` to your personal inbox for free.
