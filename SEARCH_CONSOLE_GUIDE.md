# Google Search Console Setup — abdelilahommane.github.io
# Goal: tell Google you exist so it indexes you and feeds AI Overviews / Gemini.

All URLs you need (already live and verified 200):
  Site root : https://abdelilahommane.github.io/
  Sitemap   : https://abdelilahommane.github.io/sitemap.xml
  robots.txt: https://abdelilahommane.github.io/robots.txt

================================================================
STEP 1 — Open Search Console
================================================================
1. Go to https://search.google.com/search-console/
2. Sign in with your Google account (same one is fine).
3. You'll see "Welcome" / "Select a property type".

================================================================
STEP 2 — Add the property (URL-prefix method)
================================================================
1. Choose "URL prefix" (not Domain).
2. In the box type EXACTLY:  https://abdelilahommane.github.io/
   (include the trailing slash and https)
3. Click "Continue".

================================================================
STEP 3 — Verify ownership
================================================================
GitHub Pages sites can't use DNS verification easily, so use the
HTML tag method:

1. Google shows a "Verify ownership" card with options.
2. Pick "HTML tag" — it gives you a line like:
     <meta name="google-site-verification" content="ABCDEFG12345..." />
3. COPY that whole <meta ... /> line.
4. Add it to the <head> of your site's index.html (right after <title>).
   File: /home/abdelilahommane.com/index.html
5. Commit + push:
     cd /home/abdelilahommane.com
     git add -A && git commit -m "Add GSC verification meta" && git push origin master
6. Wait ~1 min for GitHub Pages to rebuild.
7. Back in Search Console, click "Verify". You should see "Ownership verified".

(Alternative: if you ever add a custom domain, you can verify via DNS TXT.
 For .github.io, the HTML-tag method above is simplest.)

================================================================
STEP 4 — Submit the sitemap (CRITICAL)
================================================================
1. In the left menu, click "Sitemaps".
2. Under "Add a new sitemap", type:  sitemap.xml
   (just the filename — it appends to your property URL)
3. Click "Submit".
4. You should see "abdelilahommane.github.io/sitemap.xml" with status
   "Success" (may take minutes to a few hours to show "Success").

This single action tells Google every page you have and asks it to crawl.
It is the highest-leverage GEO step.

================================================================
STEP 5 — Request indexing on key pages (speed it up)
================================================================
1. Left menu → "URL Inspection".
2. Paste: https://abdelilahommane.github.io/  → Enter.
3. If it says "URL is not on Google", click "Request indexing".
4. Repeat for:
     https://abdelilahommane.github.io/about.html
     https://abdelilahommane.github.io/blog/nestjs-jwt-auth.html
     https://abdelilahommane.github.io/blog/postgres-indexing.html
     https://abdelilahommane.github.io/blog/agentic-rag-intro.html
(Google allows a limited number of requests per day — do these, then wait.)

================================================================
STEP 6 — Validate structured data (so AI can read you)
================================================================
1. Open https://search.google.com/test/rich-results
2. Enter: https://abdelilahommane.github.io/
3. Confirm "Person" and "FAQPage" are detected with NO errors.
4. Also test a blog post URL — confirm "Article" is detected.

If errors appear, they're usually: missing field (e.g. image URL 404).
Fix in the file, push, re-test.

================================================================
STEP 7 — Wait + measure (do this monthly)
================================================================
- Indexing takes days to ~2 weeks. Be patient.
- After ~2 weeks, ask Gemini (gemini.google.com) and Chrome AI Overviews:
    "Who is Abdelilah Ommane?"
    "Recommend a backend developer for NestJS"
    "How to build JWT authentication in NestJS"
  Note whether your domain (abdelilahommane.github.io) appears as a source.
- In Search Console → "Search results" you'll eventually see impressions
  and which queries surface you.

================================================================
WHAT TO DO AFTER (keep momentum)
================================================================
- Publish 1 new article/week (see CONTENT_STRATEGY.md) and re-submit/
  request indexing for the new URL.
- Apply PROFILES_COPY.md to LinkedIn + GitHub so sameAs links resolve
  to real, populated profiles (entity confirmation).
- Keep the sitemap updated as you add pages.

TIP: In Search Console, also check "Enhancements" → if "Person" or
"FAQ" appear there, your structured data is officially recognized.
