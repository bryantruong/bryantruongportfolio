# bryan-truong.com

Personal portfolio for Bryan Truong. Plain HTML and CSS, no build step, hosted on GitHub Pages.

## Filling it in

- **Photos:** add up to nine images to `images/` named `photo-01.jpg` … `photo-09.jpg`, and update each `alt` text in `index.html`. Export the long edge at about 2000px so the page stays fast. Frames 01 and 06 are tall (portrait works best), 04 is wide.
- **Videos:** in `index.html`, put a YouTube video ID in each `data-youtube=""` (the part after `v=` in the link).
- **Links:** replace each `href="#"` marked `data-todo` with the real Spotify, Instagram, resume, GitHub and LinkedIn links. Put a resume PDF at the repo root and link it as `resume.pdf`.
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
