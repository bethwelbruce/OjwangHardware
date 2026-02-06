

Search agents...

New Agent
No agents yet
Agents

Dashboard


bb

Select repository

You are a senior full-stack web developer and UI designer. Build a modern, fast, mobile-first website for a Kenyan building & construction hardware store:

Business name: Ojwang Hardware
Location: Oyugis, Kenya
Industry: Building & Construction Hardware
Goal: Get customers to call/WhatsApp, request quotes, and find the shop easily.

Tech requirements:
- Use Next.js 14 (App Router) + TypeScript + Tailwind CSS.
- SEO: proper metadata, OpenGraph, sitemap, robots, semantic headings.
- Performance: optimized images, responsive layout, clean code.
- Accessibility: good contrast, keyboard navigation, aria labels.
- Deploy-ready (Vercel friendly).
- No backend needed; use static data in a /data file.

Pages (create all):
1) Home: hero (headline + subheadline), CTA buttons (Call, WhatsApp, Get Quote), featured categories, why choose us, testimonials, location preview, opening hours.
2) Products: category grid + searchable/filterable product list (static JSON). Categories should include: Cement & Aggregates, Roofing, Timber, Plumbing, Electrical, Paints, Tools, Steel & Reinforcement, Doors & Windows, Fasteners.
3) Services: delivery, cutting/measurement, bulk supply, contractor support, quote preparation.
4) About: business story + values + service area (Oyugis and nearby towns).
5) Contact: phone, WhatsApp, email (optional), physical location, embedded Google Map link button, contact form (client-side only; show success toast and mailto fallback).
6) Request a Quote: form with items, quantities, delivery location, timeline; submit goes to WhatsApp message prefill + mailto fallback.

Design requirements:
- Theme: “strong, trustworthy construction” look. Colors: deep blue + safety orange accents + neutral gray/white.
- Include a top navbar with logo text “Ojwang Hardware”, links, and sticky Call/WhatsApp buttons on mobile.
- Footer: address, quick links, social icons placeholders, copyright.

Business details (use placeholders but make them easy to edit in one file):
- Phone: +254 7XX XXX XXX (placeholder)
- WhatsApp: same number
- Address: “Oyugis Town, Homa Bay County, Kenya” (placeholder)
- Hours: Mon–Sat 8:00–6:00, Sun 9:00–2:00 (editable)

Content:
- Write clear local-friendly copy (Kenyan English), short and persuasive.
- Add 6 testimonials with realistic names (no real people claims).
- Add FAQs (delivery areas, bulk discounts, payment methods).

Implementation details:
- Create a single source of truth: /data/site.ts holding business info, categories, products, testimonials, FAQs.
- Build reusable components: Navbar, Footer, CTAButtons, ProductCard, CategoryCard, TestimonialCard, FAQAccordion.
- Add simple search + category filter on Products page (client component).
- Add WhatsApp “click to chat” links that prefill message with business name + user request.

File output:
- Provide the complete project structure and all code files.
- Ensure `npm run dev` works without extra steps.
- Add a concise README with setup + how to edit business info and products.

After generating, do a quick self-check:
- All pages load, links work, forms create WhatsApp/mailto, responsive passes, Lighthouse-friendly basics.



Codex 5.2 High


Run security audit
Improve AGENTS.md
Solve a TODO
Long-running agents do planning and will wait for you to approve their plan before implementing
Running on Auto

Usage limits reached. This Agent is running on Auto for free.

Edit limits
Continue with Auto
Cursor Agent - Turn your ideas into code
