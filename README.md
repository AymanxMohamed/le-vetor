# LE VETOR — Partner Proposal

## E-Commerce Store Build: Full Analysis & Investment Plan

**Prepared by**: Ayman Kheireldeen, LE VETOR Co-Founder  
**Date**: April 2026  
**For**: LE VETOR Partners  
**Subject**: Building LE VETOR's official online store

---

## 1. Overview

I put together this document to share everything I've researched and analyzed about building LE VETOR's official e-commerce store. The analysis is based on a full technical study of **levaiandloris.com** — one of Egypt's most successful streetwear and cap brands on Shopify — covering their platform, technology stack, design system, features, payment setup, and operational costs across 18 detailed documents.

The goal was to understand exactly what it takes to build a store at that level, so we can make informed decisions together about technology, costs, and how to move forward.

---

## 2. Platform & Technology

### What I Analyzed

I studied levaiandloris.com in full technical depth — their platform, theme, backend infrastructure, payment gateway, apps, checkout, filtering system, customer accounts, and every feature on the site.

### Platform: Shopify

| Platform | Why it makes sense |
|----------|--------------------|
| **Shopify** | The world's leading e-commerce SaaS platform. Powers levaiandloris.com and millions of other stores globally. No servers to manage, no custom backend to build. Faster to launch and easier to scale. |

**Theme**: **Impact by Maestrooo** — the exact same theme levaiandloris.com uses. One of the most complete and polished Shopify themes available. Designed specifically for fashion and lifestyle brands.

| Property | Value |
|----------|-------|
| Platform | Shopify (Basic plan) |
| Theme | Impact by Maestrooo v6.x |
| Hosting | 100% managed by Shopify (no server needed) |
| CDN | Shopify's global CDN — fast in Egypt and worldwide |
| SSL | Included automatically |
| Uptime | 99.99% guaranteed by Shopify |

---

## 3. What the Store Will Include

Based on my full analysis of levaiandloris.com, here is exactly what LE VETOR's store will have:

### 3.1 — Storefront & Homepage

- Full homepage with announcement bar, sticky navigation, hero slideshow, featured collections, editorial media grid, "Shop the Look" section, product highlights, scrolling text marquee, reviews carousel, and Instagram feed
- Predictive search (live results as you type)
- Mega menu with category dropdowns
- Mobile-responsive design (all features work on phone)

### 3.2 — Products & Collections

- Unlimited products with multiple images, variants (colors/sizes), and pricing
- Smart collections that auto-sort by tag, type, or sale status
- Sale badges and "Sold Out" badges auto-applied
- Secondary image swap on hover
- Quick-add-to-cart from collection pages (no need to open product page)
- Recently Viewed products on each product page
- Product image lightbox with zoom

### 3.3 — Cart & Checkout

