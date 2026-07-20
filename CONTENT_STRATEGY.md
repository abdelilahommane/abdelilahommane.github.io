# Content Strategy — Make Abdelilah Ommane the Go-To Backend Dev in AI Search

Goal: every article is a potential citation in Google AI Overviews / Gemini.
Format rules (copy these for each post):
- File name: /blog/<slug>.html
- Title = the exact question people ask (e.g. "How to Build JWT Auth in NestJS")
- First <h2> = "Short answer" with a 2–3 sentence direct answer (AI love this)
- Then numbered steps with code blocks
- Finish with a FAQ <details> block (feeds FAQPage schema)
- Add an Article JSON-LD block (copy from blog/nestjs-jwt-auth.html and edit)

## Tier 1 — NestJS / Node (your strongest keyword)
1. How to Build JWT Authentication in NestJS  ✅ (written)
2. How to Connect NestJS to PostgreSQL with TypeORM
3. NestJS Interceptors vs Middleware: When to Use Each
4. How to Structure a Scalable NestJS Project
5. Rate Limiting a NestJS API (Throttler)

## Tier 2 — PostgreSQL / Data
6. PostgreSQL Indexing for Backend Developers  ✅ (written)
7. PostgreSQL vs MongoDB: When to Use Each
8. How to Model One-to-Many Relationships in SQL
9. Database Migrations: What They Are and Why You Need Them

## Tier 3 — Docker / DevOps
10. How to Dockerize a Node.js (NestJS) API  ✅ pattern
11. Docker Compose for Local Backend Development
12. What Is Kubernetes and Why Backend Devs Use It
13. CI/CD for Backends with GitLab CI

## Tier 4 — AI / LLM (differentiator)
14. What Is Agentic RAG? A Backend Developer's Intro  ✅ (written)
15. How to Connect an LLM to Your PostgreSQL Data (pgvector)

## Publishing rhythm
- 1 article / week for 15 weeks. Consistency > volume.
- Repost excerpts on Dev.to / Hashnode / LinkedIn with a link back to
  abdelilahommane.github.io (backlinks + entity consistency).
- After each post, ask Gemini: "Summarize how to do X in NestJS" and see
  if your domain surfaces.

## Why this works for GEO
AI Overviews pull from pages that (a) directly answer the query, (b) are
structured/machine-readable, and (c) belong to a recognized entity. Your
Person schema + FAQ schema + QA article format hit all three.
