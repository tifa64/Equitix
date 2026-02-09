# 05 — Rosetta Fintech R&D Initiative

## Secondary Activity — Rosetta Tech.


## Overview

Rosetta is an AI-powered fundamental analysis platform designed to make institutional-grade financial analysis accessible to retail investors. It transforms complex financial statements (10-K filings, income statements, balance sheets) into intuitive visual flows using Sankey diagrams, complemented by AI-generated educational insights.

During the 3-year forecast period, Rosetta is classified as **internal R&D** — a self-funded development initiative with no material commercial revenue until Year 3. The R&D is funded by reinvesting approximately 10% of net profit from the primary B2B consulting activity.


## Product Vision

### The Problem

Retail investors face a significant information asymmetry compared to institutional investors:

1. **Financial statements are complex** — 10-K filings are 100+ page documents written in legal/accounting language
2. **Analysis tools are expensive** — Bloomberg Terminal costs EUR 31,980/year; even mid-tier tools cost EUR 200–600/year
3. **Free tools lack depth** — Yahoo Finance, Google Finance provide basic data but no analytical insight
4. **No visual flow analysis exists** — No tool automates the visualization of how revenue flows through costs to net income

### The Solution: Rosetta

Rosetta bridges this gap by providing:

1. **Automated Sankey Charts** — Enter a stock ticker, get an interactive visualization of financial statement flows in seconds
2. **AI Educational Layer** — Natural language explanations of what the numbers mean (not investment advice)
3. **Fundamental Analysis Dashboard** — Key ratios, metrics, peer comparisons, and scoring (Phase 2+)
4. **DCF Modeling** — Discounted cash flow valuation with scenario analysis (Phase 3+)

### First Product: Snakey Statements (MVP)

The MVP focuses on a single, differentiated feature:
- **Input:** Stock ticker (e.g., AAPL) or CSV/Excel upload
- **Output:** Interactive Sankey chart showing revenue → expenses → net income flow
- **Data source:** SEC Edgar XBRL filings (free, public)
- **Unique differentiator:** No competitor offers automated Sankey generation from a stock ticker


## R&D Classification

| Element | Detail |
|---------|--------|
| **Activity type** | Internal software R&D |
| **Commercial status** | Pre-commercial (Year 1–2), early commercial (Year 3) |
| **Revenue in forecast period** | EUR 0 (Year 1–2), EUR 7,000 (Year 3 target) |
| **Funding source** | 10% of net B2B profit, reinvested into development |
| **R&D budget (direct costs)** | ~EUR 1,100 (Year 1), ~EUR 3,600 (Year 2), ~EUR 6,000 (Year 3) |
| **CSSF regulation** | Not applicable — Rosetta is a SaaS analysis tool, not a financial service |
| **IP ownership** | All IP owned by Rosetta Tech. |

### Why R&D, Not a Separate Business?

Structuring Rosetta as an R&D initiative within the S.a r.l. (rather than a separate entity) provides:

1. **Tax efficiency** — R&D costs are deductible against B2B consulting profits
2. **Simplicity** — One legal entity, one set of accounts, one gérant
3. **IP Box eligibility** — Luxembourg's IP Box regime (Article 50bis LIR) can apply to qualifying software IP developed in-house
4. **Cash flow management** — B2B revenue directly funds R&D without intercompany transfers


## Development Roadmap

### Phase 1: MVP — Snakey Statements (Year 1)

| Milestone | Timeline | Description |
|-----------|----------|-------------|
| Core engine | Q1 2026 | SEC Edgar XBRL data parsing and Sankey chart generation |
| Web application | Q1–Q2 2026 | React frontend, responsive design, light/dark mode |
| Credit system | Q2 2026 | Free tier (3 lookups), premium tier |
| Payment integration | Q2 2026 | Stripe integration for subscriptions |
| Beta launch | Q2–Q3 2026 | Limited release to test users |
| Public launch | Q3 2026 | Product Hunt, Reddit, Hacker News launch |

**Key deliverables:**
- Functional web application at production quality
- Support for all S&P 500 companies (via SEC Edgar)
- Mobile-responsive design
- Free + paid tier functionality

### Phase 2: Enhanced Platform (Year 2)