- Slide-out cart drawer (no page reload)
- **Volume discount tiers** (e.g., buy 2 = LE X off, buy 3 = LE Y off) with live progress bar
- Cross-sell carousel in cart ("Trending this month")
- Discount/promo code field
- Order note field
- One-page checkout (Shopify's latest checkout)
- WhatsApp number field at checkout (custom)

### 3.4 — Customer Accounts

- Customer login and registration (email OTP — no password needed)
- "Sign in with Shop" (one-click login for repeat Shopify customers)
- Order history, order tracking, re-order capability
- Profile management and saved addresses

### 3.5 — Reviews & Trust

- Product star ratings visible on collection and product pages
- Review submission with photos and videos
- AI-generated review summaries per product
- Verified purchase badge
- Q&A section on products
- Judge.me trust medals in footer

### 3.6 — Wishlist

- Heart icon on every product card and product page
- Saved wishlist page
- "Add All to Cart" from wishlist
- Wishlist count badge in header

### 3.7 — Instagram Integration

- Live Instagram feed embedded on homepage
- Clickable posts open full image with likes/comments
- Direct link to brand Instagram account

### 3.8 — Customer Support

- Shopify Inbox live chat (with mobile app for the team)
- FAQ page
- Contact form
- WhatsApp (via checkout field and optional direct link)

### 3.9 — SEO & Marketing

- Auto-generated sitemap
- Meta titles and descriptions for all pages
- Open Graph tags (Facebook/social sharing previews)
- JSON-LD structured data (Google product rich results)
- Canonical URLs
- Google Analytics integration

### 3.10 — Filtering & Search

- Collection filter sidebar: by Category, Color, Price range, In-stock only
- URL-based filters (shareable filtered links)
- Sort by: Best selling, Price, Newest, Featured

---

## 4. Payment Solutions — Egypt Market

This is one of the most critical parts of the store. I identified the full payment infrastructure used by levaiandloris.com and what we need to replicate and build on.

### 4.1 — The Core Problem

Shopify's built-in payment processor (**Shopify Payments**) is **not available in Egypt**. This means we need a licensed Egyptian payment gateway.

**The solution: Paymob (Accept)** — Egypt's #1 payment gateway, used by levaiandloris.com and thousands of Egyptian merchants.

### 4.2 — Why Paymob

One integration covers **all Egyptian payment methods**. No need to sign up with multiple providers.

| Property | Value |
|----------|-------|
| Official Shopify App | ✅ Available |
| PCI DSS Certified | ✅ Level 1 |
| Settlement currency | EGP |
| All payment methods | ✅ Single integration covers everything |

### 4.3 — All Payment Methods the Store Will Accept

| Payment Method | Provider | Customer Experience | Why It Matters |
|---------------|---------|---------------------|---------------|
| **Visa / Mastercard / Meeza** | Paymob | Standard card form | Baseline — covers all card users |
| **Instapay** | Paymob | Customer scans QR in their bank app | Egypt's national instant payment network — growing fast, lower fees |
| **Apple Pay** | Paymob | One Face ID tap on iPhone | Fastest checkout for iPhone users — no typing |
| **Google Pay** | Paymob | One fingerprint tap on Android | Same as Apple Pay for Android users |
| **Fawry** | Paymob | Customer pays at any Fawry outlet | Unlocks unbanked/cash-preference customers (300,000+ Fawry points in Egypt) |
| **ValU** | Paymob | Pay in installments (3–24 months) | Buy Now Pay Later — increases orders for higher-priced items |
| **Vodafone Cash / Orange Money** | Paymob | Customer pays from mobile wallet app | Covers telecom wallet users |
| **Cash on Delivery** | Shopify (manual) | Customer pays at the door | Critical trust signal for first-time buyers in Egypt |

### 4.4 — Suggested Rollout Order

All methods don't need to be live on Day 1. The store can launch with the essentials and add the rest within the first 2–3 weeks:

| Phase | Methods | Timeline |
|-------|---------|---------|
| **Launch Day** | Cards, Instapay, Cash on Delivery | Day 1 |
| **Week 2** | Apple Pay, Google Pay | After domain verification |
| **Week 3** | Fawry, ValU, Vodafone Cash | After Paymob activation |

---

## 5. Investment Summary

All costs are in USD. There are two types of costs: **running costs** (paid monthly) and **setup costs** (paid once).

### 5.1 — Monthly Recurring Cost (Ongoing — Paid by the Business)

This is what the business pays every month to keep the store running, regardless of which development option we choose:

| Item | Monthly Cost |
|------|-------------|
| Shopify (Basic plan) | $29.00 |
| Vitals app (Wishlist + Volume Discounts) | ~$30.00 |
| Instagram Feed app | $0–$6.00 |
| Judge.me Reviews | $0.00 (free) |
| Shopify Search & Discovery | $0.00 (free) |
| Shopify Inbox (live chat) | $0.00 (free) |
| Paymob gateway | $0.00 (% per sale only) |
| Domain name | ~$1.50 |
| **TOTAL MONTHLY** | **~$61–66 / month** |

> **Transaction fees**: Every sale also has a ~4.9% fee (Paymob ~2.9% + Shopify 2%) deducted from revenue. This is not a fixed monthly cost — it's a variable cost of doing business.

### 5.2 — One-Time Setup Costs (Paid Once at Launch)

| Item | Cost |
|------|------|
| Impact Theme (purchase) | $380 |
| Domain name (first year) | $18 |
| **TOTAL ONE-TIME** | **$398** |

---

### 5.3 — Development Cost: 3 Options

This is the cost of building the store. There are three paths available:

---

#### Option 1 — In-House Development (Partner Contribution)

One of the partners takes on the build as a technical contribution to the project.

**Advantages**:

- The team owns the knowledge — full understanding of the store from day one
- Future updates and maintenance can be handled internally without hiring
- No dependency on external parties
- Long-term savings on maintenance costs

**Considerations**:

- Longer calendar time compared to hiring (9–14 weeks at part-time pace)
- Requires 10–15 hours/week from the person doing the build

**Time estimate**:

| Scenario | Hours | Calendar Time (at 10–15 hrs/week) |
|----------|-------|----------------------------------|
| Optimistic | 88 hrs | 6–9 weeks |
| Realistic | 136 hrs | 9–14 weeks |
| Worst case | 165 hrs | 11–17 weeks |

**Development cost (billed to the partnership)**:

| Hours Scenario | Range |
|---------------|-------|
| Optimistic (88 hrs) | $3,520 – $5,280 |
| Realistic (136 hrs) | $5,440 – $8,160 |
| **Best estimate to plan for** | **$4,400 – $6,100** |

---

#### Option 2 — Hire an Egypt-Based Shopify Freelancer

Hire an experienced Shopify developer from Egypt to build it with oversight from the team.

**Advantages**:

- Faster calendar time (4–8 weeks)
- Less internal time required (2–4 hrs/week oversight)
- Good cost/speed ratio for a properly vetted developer

**Risks**:

- Must vet portfolio carefully (ask for 3 live store references)
- Requires a fixed-price contract — not open-ended hourly
- Oversight and review time is still needed (included in estimates below)

| Developer Level | Total Estimated Cost (incl. oversight) |
|----------------|---------------------------------------|
| Junior Shopify dev | $1,450 – $2,350 |
| Mid-level Shopify dev | $2,743 – $5,614 |
| Senior Shopify dev | $4,000 – $6,500 |

> Oversight cost is included — time spent reviewing, managing, and testing the work also carries a value.

**Where to find**: Mostaql.com, Khamsat.com, Upwork (filter: Egypt + Shopify)

---

#### Option 3 — Hire a Shopify Agency (Egypt)

Hire a professional agency with a dedicated PM, developer, and QA team.

**Advantages**:

- Fastest execution (3–6 weeks)
- Professional project management included
- Post-launch support period typically included (30 days)
- Lowest demand on the team's time (1–3 hrs/week)

**Risks**:

- Highest cost of the three options
- Some Egyptian agencies oversell Shopify experience — check references carefully
- The team may not fully understand what was built (harder to maintain independently)

| Agency Tier | Total Estimated Cost |
|------------|---------------------|
| Small local agency | $3,557 – $5,743 |
| Mid-size Cairo agency | $5,557 – $8,743 |
| Top-tier agency | $8,557 – $12,743 |

**Where to find**: Shopify Partner Directory (shopify.com/partners, filter Egypt), Google "Shopify agency Cairo"

---

### 5.4 — Option Comparison at a Glance

| | **Option 1: In-House** | **Option 2: Freelancer** | **Option 3: Agency** |
|--|:----------------------:|:------------------------:|:--------------------:|
| **Development cost** | $4,400 – $6,100 | $2,743 – $5,614 | $5,557 – $12,743 |
| **One-time costs** | $398 | $398 | $398 |
| **Monthly recurring** | ~$63/month | ~$63/month | ~$63/month |
| **Launch timeline** | 9–14 weeks | 4–8 weeks | 3–6 weeks |
| **Team weekly involvement** | 10–15 hrs/week | 2–4 hrs/week | 1–3 hrs/week |
| **Team owns the knowledge** | ✅ Fully | ⚠️ Partially | ❌ No |
| **Independent maintenance** | ✅ Yes | ⚠️ With effort | ❌ Needs agency |
| **Risk level** | Low | Medium | Low–Medium |

---

### 5.5 — Full Year 1 Cost (Development + Setup + 12 Months Running)

| Option | Dev Cost | One-Time | 12 Months ($63×12) | **Year 1 Total** |
|--------|---------|---------|--------------------|-----------------:|
| In-house | $4,400–$6,100 | $398 | $756 | **$5,554 – $7,254** |
| Freelancer | $2,743–$5,614 | $398 | $756 | **$3,897 – $6,768** |
| Agency | $5,557–$12,743 | $398 | $756 | **$6,711 – $13,897** |

---

## 6. Breakeven & ROI

| Metric | Value |
|--------|-------|
| Monthly running cost | ~$63/month fixed |
| Transaction fee per sale | ~4.9% |
| Average order value (benchmark from levaiandloris) | ~$30 USD equivalent |
| Orders to cover running costs alone | ~4–5 orders/month |

**Development investment recovery** (at 25 orders/month):

| Option | Mid-point investment | Recovery time |
|--------|---------------------|--------------|
| In-house | ~$5,800 | ~8 months |
| Freelancer | ~$5,300 | ~7 months |
| Agency | ~$9,300 | ~12 months |

**Bottom line**: The store's monthly running cost is covered by just 4–5 orders. Across all three options, the full development investment is recovered within the first year of normal operation.

---

## 7. Summary

I've put together all the numbers and options as clearly as I can. Here's where things stand:

- The **platform and technology** are settled — Shopify + Impact theme is the proven, right-fit choice for a brand like LE VETOR
- The **payment infrastructure** is solved — Paymob covers all 8 payment methods Egypt needs with a single integration
- The **monthly running cost** is fixed and predictable at ~$63/month plus transaction fees
- The **development path** is the main decision for us to align on — each option has a different cost, timeline, and level of involvement from the team

The analysis is complete. The next step is to decide together which development path works best for us and move forward.

---

*This document is based on a full technical analysis of levaiandloris.com that I conducted in April 2026, covering 18 detailed technical documents including platform analysis, site architecture, product catalog, design system, payment infrastructure, cart mechanics, checkout flow, customer accounts, and full cost modeling. Full supporting documents are available on request.*
