# Willay Haider — Outbound Sales Systems & Senior BDR Portfolio

Official web application and portfolio for **[Willay Haider](https://willayhaider.pro)** — Senior Business Development Representative (BDR), Outbound Sales Strategist, and B2B Pipeline Partner helping founders across the US, UK, Canada, Australia, and Europe turn cold outreach into qualified, sales-ready meetings.

> **"You Show Up to Close. I Handle Everything Else."**

---

## About the Site

This repository powers `willayhaider.pro`, a high-converting portfolio and lead-generation platform built to showcase verified outbound revenue outcomes, case studies, service packages, and B2B sales insights.

### Highlighted Track Record (Featured on the Site)
- **$2.5M+** in closed client revenue
- **57,500+** outbound calls dialed
- **72%** average meeting show-up rate
- Proven case studies across **B2B SaaS** (*Million Dials Pvt Ltd.*), **Industrial & Healthcare Procurement** (*Vizocom ICT LLC*), **Legal SEO Outbound** (*OMC Group LLC*), and **Freight Logistics** (*Autolift Transport / Nexus LTD*)

### Core Services Covered
- **Cold Calling & Outbound Prospecting** — High-volume decision-maker outreach across US & global markets
- **Appointment Setting & Demo Booking** — Pre-qualified discovery calls booked directly onto AE calendars
- **Lead Generation & Pipeline Building** — Verified ICP list building with direct dials and high email deliverability
- **CRM Setup & RevOps Management** — Automated stages, lead routing, and reporting in HubSpot and Salesforce
- **Custom Web & App Development** — Conversion-focused marketing sites, portals, and internal tools

---

## Pages & Features

- **`/`** — Full portfolio landing page with animated KPI counters, client trust bar, services grid, verified certifications, risk-free trial offer, outbound tool stack (HubSpot, Apollo.io, VICIdial, RingCentral), case studies, pricing tiers, client reviews, and FAQs
- **`/about`** — Background, outbound philosophy, and B2B growth approach
- **`/hire-in-house`** — Dedicated in-house BDR & team engagement details
- **`/blog` & `/blog/$slug`** — Deep-dive B2B sales, cold calling, and AI vs. Human SDR guides
- **`/gallery`** — Media and visual showcase
- **`/contact`** — Direct inquiry and consultation page
- **`/sitemap`**, **`/privacy-policy`**, **`/terms-and-conditions`** — Navigation, compliance, and SEO support
- **Lead Capture & Contact Forms** — Powered by `react-hook-form`, `zod` validation, and `@emailjs/browser`
- **Automated Sitemap Generation** — `scripts/generate-sitemap.mjs` builds `public/sitemap.xml` automatically before every production build

---

## Tech Stack

- **Framework:** [TanStack Start](https://tanstack.com/start) & [TanStack Router](https://tanstack.com/router) (file-based routing)
- **UI & Styling:** React 19, TypeScript, Tailwind CSS v4, Radix UI primitives, Lucide icons
- **Build & Tooling:** Vite 8, ESLint, Prettier, Nitro
- **Forms & Data:** React Hook Form, Zod, TanStack Query, EmailJS, Recharts
- **Hosting:** Vercel (`vercel.json` configured with `npm run build` and `.output/public`)

---

## Local Development

```bash
# Install dependencies
npm install

# Start the development server
npm run dev

# Generate sitemap and build for production
npm run build

# Preview production build
npm run preview

# Lint & format
npm run lint
npm run format
```

---

## Deployment & Workflow Notes

- **Vercel:** Configured via `vercel.json` (`framework: "vite"`, `buildCommand: "npm run build"`, `outputDirectory: ".output/public"`). Pushing to `main` automatically triggers a Vercel deployment once the GitHub repo is linked in Vercel.
- **Lovable Sync:** This repository is connected to Lovable (`AGENTS.md`). Push normal forward commits to `main` and avoid rewriting published Git history.
