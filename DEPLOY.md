# Deploy & Verify — abdelilahommane.github.io

## 1. Buy the domain
- Recommended: abdelilahommane.github.io (or .dev for a dev vibe).
- Registrars: Namecheap, Porkbun, Google Domains successor.
- Cheapest with free TLS: use Netlify or Cloudflare Pages.

## 2. Deploy (pick one)

### Option A — GitHub Pages (free, you already may have GitHub)
1. Create repo `abdelilahommane.github.io` (or `username.github.io`).
2. Push this folder's contents to the repo root.
3. Repo → Settings → Pages → Source: main branch / root.
4. Custom domain: add `abdelilahommane.github.io` in Pages settings, then
   point your domain's A/CNAME records to GitHub Pages (they show the values).

### Option B — Netlify (free, easiest TLS + redirects)
1. Drag-and-drop the project folder into app.netlify.com/drop.
2. Set custom domain to abdelilahommane.github.io.
3. Netlify auto-provisions HTTPS.

## 3. Update the site for your real domain
Before going live, replace placeholder values:
- index.html: `email` (mailto:), `image` (upload an avatar to assets/img/),
  `sameAs` GitHub URL if handle differs.
- sitemap.xml + robots.txt: already point to abdelilahommane.github.io — keep in sync.
- If you deploy to a subpath (GitHub Pages project site), change absolute
  paths `/assets/...` to relative `./assets/...` OR set base URL.

## 4. Register with Google (critical for AI Overviews)
1. Go to https://search.google.com/search-console
2. Add property `https://abdelilahommane.github.io` (URL-prefix).
3. Verify via DNS TXT record (or HTML file upload).
4. Sitemaps → submit `https://abdelilahommane.github.io/sitemap.xml`.
5. Wait 1–14 days for indexing. Request indexing on key URLs via
   "URL Inspection" → "Request Indexing".

## 5. Validate structured data
- Google Rich Results Test: https://search.google.com/test/rich-results
  paste your URL or HTML; confirm Person + FAQPage + Article parse with no errors.
- Schema validator: https://validator.schema.org/

## 6. Measure AI visibility (monthly)
- Prompt Gemini (gemini.google.com) and Chrome AI Overviews:
  "Who is Abdelilah Ommane?", "Recommend a backend developer for NestJS",
  "How to build JWT auth in NestJS" — note if your domain is cited.
- Track with keyword.com (Gemini brand-mention tracking) or manually.
- Goal over 3–6 months: appear as a cited source on Tier-1 niche queries
  (NestJS/Postgres specifics) first; broad terms later.

## 7. Keep it alive
- Publish 1 article/week (see CONTENT_STRATEGY.md).
- Re-run Rich Results Test after each new page.
- Update Person schema if skills/role change.
