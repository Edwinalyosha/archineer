# Archineer Uganda LLP — website

Marketing and portfolio site for Archineer Uganda LLP, a Kampala architecture and civil engineering firm.
Live at **https://archineerug.com**.

It is a plain static site: HTML pages, Tailwind CSS loaded from a CDN, and a little vanilla JavaScript
(`assets/js/site.js`). There is no build step. Open any `.html` file in a browser to preview it. Links to the home
page now use `/`, so they only work when the site is served (for example `python -m http.server` in this folder),
not when a file is opened by double-click.

Deployment (nginx in Docker behind Caddy on the VPS) is described step by step in [DEPLOY.md](DEPLOY.md).

## Pages

| Page | State |
|---|---|
| `index.html` | Home page: hero video, services, featured projects, gallery, contact |
| `about.html` | Built |
| `services.html` | Built |
| `projects.html` | Built: 6 projects with image grids |
| `contact.html` | Built: email and phone (tap-to-call), no form yet |
| `blog.html` | Blog listing, partly built |
| `building-in-the-dark.html` | The one published article |
| `blog-post.html` | Empty file, not linked or listed in the sitemap |

An Aurea chatbot widget (hosted at chatbot.aureonnbridge.com) is embedded on every page.

## Search (SEO), added 2026-11-30

These changes come from RANK's site audit:

- Every page has a search-focused title, a meta description, a canonical URL, Open Graph tags (share image in
  `assets/images/og/`), and structured data for the firm (`ProfessionalService`). The article also has `Article` data.
- `robots.txt` and `sitemap.xml` are at the site root. **When you add a page, add it to `sitemap.xml`.**
- Home has one URL (`/`). Caddy redirects `/index.html` to `/` and `www.archineerug.com` to `archineerug.com`
  (DEPLOY.md, Step 8).
- Phone numbers are tap-to-call links.

## What doesn't work yet

- Blog: card links are broken and the hamburger menu is missing on `blog.html`. The article's HTML is broken and
  its text stops partway through.
- Home page: an "Add Image" placeholder shows in the gallery, and the Instagram link goes nowhere.
- The mobile menu doesn't close when a link is tapped.
- "residencial" typo in some project descriptions.
- No contact form, no lightbox on project images.
- Not done yet: one page per service, a WhatsApp link, Google Search Console, Google Business Profile, and a speed
  check (the hero video is the likely cost).

The full list with details is in [memory/problems.md](memory/problems.md).

## What's next

1. On the server, run `git pull`, reload Caddy with the Step 8 Caddyfile, then run the checks in DEPLOY.md.
2. Phase 1 bug fixes, starting with the blog page.
3. Pages for each service, once the owner has supplied the facts. RANK's articles will feed the blog later.