| Milestone | Timeline | Description |
|-----------|----------|-------------|
| Balance sheet Sankey | Q1 2027 | Visualize assets, liabilities, equity flows |
| Cash flow Sankey | Q1–Q2 2027 | Operating, investing, financing flows |
| Multi-year comparison | Q2 2027 | Compare financial flows across 3–5 years |
| Peer comparison | Q3 2027 | Side-by-side Sankey of two companies |
| AI insights (v1) | Q3–Q4 2027 | Natural language explanations of financial flows |
| European company data | Q4 2027 | Expand beyond SEC to EU-listed companies |

**Key deliverables:**
- Full financial statement visualization suite
- Basic AI-powered analysis
- EU market data coverage begins

### Phase 3: Full Platform — Rosetta (Year 3)

| Milestone | Timeline | Description |
|-----------|----------|-------------|
| Financial analysis dashboard | Q1 2028 | Ratios, metrics, scoring, peer benchmarks |
| DCF valuation model | Q2 2028 | Discounted cash flow with scenario modeling |
| Portfolio tracker | Q3 2028 | Holdings tracking, aggregate performance |
| AI insights (v2) | Q3–Q4 2028 | Advanced AI analysis, educational content |
| Commercial launch | Q2 2028 | Full platform pricing, marketing push |

**Key deliverables:**
- Comprehensive analysis platform (Snakey Statements becomes one feature)
- Commercial pricing tiers (Starter EUR 14.99/month, Pro EUR 29.99/month)
- Target: 50 paying customers by end of Year 3


## Technology Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| **Frontend** | React 19, TypeScript, Tailwind CSS v4 | Modern, performant, widely adopted |
| **Visualization** | Custom Sankey chart engine (D3-based) | Proprietary technology, core IP |
| **Backend** | Node.js / Python | API server, data processing |
| **AI/ML** | Python, OpenAI/Anthropic APIs | Financial analysis, NLP insights |
| **Data source** | SEC Edgar XBRL (free), EU data APIs (Year 2+) | Public financial data |
| **Hosting** | Azure App Service | Scales from EUR 25/month, EU data center |
| **Database** | PostgreSQL / Azure Cosmos DB | Structured + semi-structured data |
| **Payments** | Stripe | EU-compliant payment processing |
| **Analytics** | PostHog (self-hosted or cloud) | Product analytics, free tier |

**All technology choices prioritize:**
- Low cost (free tiers, open-source)
- EU data residency (Azure EU regions)
- Scalability (grow from EUR 25/month to enterprise-grade)
- Development speed (solo founder)


## Market Opportunity

### Retail Investor Market (Rosetta Target)

Based on detailed bottom-up analysis (see [06 Market Analysis](06-market-analysis.md)):

| Metric | Value | Calculation |
|--------|-------|-------------|
| **TAM** | EUR 1.26 billion/year | 14.1M potential customers × EUR 89/year |
| **SAM** | EUR 1.08 billion/year | 12.1M English-accessible customers × EUR 89/year |
| **SOM Year 3** | EUR 7,000/year | ~75 paying customers × EUR 95/year (blended) |
| **SOM Year 5** | EUR 350,000/year | 2,500 paying customers × EUR 140/year (blended) |

### Geographic Focus

| Phase | Markets | Rationale |
|-------|---------|-----------|
| Year 1–2 | Luxembourg → EU (DACH, Benelux) | Home market, EU regulatory base, English-proficient investors |
| Year 3 | EU + UK + US | Largest markets, English-language content scales globally |
| Year 4+ | Global | Canada, Australia, rest of world via organic growth |


## Competitive Landscape (Rosetta Specific)

### Direct Competitors: Financial Visualization Tools

| Competitor | Price | Automated? | Sankey? | Key Gap |
|------------|-------|------------|---------|---------|
| **Rosetta (Snakey Statements)** | EUR 6.99/month | Yes | Yes | Single feature (MVP) |
| SankeyArt | EUR 27/month | No (manual) | Yes | Not automated, 286% more expensive |
| SankeyMATIC | Free | No (manual) | Yes | No financial data integration |
| Simply Wall St | ~EUR 10/month | Yes | No | Different visualization, no Sankey |

### Indirect Competitors: Financial Analysis Platforms

| Competitor | Price | Target | Key Gap vs. Rosetta |
|------------|-------|--------|---------------------|
| Bloomberg Terminal | EUR 31,980/year | Institutional | Prohibitively expensive for retail |
| Koyfin | EUR 0–299/month | Professional | No visual flow analysis |
| TradingView | EUR 0–55/month | Traders | Technical analysis focus, no fundamentals |
| TIKR | EUR 0–55/month | Active investors | No Sankey visualization |
| Seeking Alpha | EUR 299/year | Content consumers | Text-heavy, not visual |

