# BrandBrahma: an agentic AI platform for building, branding, marketing and selling a business

**For sale: the complete BrandBrahma SaaS platform, its code, its AI engines, its brand and its content.**

BrandBrahma (brandbrahma.com) is one account where a founder, a small business or an agency can name a company,
design its brand, market it across search, social and paid ads, find customers, and buy or sell premium domains.
It is built as five AI "operating systems" that share one login, one credit wallet, one design system and one
marketing console.

> This document is a buyer-facing overview prepared from a full read of the private source repository
> (`Brand-Brahma/brandbrahma-platform`, branch `OS`, last commit 18 Dec 2026), its plans and release notes, and the
> owner's marketing assets. Figures marked **(measured)** come from the code's own test runs or logged live calls;
> figures marked **(estimate)** come from the internal planning documents. Nothing here is a revenue, traffic or user
> number: those are available to serious buyers under NDA.

---

## Contents

1. [At a glance](#1-at-a-glance)
2. [Who it serves](#2-who-it-serves)
3. [The five AI operating systems](#3-the-five-ai-operating-systems)
4. [Full product and agent inventory](#4-full-product-and-agent-inventory)
5. [Shared platform: accounts, wallet, console and design](#5-shared-platform-accounts-wallet-console-and-design)
6. [Monetization, pricing and unit economics](#6-monetization-pricing-and-unit-economics)
7. [Growth engines built in](#7-growth-engines-built-in)
8. [Technology and architecture](#8-technology-and-architecture)
9. [Integrations and third-party services](#9-integrations-and-third-party-services)
10. [Admin and back-office controls](#10-admin-and-back-office-controls)
11. [Security, privacy and compliance work](#11-security-privacy-and-compliance-work)
12. [Engineering quality and documentation](#12-engineering-quality-and-documentation)
13. [State of each piece (honest status)](#13-state-of-each-piece-honest-status)
14. [What the buyer gets](#14-what-the-buyer-gets)
15. [Roadmap a buyer can pick up](#15-roadmap-a-buyer-can-pick-up)
16. [Things to know before buying](#16-things-to-know-before-buying)
17. [Contact](#17-contact)

---

## 1. At a glance

| | |
|---|---|
| **Product** | Agentic AI SaaS: naming, brand identity, marketing, sales prospecting and a domain marketplace |
| **Live site** | brandbrahma.com (WordPress, behind Cloudflare) |
| **Operating systems** | Naming OS · Brand Identity OS · Marketing OS · Sales OS · Marketplace OS |
| **AI agents and tools** | 40+ customer-facing agents, studios and free tools (inventory in §4) |
| **Business model** | Credits (pay as you go) plus Pro and Max subscriptions, monthly or annual, in USD and INR |
| **Payments** | Razorpay (INR), PayPal (USD), PayGlocal (international cards), bank transfer and escrow for domain sales |
| **AI models** | Anthropic Claude (Opus, Sonnet, Haiku) first, Google Gemini as backup, plus OpenAI and Groq in places; Recraft for logos; ElevenLabs for voice; Gemini video for AI video ads |
| **Back end** | 24 live WordPress plugins + 4 serverless AI engines on AWS Lambda (S3, DynamoDB, EventBridge) |
| **Code size** | ≈ 450,000 lines in the live plugins + ≈ 76,000 lines in the AWS engines (PHP, JavaScript, CSS, Python), not counting older standalone copies or vendor libraries |
| **Tests** | 214 test harnesses (one per release step, run on a throwaway WordPress) + 468 engine unit tests |
| **Documentation** | ≈ 310 Markdown files: plans, release notes with rollback steps, platform review scripts |
| **Markets** | India first (INR pricing, GST, Indian trademark and company registries, Indian-language video captions) and global (USD); outbound email excludes the EU, UK and EEA by design |
| **Owner entity** | Raroy India Pvt Ltd |

**Why it is valuable**

- **Breadth that would take a team years to rebuild.** Five products that normally sell separately (a naming tool,
  a logo and brand studio, an SEO and social suite, an ad optimiser, a lead finder and a domain marketplace) already
  share one account, one wallet and one console.
- **Real data, not AI guesses.** Scores are computed in code from live sources (DataForSEO, Google PageSpeed, Google
  Places, Search Console, live social data, Google and Meta ad accounts, trademark and company registries, RDAP).
  The AI explains the numbers; it is not allowed to invent them.
- **Agentic, with a human in control.** Agents propose a plan with a price on every step, act only on what the
  customer approves, keep an undo for every change, and refund failed runs automatically.
- **Margin built into the code.** The owner's rule is at least a 150% margin (2.5× cost) on every paid job. Prices,
  spending caps per job and a live "Usage & margin" report are all part of the product (§6).
- **Founder-built, AI-assisted, heavily documented.** Every release has written notes, an upload order, a rollback
  version and a live check, so a new owner can operate it.

---

## 2. Who it serves

| Customer | What they use |
|---|---|
| **Founders and new businesses** | Name ideas with live domain and trademark checks, a logo and brand kit, a pitch deck, a landing page, launch videos |
| **Small and medium businesses** | Search visibility audits and fixes (SEO, AEO for answer engines, GEO for AI search), social media, content, local SEO, ads |
| **E-commerce and D2C brands** | Ad creatives and video ads, Ad Autopilot across Google, Bing and social platforms, competitor ad spy |
| **Agencies and freelancers** | Agency tier of the Ad Review Studio, client reports, Partner Outreach with 20% commission, white-label style teaser reports |
| **B2B companies** | Sales OS: an AI SDR that researches a market and finds verified decision makers |
| **Domain investors** | Marketplace OS: list, price, sell and transfer premium domains with AI listing agents and escrow |
| **Indian market specifically** | Sanskrit name generator, IP India and MCA checks, INR plans, Devanagari, Tamil, Telugu, Kannada and Bengali caption fonts |

---

## 3. The five AI operating systems

### 3.1 Naming OS
Find a name a business can actually own.
- **AI Naming OS chat agent** for startup, business and product names.
- **Domain Finder (Domain OS):** drafts 40 names across 8 naming techniques, drops generic ones, checks every domain
  live across 15 extensions and shows the 12 best that can be registered today.
- **Brand Check OS:** is the name safe? Live trademark records (IP India via WIPO, USPTO, EUIPO) and company
  registries (MCA India, UK Companies House) read by AI into one clearance report with a verdict, real conflicts,
  distinctiveness and classes.
- **Domain Appraiser:** AI valuation of a domain.
- **Sanskrit Name Generator:** startup and baby names, a distinctive India-first product.
- **Tagline Generator.**
- **My Names dashboard and Name Passport:** save names, check domains for all names at once (up to 40 names × 8
  extensions on the AWS naming engine), a domain watchlist re-checked on a schedule, and a downloadable **Brand Kit
  PDF** per name.

### 3.2 Brand Identity OS (Branding OS, Design Studio)
An AI design studio from logo to video. One studio page with a concierge that asks the right questions.
- **Logo Studio:** a multi-stage logo engine on AWS (strategy by Claude, symbol candidates by Recraft, automated
  cliché, texture and legibility gates, deterministic quality checks for contrast, fonts and palette, an AI art
  director that scores every concept, then the best 2 wordmarks and 2 symbols). Horizontal and stacked lockups, SVG and
  PNG. Free first logo; protected watermarked previews; six logo styles and a 3D add-on in progress.
- **Brand Kit:** palette, typography, guidelines, mockups and applications.
- **Social posts:** a week or a month of on-brand posts, ready to post or schedule through Marketing OS.
- **Ads:** static ad sets in every platform size, ad library, quick ads.
- **Landing page:** an AI-written and designed landing page.
- **Merch:** branded merchandise mockups and sets.
- **Video (the newest part):**
  - **Product demo:** a website address becomes a narrated, editable demo video (site capture in a real browser,
    storyboard by Claude, ElevenLabs voice, brand fonts and colours, FFmpeg render), in 16:9 and 9:16. About 3 minutes
    and ≈ $0.13 per video on AWS **(measured)**.
  - **Logo reveal** animated from the customer's logo (code, no AI cost).
  - **Motion ad** from a finished static ad.
  - **Festival Reel** for dated festivals and occasions.
  - **AI video ad** on Google's Gemini video model.
  - Captions in Indian languages and Arabic.
- **Brand profile and brands panel:** customers keep several brands; every OS reads the selected brand.

### 3.3 Marketing OS
Eleven former marketing plugins merged into one, run from a single **Marketing console**.
- **Search Visibility (SEO, AEO, GEO):** one-page and whole-site audits (25, 50 or 100 pages), competitor checks,
  copy-ready fixes, an agent that plans, applies and verifies fixes, live keyword and AI-answer checks (how a brand
  shows up in Google AI Overviews and ChatGPT answers).
- **Social Media Agent:** Social Presence Audit for 1 to 6 channels (Instagram, TikTok, LinkedIn, X, Facebook, YouTube),
  a Co-Pilot that reads live public data (top posts, best times, hashtag research, trending topics, competitor
  comparison, ad library, video insights), captions, hashtags and plans.
- **Content Marketing OS:** Content Gap Analyzer, content audit, hooks, a content agent and content orders (PDF and Word
  output), hybrid AI plus human option.
- **Paid ads (Ad Intelligence):**
  - **Ad Autopilot / Ad Studio:** researches a product, page or query, finds the ideal customer and angles, and writes
    complete ads with image and video creatives (made by the Brand Identity OS agents) for Google, Bing and social
    platforms including Snapchat and Quora.
  - **Ad Review Studio (Google Ads Campaign Review):** reads the last 30 days of a Google Ads account, works out wasted
    spend, budget-limited winners and over-priced campaigns in code, proposes fixes that run only on approval, with
    undo; Meta pause/enable fixes; a weekly **Ad Watchdog**; an **agency tier** with several accounts and client reports.
    Google Ads API Basic access is approved.
  - **Ad Grader, Creative Audit, Competitor Ad Spy** (Meta Ad Library), an ads chat agent connected to Google Ads.
  - Write clients for Google Ads, Meta, Microsoft (Bing) Ads; platform keys for LinkedIn and X.
- **Link & Mention Agent / Link Studio:** finds unlinked brand mentions and link opportunities (Page One Finder), runs
  link-building outreach campaigns through the shared bbSend email engine, reads Google Search Console.
- **Local SEO Audit:** Google Places, real local competitors, PageSpeed field data, NAP and schema checks, directory
  checks, a live AI-answer check; every score calculated in code.
- **Keyword & Competition Radar:** DataForSEO search volumes, difficulty, SERP rankings, clustering and a content brief.
- **Brand Voice & Content DNA Report, Viral Content Fingerprint, Viral Hook Generator, 30-Day Content Calendar**
  (with CSV and calendar export).
- **Marketing Health Score:** a free score across Search & AI, Social, Content and Ads, with a "what if I fix these"
  simulator, competitor comparison and weekly tracking. Works as a lead magnet.
- **Real posting and scheduling** to Facebook Pages, Instagram, Threads, LinkedIn Pages, X, Pinterest, Google Business
  Profile and YouTube (each switches on as its platform approval is granted; §13).
- **Autopilot:** plan → approve → run → report each month, with a monthly budget, minimum balance, approval emails,
  free monthly re-audits and website-ownership re-checks.
- **Assets store:** websites (verified by Search Console, a tag, a file or DNS), app listings and social accounts.

### 3.4 Sales OS (the AI SDR)
Paste any link to what you sell (website, page, app, extension, AI agent, listing or a plain description). The agent
researches the offer, proposes 3 to 5 buyer segments, finds matching companies (free) and verified decision makers
(paid lead packs of 25 or 100). Only verified personal business addresses count as leads; role inboxes are never sold;
a lead not found is refunded. CSV export, admin console, partner (commission) mode. About $1.27 of data cost per 25
leads in testing **(measured, test data)**.

### 3.5 Marketplace OS
An agentic premium-domain marketplace at /domains/.
- Own catalogue, AI **listing agents** that write each domain's sales page (single or bulk, up to 50 at once).
- **Buyer Concierge:** buyers ask in plain words ("a short .com for a fintech app under $2,000") and get a shortlist
  drawn only from real listings.
- **Brief Matcher:** a buyer posts a brief, agents score every listing for fit, and unmatched briefs trigger a
  Recruiter that pulls in new sellers.
- **Seller console and seller chat:** "why isn't my domain selling?" answered from the seller's own data, with
  proposals (price, feature, answer an offer) that wait for approval.
- **Offers, OTP checkout, Razorpay and bank transfer, escrow settlements, disputes, relisting, transfer agent and
  registrar verification** (Orchestrator plugin for the transaction lifecycle).
- Seller earnings and analytics inside Creator Hub.

---

## 4. Full product and agent inventory

Prices are the defaults in code, in credits (1 credit ≈ $1 pay as you go). All prices are editable in WP Admin.

| # | Agent or tool | OS | Free part | Paid part (default) |
|---|---|---|---|---|
| 1 | AI Naming OS chat agent | Naming | Name ideas | Credit-gated deeper runs |
| 2 | Domain Finder (Domain OS) | Naming | Name drafts + live checks | Credits |
| 3 | Brand Check OS (trademark + company clearance) | Naming | Preview | Full report in credits |
| 4 | Domain Appraiser | Naming | — | Credits |
| 5 | Sanskrit Name Generator (startup and baby names) | Naming | — | Credits |
| 6 | Tagline Generator | Naming | — | Credits |
| 7 | My Names, Name Passport, domain watchlist, Brand Kit PDF | Naming | Yes | — |
| 8 | Logo Studio | Identity | First logo free | Logo set 5 |
| 9 | Brand Kit | Identity | Preview | 12 |
| 10 | Social posts (week / month pack) | Identity | — | 5 / 10 |
| 11 | Ad sets and quick ads | Identity | — | 1–5 |
| 12 | Landing page | Identity | — | 5 |
| 13 | Merch | Identity | — | 1–3 |
| 14 | Product demo video | Identity | — | Credits, refunded if a video fails |
| 15 | Logo reveal video | Identity | — | Credits |
| 16 | Motion ad video | Identity | — | Credits |
| 17 | Festival Reel | Identity | — | Credits |
| 18 | AI video ad | Identity | — | Credits |
| 19 | Design Studio concierge | Identity | Yes | — |
| 20 | Marketing console (chat with every agent) | Marketing | 1 free answer, plan allowances | 0.25 per answer, 0.5 with live data |
| 21 | Search Visibility Audit (one page) | Marketing | Teaser | 3 |
| 22 | Whole-site audit (25 / 50 / 100 pages) | Marketing | — | 5 / 10 / 15 |
| 23 | Competitor check | Marketing | — | 3 |
| 24 | Search fix agent (plan, apply, verify) | Marketing | Copy-ready fixes free after unlock | Plan 3 + steps |
| 25 | Social Presence Audit (1 / 2–3 / 4+ channels) | Marketing | 1 free check a day | 5 / 8 / 10 |
| 26 | Social Co-Pilot (live data) | Marketing | Plan allowance | Per answer |
| 27 | Viral Content Fingerprint | Marketing | Preview | 3 |
| 28 | Viral Hook Generator | Marketing | First set free | 1 |
| 29 | 30-Day Content Calendar | Marketing | 7-day teaser | 5 |
| 30 | Brand Voice & Content DNA Report | Marketing | Free report | — |
| 31 | Content Gap Analyzer | Marketing | — | 5 |
| 32 | Content audit and content agent | Marketing | — | 3 + steps |
| 33 | Keyword & Competition Radar | Marketing | First run | Credits |
| 34 | Local SEO Audit | Marketing | Free once per 90 days | Full report |
| 35 | Ad Autopilot / Ad Studio | Marketing | Business summary, customer, angle titles | Complete ads and creatives |
| 36 | Ad Review Studio (Google Ads Campaign Review) + Ad Watchdog + agency tier | Marketing | Sample review | 5 per review; tiers |
| 37 | Ad Grader | Marketing | — | 2 |
| 38 | Creative Audit | Marketing | — | 3 |
| 39 | Competitor Ad Spy | Marketing | — | 3–5 |
| 40 | Link & Mention Agent / Link Studio, Page One Finder | Marketing | First look | Link Campaign (e.g. 8 for 25 contacts) |
| 41 | Marketing Health Score | Marketing | Score, pillars, top 3 fixes | Free account unlocks more |
| 42 | Autopilot (monthly plan → approve → run → report) | Marketing | — | Sum of steps; included for Max |
| 43 | Social posting and scheduling (8 platforms) | Marketing | — | 0.2 per account post |
| 44 | Sales OS research | Sales | 3 a month | — |
| 45 | Sales OS lead packs (25 / 100) | Sales | — | 15 / 50 |
| 46 | Marketplace listing agent, Buyer Concierge, Brief Matcher, seller chat | Marketplace | Free for buyers and sellers | Commission on sale only |
| 47 | Partner Outreach console (teaser reports + email) | Growth | 20 credits on approval | 1 per email sent |
| 48 | Brahma site chatbot + support desk | Platform | Yes | — |

**Additional standalone tools in the repository** (separate plugins; check which are switched on live): AI Brand Audit
OS (6-pillar brand health audit), AI Brand Strategy OS (6-stage brand identity pipeline), Brand Messaging OS (tone of
voice and on-brand copy), AI Pitch Deck Generator, AI Marketing Strategy Generator, AI Name Generator (multilingual).

---

## 5. Shared platform: accounts, wallet, console and design

- **Creator Hub** (the customer dashboard): one place for credits, plans, every AI tool, brands, names, domain listings,
  marketing, profile and social login. Hosted checkout that bypasses WooCommerce.
- **AI Authenticator (`bbGate`):** one sign-in and top-up layer used by every agent. An agent asks for "n credits"; the
  gate handles sign-up, login, top-up and return to the same page.
- **One wallet across every agent**, a central price registry, and an append-only usage ledger with real cost per job.
- **Marketing Conductor:** the orchestration layer: cross-product event ledger, feedback capture (thumbs and verified
  outcomes), Marketing Health Score, cross-sell nudges, briefings, the console router, hand-offs from free tools into
  the console (signed 72-hour links), and the GTM Prospector.
- **Studios:** Design Studio, Ad Studio, Link Studio and Ad Review Studio share one layout and one animated hero.
- **Design system plugin:** one source of truth for tokens, fonts (DM Serif Display, Plus Jakarta Sans, Inter) and
  theme defence against the WordPress theme and Elementor.
- **Site header and mega menus, walkthroughs and blog listing pages, landing page installer** (preview, install,
  byte-exact restore) for 20+ agent and OS landing pages, each with FAQ schema.
- **Brahma chatbot:** Gemini-powered assistant grounded in the site's own pages, knowledge base and live prices, with
  a full support desk (tickets, replies, assignment, AI-drafted answers, alerts).

---

## 6. Monetization, pricing and unit economics

### 6.1 Revenue streams
1. **Credit packs (pay as you go):** default packs 12 credits for $10, 31 for $25, 65 for $50; INR equivalents.
2. **Subscriptions:**

| Plan | Monthly | Annual | Credits included | Chat answers included |
|---|---|---|---|---|
| Free | — | — | 3 a month for deliverables | Small weekly allowance |
| **Pro** | $20 / ₹1,599 | $200 / ₹15,990 | 30 a month ($) / 25 (₹); 360 / 300 a year | 40 a month (10 a week) |
| **Max** | $60 / ₹4,799 | $600 / ₹47,990 | 108 a month ($) / 91 (₹); 1,296 / 1,092 a year | 120 a month (30 a week); Autopilot included; +45% on top-ups |

   Annual plans give 12 months of credits for the price of 10.
3. **Marketplace commission** on domain sales (no listing fees).
4. **Sales OS lead packs** (pay as you go only).
5. **Partner programme:** partners pay 1 credit per email sent; referred customers' payments drive commission
   (20% for the first 12 months).
6. **Upsells** built into every free tool: teaser → full report → agent → console → plan.

### 6.2 The margin rule
Every paid job must earn at least **2.5× what it costs** in AI and data (a 150% margin), after 18% GST and ≈ 3% payment
fees. From the internal margin report of Dec 2026 **(estimates from code, plus one measured page cost)**:

| Job | Price | Typical cost | Earned ÷ cost (₹ pay as you go) |
|---|---|---|---|
| Search Visibility full report | 3 cr | $0.20 | 12× |
| Whole-site audit, 50 pages | 10 cr | $0.29 | 29× |
| Competitor check | 3 cr | $0.06 | 41× |
| Social presence audit, 1 channel | 5 cr | $0.08 | 51× |
| Viral Content Fingerprint | 3 cr | $0.09 | 27× |
| Campaign review | 5 cr | $0.15 | 27× |
| Link Campaign, 25 contacts | 8 cr | $0.90 | 7× |
| Logo generation (engine cap $1.00) | 3–5 cr | $0.37–0.83 (measured) | ≥ 3× |
| Product demo video | — | ≈ $0.13 (measured) | — |

- Each job has a **hard spending cap** and is refunded if it hits the cap or fails.
- Plans used to the very limit still never lose money (worst case 1.9×); typical use is far higher.
- Live real-cost and margin view: WP Admin → Creator Hub → **Usage & margin**.
- Internal break-even estimate (Oct 2026 plan): ≈ 305 paying customers at ≈ $4,000 a month fixed costs **(estimate)**.

---

## 7. Growth engines built in

- **15+ free lead-magnet tools** (audits, scores, calendars, reports) that hand their result straight into the
  console's paid agent.
- **Marketing Health Score** with share links and weekly tracking emails.
- **GTM Prospector** (inside Marketing Conductor): finds businesses, audits them, writes the pitch, puts every email on a
  review board for approval, then sends from a warmed-up house mailbox within strict daily, weekly and monthly limits.
- **Partner Outreach v2:** partners generate real teaser reports from live agents, send them from their own Gmail,
  Microsoft 365 or SMTP mailbox (with automatic warm-up), and track commission. Agency recruitment mode.
- **Customer referrals:** 50 credits to each side on the friend's first payment, with anti-abuse rules.
- **bbSend:** shared sending engine with DNS pre-checks, hard limits, review-then-send sequences, reply tracking,
  unsubscribes and suppression.
- **SEO-ready landing pages** for every agent (Rank Math titles, FAQ schema, consistent design).
- **Video marketing assets** (see §14).

---

## 8. Technology and architecture

```
            Visitors / customers
                    │
             Cloudflare (CDN, cache)
                    │
     WordPress on a Linux server (PHP 7.4+, AI Paid Ad OS PHP 8.0)
     ├─ Creator Hub · AI Authenticator (bbGate) · Design system · Header
     ├─ Naming OS ─────────────────┐
     ├─ Brand Identity OS ─────────┤  HMAC-signed jobs (timestamp + SHA-256 signature,
     ├─ Marketing OS (11 modules) ─┤  5-minute window), async callbacks
     ├─ Sales OS · bbSend · Partner Outreach
     └─ Marketplace OS · Orchestrator · Brief Matcher
                                   │
              AWS (four separate engines, each with its own keys, bucket and role)
              ├─ bb-identity-engine  : logo engine, brand kits, video (Lambda + FFmpeg + headless Chrome)
              ├─ bb-marketing-engine : console answers, reports, Links, Sales OS research and leads
              ├─ bb-market-engine    : listing copy, buyer concierge, seller chat
              └─ bb-naming-engine    : domain sweeps, watchlists, Brand Kit PDFs
              (Lambda Function URLs, S3 with lifecycle rules, DynamoDB, EventBridge schedulers)
```

- **Why this split matters to a buyer:** WordPress gives a fast admin, content and SEO layer; heavy and long AI work
  runs on serverless AWS, so the site stays fast and costs scale with use. Each engine can be deployed or rolled back on
  its own.
- **Modular plugins:** Marketing OS and Naming OS each bundle their former standalone plugins as modules with the same
  pages, settings and tables, so nothing broke in the merge.
- **AI gateway with fallbacks:** one central model list (reports on Sonnet, chat on Haiku, heavy work on Opus),
  automatic fallback to Gemini or OpenAI when a provider is busy, structured JSON outputs with repair, cost recorded
  per call.
- **Cost guards everywhere:** per-job dollar caps, per-day site caps, per-user limits, low-balance alerts for providers,
  automatic refunds on provider failures.
- **Languages:** PHP, JavaScript, CSS, Python (engines), Node.js (headless capture), shell deploy scripts.

---

## 9. Integrations and third-party services

| Area | Services found in the code |
|---|---|
| **AI models** | Anthropic Claude (incl. web search tool), Google Gemini (text, image, video), OpenAI, Groq, Voyage AI (embeddings for the Brief Matcher), Recraft (logos, vectorize), ElevenLabs (voice), fal.ai (background removal and video upgrades) |
| **Search and SEO data** | DataForSEO (SERP, keywords, rendered pages, ChatGPT answers, Google Trends), Google PageSpeed Insights, Google Search Console, OpenPageRank, Jina reader, Firecrawl, ScraperAPI, SerpAPI, Google Places |
| **Social data and posting** | Meta Graph (Facebook, Instagram), Threads, LinkedIn, X, Pinterest, YouTube Data API, Google Business Profile, TikTok (data), ScrapeCreators, Apify, PhantomBuster, Meta Ad Library |
| **Advertising** | Google Ads API (Basic access approved), Meta Marketing API, Microsoft (Bing) Ads, LinkedIn and X ad keys; Snapchat, Quora, Reddit, TikTok in the creative and planning layer |
| **Sales and email** | Hunter (company discovery, decision makers, verification), Gmail and Google Workspace (OAuth), Microsoft 365 (OAuth), SMTP presets |
| **Naming and legal** | WIPO (IP India), USPTO, EUIPO / TMview, MCA India (via APIClub), UK Companies House, RDAP, WhoisXML, Spaceship, Namecheap |
| **Payments** | Razorpay, PayPal, PayGlocal (encrypted requests), Cashfree (code present), bank transfer, Frankfurter (currency rates) |
| **Infrastructure** | AWS Lambda, S3, DynamoDB, EventBridge Scheduler, Cloudflare, Google reCAPTCHA, social login |

Customers never see a supplier's name: reports say "Live data" and the AI is instructed not to reveal sources.

---

## 10. Admin and back-office controls

Everything a new owner needs is in WP Admin, without code:
- **Prices, packs, plans and allowances** (central price registry; per-agent prices), launch switches per tool
  (off / admins only / everyone), and rollback switches for every redesign.
- **Usage & margin** report with real cost per job and flags for low-margin tools.
- **Engine settings** per AWS engine: address, secret, test connection, cost caps.
- **Developer apps and platform connections** for ads and social posting, with "Approved access" switches.
- **Marketplace:** listings, offers, payments, escrow, disputes, transfers, concierge and seller chat switches.
- **Sales OS console, Partner payouts** (approval, commission, TDS-aware payouts), **GTM / Prospector** review board.
- **Chatbot knowledge base and support desk.**
- **Landing page installer** with preview and byte-exact restore.

---

## 11. Security, privacy and compliance work

- Secrets are kept out of the repository by rule (a separate secrets store; deploy scripts never print them). A scan of
  the current code for common key formats found only test placeholders.
- HMAC-signed traffic between WordPress and every AWS engine; OAuth tokens encrypted at rest; Gmail access limited to
  the send-only scope.
- Safe website fetching (blocks private, loopback and cloud-metadata addresses, checked on every redirect).
- Email compliance: postal address in signatures, unsubscribe and suppression lists, per-recipient caps, warm-up,
  EU/UK/EEA excluded from outbound, US and Canada blocked until a real postal address is set.
- Owner approval before any change to a customer's ad account, with an undo for each change.
- Legal pages released (Dec 2026); 18% GST handled in pricing.

---

## 12. Engineering quality and documentation

- **214 release test harnesses** that build a throwaway WordPress, fake every outside service and run route and browser
  checks (many releases list 100–280 checks each); **468 engine unit tests** with no network access.
- **Release notes for every version** with what changed, the upload order, rollback version and a short live check.
- **Plans with decision logs** for every product (Ad Studio, Link Studio, Ad Review Studio, Sales OS, video, naming,
  marketing engine, unified credits, GTM, health score, console redesign).
- **Platform review scripts** ready for Meta App Review, LinkedIn, Google verification and Pinterest.
- Versioned plugins (header version + constant bumped on every change), PHP lint and JS checks on every change.

---

## 13. State of each piece (honest status)

"Built" means coded and tested in the repository; "live" depends on the version uploaded to the server, which a buyer
should confirm in WP Admin → Plugins.

| Piece | Status |
|---|---|
| Creator Hub, wallet, plans, Razorpay and PayPal checkout | Built and in use |
| Naming OS (all modules, My Names, Brand Kit PDF) | Built; the unified plugin was built "admins first" and replaces the old naming plugins |
| Brand Identity OS: logo, brand kit, social, ads, landing page, merch | Built and in use (Identity OS 10.26.x) |
| Logo styles (six styles, 3D add-on) | Step A (protected previews) built; font library and styles next |
| Video: product demo, logo reveal, motion ad, festival reel, AI video ad | Built; product demo runs on AWS in ≈ 3 min; music library and UGC presenter ads not started |
| Marketing console and the 11 Marketing OS modules | Built (Marketing OS 1.42.x) |
| Ad Autopilot / Ad Studio with image and video creatives | Built (Dec 2026); performance loop and organic posting phases still planned |
| Ad Review Studio, Ad Watchdog, agency tier | Built (Marketing OS 1.39.0); Meta fixes switch on after Meta approval |
| Link Studio | Built; the owner reported it live and working (18 Dec 2026) |
| Marketing Health Score lead magnet | Built (Marketing OS 1.41.0) |
| Social posting to 8 platforms | Built; each platform shows "Coming soon" until its developer approval is granted (Meta, LinkedIn, Google, Pinterest, X) |
| Ad account connections | Keys saved and tested for Google, Meta, Microsoft, LinkedIn, X (Dec 2026); customer connections were being fixed |
| Autopilot (monthly agent) | Built; set to admins only by default |
| Sales OS | Built (plugin 0.7.x, engine 0.23.0); commission dashboard merge planned |
| Marketplace OS, concierge, seller chat, Brief Matcher | Built; some marketplace AI jobs (price suggestion, negotiation, trust & safety) not yet enabled |
| Partner Outreach, bbSend, GTM Prospector, referrals | Built; Google app approval for Gmail sending pending |
| PayGlocal international cards | Built; live access depends on the merchant account |
| Brahma chatbot and support desk | Built |

---

## 14. What the buyer gets

1. **The full source code:** 24 live WordPress plugins, 4 AWS engines, deploy scripts, test harnesses, older standalone
   plugin copies for reference.
2. **The live website and brand:** brandbrahma.com, the BrandBrahma name, logo, design system, landing pages and
   content (subject to the final sale agreement).
3. **Documentation:** ≈ 310 plans, release notes, handovers and review scripts, written in plain language.
4. **Marketing and pitch assets:**
   - Narrated demo videos and ad cuts (16:9, 1:1, 9:16) for nine tools: Search Visibility Audit, Social Presence
     Audit, Content Gap Analyzer, Ad Autopilot, Brand Identity OS, Logo Generator, AI Video Generator, AI Sales OS and
     Marketplace OS (Dec 2026).
   - Video pitch and trailer, YouTube upload pack with titles, descriptions and thumbnails.
   - Pitch decks (2023 to Dec 2026).
5. **Platform approvals and accounts** that can be transferred where the platform allows (e.g. the approved Google
   Ads API developer access), plus the AWS setup.
6. **Handover:** the founder can walk the buyer through operations (terms to agree).

---

## 15. Roadmap a buyer can pick up

- Ad Autopilot: performance loop (winners → new variants), organic posting, TikTok, LinkedIn, X, Reddit and Pinterest
  ads as API access is approved.
- Video: music library, art-director frame check, UGC presenter ads, merch in motion; more Lambda memory for
  1.5-minute demos.
- Logo styles: font library, six styles, 3D add-on.
- Marketplace AI: price suggestions, negotiation messages, matchmaking, trust and safety screening, transfer watch,
  weekly insights.
- Marketing console three-column redesign follow-ups; Search Console connection for every customer.
- Sales OS: commission dashboard merged with Partner Outreach; email sequences from Sales OS through bbSend.
- Connect Brand Identity OS creatives everywhere in Marketing OS (one ad pipeline).

---

## 16. Things to know before buying

- **Platform dependence:** social posting and some ad features need approvals from Meta, LinkedIn, Google, Pinterest and
  X; these are tied to the developer accounts and may need re-approval after a transfer.
- **AI and data costs** move with provider prices; the code records real cost per job and caps every job.
- **Operations:** the stack is WordPress plus AWS; a buyer needs someone comfortable with both (the docs are written so
  a non-developer can follow the upload and rollback steps).
- **Duplicated legacy plugins:** older standalone versions of the Marketing and Naming plugins remain in the repository
  for reference; the bundled Marketing OS and Naming OS are the current versions.
- **No metrics in this document:** revenue, users, traffic and costs are shared under NDA.

---

## 17. Contact

For acquisition, partnership or investment enquiries, contact the founder through
[brandbrahma.com](https://www.brandbrahma.com).

© Raroy India Pvt Ltd. All rights reserved.
