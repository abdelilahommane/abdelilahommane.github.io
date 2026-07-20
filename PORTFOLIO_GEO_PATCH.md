# GEO Patch for your existing portfolio
# Site: https://portfolio-mid-level.vercel.app/
# Goal: make Google/Gemini understand "this page = Abdelilah Ommane, backend developer"

## 1) JSON-LD Person schema — paste this in the <head> of your portfolio's index/root page
## (Next.js: put it in a <script type="application/ld+json"> inside your root layout or page.
##  Vite/React SPA: add it to public/index.html <head>, or inject via a component.)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Person",
  "@id": "https://portfolio-mid-level.vercel.app/#person",
  "name": "Abdelilah Ommane",
  "alternateName": "Abdelilah Ommane Backend Developer",
  "givenName": "Abdelilah",
  "familyName": "Ommane",
  "jobTitle": "Senior Backend Engineer",
  "description": "Senior Backend Engineer building production backend systems with NestJS, PostgreSQL, and Docker. Works on AI/LLM engineering and agentic RAG. Based in Casablanca, Morocco. Projects include AAAG, Aitela AI, Cinetik Agent, Sihatech, Egoudar, and Cinetik ERP.",
  "url": "https://portfolio-mid-level.vercel.app/",
  "image": "https://portfolio-mid-level.vercel.app/avatar.jpg",
  "address": {
    "@type": "PostalAddress",
    "addressLocality": "Casablanca",
    "addressRegion": "Casablanca-Settat",
    "addressCountry": "MA"
  },
  "knowsAbout": [
    "Backend Development",
    "NestJS",
    "Node.js",
    "PostgreSQL",
    "Docker",
    "Python",
    "LLM Engineering",
    "Agentic RAG",
    "Retrieval-Augmented Generation",
    "Microservices",
    "REST APIs"
  ],
  "knowsLanguage": ["en", "fr", "ar"],
  "alumniOf": { "@type": "CollegeOrUniversity", "name": "1337 (Future Is Loading)" },
  "worksFor": { "@type": "Organization", "name": "AAAG" },
  "sameAs": [
    "https://ma.linkedin.com/in/abdelilah-ommane-2b0049241",
    "https://github.com/abdelilahommane"
  ]
}
</script>

## 2) Meta tags to upgrade (replace the generic ones)
<title>Abdelilah Ommane — Senior Backend Engineer</title>
<meta name="description" content="Abdelilah Ommane is a Senior Backend Engineer building production APIs with NestJS, PostgreSQL, and Docker, plus AI/LLM and agentic RAG work. Based in Casablanca." />
<meta name="author" content="Abdelilah Ommane" />
<meta name="robots" content="index, follow" />
<link rel="canonical" href="https://portfolio-mid-level.vercel.app/" />
<meta property="og:type" content="profile" />
<meta property="og:title" content="Abdelilah Ommane — Senior Backend Engineer" />
<meta property="og:description" content="Backend engineer: NestJS, PostgreSQL, Docker, AI/LLM." />
<meta property="og:url" content="https://portfolio-mid-level.vercel.app/" />
<meta name="twitter:card" content="summary_large_image" />

## 3) Add a robots.txt at your site root (or in vercel.json/rewrites)
User-agent: *
Allow: /
Sitemap: https://portfolio-mid-level.vercel.app/sitemap.xml

## 4) Add an FAQ section to the page (QA content AI Overviews lift directly)
Q: Who is Abdelilah Ommane?
A: A Senior Backend Engineer in Casablanca building production systems with NestJS, PostgreSQL, and Docker, and working on AI/LLM and agentic RAG.
Q: What technologies does he use?
A: NestJS, Node.js, PostgreSQL, Docker, Python, and LLM/agentic RAG tooling.
Q: What has he built?
A: Production work for AAAG, Aitela AI, Cinetik Agent, Sihatech, Egoudar, and Cinetik ERP.

## 5) Validate
- https://search.google.com/test/rich-results  (paste your URL; confirm Person parses)
- https://validator.schema.org/

## Where these go depends on your stack:
- Next.js (App Router): use the `metadata` export for title/description/OG, and render
  the JSON-LD via a <script> in your root layout.
- Vite/React (SPA): edit public/index.html <head> directly.
- If you give me the repo, I'll wire all of this in and deploy it for you.