**Competitive moat:** No tool in any market offers automated Sankey chart generation from a stock ticker. Rosetta is first-to-market in this specific niche.


## Innovation Claims

### 1. Sankey Chart for Financial Statements

The application of Sankey diagrams to financial statement analysis is novel. While Sankey charts are used in energy flow and process engineering, their automated application to income statements, balance sheets, and cash flow statements from live financial data is unprecedented.

### 2. AI Educational Layer

Rather than providing buy/sell recommendations (which would trigger financial regulation), Rosetta uses AI to provide **educational explanations** of financial data:
- "Apple's gross margin of 46% means that for every EUR 1 of revenue, EUR 0.46 remains after direct costs"
- "Tesla's R&D spending increased 22% year-over-year, which may indicate..."

This positions Rosetta as a **financial literacy tool**, not a financial advisory service.

### 3. Luxembourg-First Fintech

Despite Luxembourg's EUR 5+ trillion fund management industry, there are no Luxembourg-developed retail financial analysis tools. Rosetta would be among the first Luxembourg-domiciled retail fintech products.


## IP Box Regime Potential

Luxembourg's IP Box regime (Article 50bis of the Luxembourg Income Tax Law) offers an 80% exemption on qualifying IP income:

| Element | Detail |
|---------|--------|
| **Qualifying IP** | Software copyrights developed in-house |
| **Tax benefit** | 80% exemption on net IP income |
| **Effective rate** | ~4.99% (vs. ~24.94% standard rate) |
| **Eligibility** | Year 3+ when Rosetta generates commercial revenue |
| **Requirement** | R&D must be performed in Luxembourg by the company |
| **Documentation** | Detailed R&D logs, time tracking, cost allocation |

The founder will maintain detailed R&D documentation from Day 1 to ensure qualification for IP Box treatment when Rosetta becomes commercial.


## R&D Budget Allocation

| Category | Year 1 | Year 2 | Year 3 |
|----------|--------|--------|--------|
| Cloud hosting (Azure) | 300 | 600 | 1,200 |
| AI/ML APIs (OpenAI, Anthropic) | 500 | 1,000 | 1,500 |
| Data sources (EU financial data) | 0 | 1,000 | 1,500 |
| Development tools & services | 200 | 400 | 500 |
| Domain & infrastructure | 100 | 100 | 100 |
| Marketing (Rosetta-specific) | 0 | 500 | 1,200 |
| **Total R&D budget** | **~1,100** | **~3,600** | **~6,000** |
| *As % of net B2B profit* | *~3%* | *~7%* | *~10%* |

**Note:** The founder's time spent on Rosetta development is the primary R&D investment. The above budget covers direct cash expenditures only. Approximately 25 non-billable days per year are allocated to Rosetta development (valued at ~EUR 15,000–18,000 in opportunity cost).


## Rosetta Revenue Projections (Conservative)

| | Year 1 | Year 2 | Year 3 |
|---|--------|--------|--------|
| Product stage | MVP development | Enhanced platform | Full platform launch |
| Paying customers | 0 | 0 | ~75 |
| Average revenue/customer | — | — | EUR 95/year |
| **Rosetta Revenue** | **EUR 0** | **EUR 0** | **EUR 7,000** |

Rosetta revenue is treated as a bonus, not a dependency. The B2B consulting activity fully funds all operations and R&D. Any Rosetta revenue in Year 3 is upside.


## Long-Term Vision (Year 4–5+)

While outside the 3-year forecast period, the long-term vision for Rosetta includes:

1. **Year 4:** EUR 50,000–96,000 Rosetta revenue, dedicated part-time support
2. **Year 5:** EUR 350,000 Rosetta revenue, 2,500 paying customers, 1–2 dedicated employees
3. **Year 5+:** Rosetta becomes the primary activity, B2B consulting scales down
4. **Exit options:** Lifestyle SaaS business, acquisition by financial data platform, or venture funding

This transition from services to product revenue is a proven path in the software industry and aligns with Luxembourg's strategic goals for fintech innovation.


*This document is part of the Rosetta Tech. business plan package for autorisation d'établissement.*
*See [README](README.md) for document index and Ministry submission checklist.*
