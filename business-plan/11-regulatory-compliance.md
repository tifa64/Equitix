# 11 — Regulatory Compliance

## Tax, Legal & Regulatory Framework — Rosetta Tech.


## 1. Corporate Tax Framework

### 1.1 Corporate Income Tax (IRC — Impôt sur le Revenu des Collectivités)

| Taxable Income | Rate | Source |
|----------------|------|--------|
| ≤ EUR 175,000 | 14% | ACD (2025 reform, reduced from 15%) |
| EUR 175,001 – EUR 200,000 | EUR 24,500 + 30% of excess over EUR 175,000 | ACD |
| > EUR 200,000 | 16% | ACD (reduced from 17%) |

**Applicable to Rosetta Technologies:** 14% rate (taxable income projected at EUR 38,000–55,000/year).

**Filing:** Annual corporate tax return due May 31 of the following year. Filed with the Administration des Contributions Directes (ACD).

### 1.2 Solidarity Surcharge (Contribution au Fonds pour l'Emploi)

- **Rate:** 7% of the IRC amount
- **Effect:** IRC of 14% × 1.07 = effective 14.98%

### 1.3 Municipal Business Tax (ICC — Impôt Commercial Communal)

- **Rate (Luxembourg City):** 6.75% of taxable profit
- **Varies by municipality:** Range from 6.75% (Luxembourg City) to ~10.5% (other communes)
- **Filing:** Annual ICC return, filed with the commune's tax office

### 1.4 Combined Effective Rate

```
IRC:                14.00%
Solidarity:         14% × 7% = 0.98%
ICC (Lux City):     6.75%
─────────────────────────
Total:              21.73%
```

This is the effective combined rate for a Luxembourg City-based S.a r.l. with taxable income under EUR 175,000.

### 1.5 Net Wealth Tax (NWT — Impôt sur la Fortune)

Since 2025, the minimum NWT is based on a simplified progressive scale:

| Total Balance Sheet | Minimum NWT |
|--------------------|-------------|
| ≤ EUR 350,000 | EUR 535 |
| EUR 350,001 – EUR 2,000,000 | EUR 1,605 |
| > EUR 2,000,000 | EUR 4,815 |

**Applicable to Rosetta Technologies:** EUR 535 minimum NWT (balance sheet expected ≤ EUR 350,000 in early years).

**Valuation date:** January 1 of each year.


## 2. VAT (TVA — Taxe sur la Valeur Ajoutée)

### 2.1 Registration

Rosetta Technologies must register for VAT with the Administration de l'Enregistrement, des Domaines et de la TVA (AED):

| Element | Detail |
|---------|--------|
| **Standard VAT rate** | 17% (Luxembourg — lowest in the EU) |
| **Reduced rates** | 14%, 8%, 3% (not applicable to IT services) |
| **Intra-community VAT number** | Required for B2B cross-border services |
| **Registration threshold** | Mandatory for all S.a r.l. companies |

### 2.2 B2B Consulting Services (Primary Activity)

| Client Location | VAT Treatment |
|----------------|---------------|
| **Luxembourg client** | Charge 17% Luxembourg VAT; collect and remit |
| **EU client (B2B)** | Reverse-charge mechanism — no Luxembourg VAT charged; client self-assesses VAT in their country |
| **Non-EU client** | Outside scope of Luxembourg VAT; no VAT charged |

Most B2B consulting revenue will be to Luxembourg and EU clients, with the reverse-charge mechanism applying to intra-EU B2B services (Article 44 of the EU VAT Directive).

### 2.3 Rosetta SaaS (Secondary Activity, Year 3+)

| Customer Type | VAT Treatment |
|---------------|---------------|
| **B2C Luxembourg** | Charge 17% Luxembourg VAT |
| **B2C other EU country** | OSS (One-Stop Shop) — charge VAT at customer's country rate |
| **B2B EU** | Reverse-charge (if customer provides valid VAT number) |
| **Non-EU** | Outside scope |

**One-Stop Shop (OSS):** For B2C digital services to other EU countries, Luxembourg's OSS simplifies VAT compliance by allowing a single return for all EU member states.

### 2.4 VAT Filing

| Element | Detail |
|---------|--------|
| **Filing frequency** | Quarterly (annual turnover < EUR 112,000) or monthly |
| **Filing deadline** | 15th of the month following the reporting period |
| **Annual return** | Due by May 1 of the following year |


## 3. Social Security (CCSS)

### 3.1 Gérant Classification

As the sole gérant and 100% shareholder of the S.a r.l., the founder is classified as a **self-employed worker** (*travailleur indépendant*) by the CCSS:

| Element | Detail |
|---------|--------|
| **Registration** | Mandatory within 8 days of starting activity |
| **Status** | Self-employed (independant) |
| **Coverage** | Health, pension, accident, dependency insurance |
| **Total contribution rate** | ~25.5% of declared professional income (2026+) |
| **Contribution base range** | EUR 2,703.74–13,518.70/month |
| **Payment** | Monthly, directly to CCSS |

### 3.2 Contribution Breakdown (2026)

| Branch | Rate |
|--------|------|
| Health insurance (soins de santé) | 5.60% |
| Cash benefits (prestations en espèces) | 0.50% |
| Pension insurance | 16.00% |
| Accident insurance | ~1.00% |
| Dependency insurance | 1.40% |
| Occupational health | 0.14% |
| **Total** | **~24.64–25.64%** |

**Note:** The pension contribution rate increased by 1.5 percentage points from January 1, 2026 (pension reform).

### 3.3 Coverage Provided

In return for contributions, the gérant receives:
- **Health insurance:** Full healthcare coverage in Luxembourg (reimbursement of medical expenses)
- **Pension:** Luxembourg state pension (one of the most generous in Europe)
- **Accident insurance:** Coverage for work-related accidents
- **Dependency insurance:** Long-term care coverage
- **Cash benefits:** Continued income during illness (from day 78)


## 4. CSSF Considerations (Rosetta Fintech)

### 4.1 Current Assessment

Rosetta is a financial data visualization and educational analysis tool. Based on its current design:

| CSSF Regulatory Question | Assessment |
|--------------------------|-----------|
| Does Rosetta provide investment advice? | **No** — it provides data visualization and AI-generated educational explanations |
| Does Rosetta execute trades? | **No** — it has no trading functionality |
| Does Rosetta hold client funds? | **No** — it processes subscription payments only (via Stripe) |
| Does Rosetta manage portfolios? | **No** — portfolio tracker (Year 3+) is informational only |
| Is Rosetta a payment service? | **No** — Stripe handles all payment processing |

**Conclusion:** Based on current plans, Rosetta does not fall under MiFID II, PSD2, or any CSSF-regulated activity. It is a SaaS data visualization tool, similar to TradingView, Simply Wall St, or Koyfin — none of which require financial service authorization.

### 4.2 CSSF Innovation Hub Engagement

To ensure regulatory clarity, Rosetta Technologies will:

| Step | Timeline | Action |
|------|----------|--------|
| 1 | Year 1 | Review CSSF Innovation Hub guidelines and FAQ |
| 2 | Year 2 | Schedule informal consultation with CSSF Innovation Hub |
| 3 | Pre-launch | Obtain formal legal opinion on regulatory classification |
| 4 | If needed | Submit Innovation Hub application for formal CSSF guidance |

The CSSF Innovation Hub was specifically designed to help Luxembourg fintech companies navigate regulatory questions before launch.

### 4.3 Risk Triggers

Rosetta **would** require CSSF authorization if it:
- Provides personalized investment recommendations (MiFID II)
- Accepts and manages client funds (PSD2 / EMD2)
- Offers portfolio management services (MiFID II)
- Makes buy/sell signals or price targets (MiFID II)

**Design principle:** Rosetta will always provide **educational analysis** ("here's what the numbers show") rather than **investment advice** ("you should buy/sell this stock").


## 5. GDPR Compliance

### 5.1 Data Controller Obligations

As a Luxembourg-based company processing personal data, Rosetta Technologies is a data controller under the GDPR:

| Obligation | Implementation |
|-----------|----------------|
| **Lawful basis** | Contract (B2B clients), consent (Rosetta users), legitimate interest (analytics) |
| **Privacy policy** | Published on website, covering all data processing activities |
| **Data minimization** | Collect only data necessary for service delivery |
| **Right to access/delete** | Implement user data export and deletion functionality |
| **Data breach notification** | 72-hour notification to CNPD (Commission Nationale pour la Protection des Données) |
| **DPO requirement** | Not required (< 250 employees, not core activity) |
| **CNPD registration** | Register processing activities with Luxembourg's data protection authority |

### 5.2 B2B Consulting

| Data Type | Treatment |
|-----------|----------|
| Client business data | Processed under service agreement; data processing agreement (DPA) with each client |
| Client personal data | Minimal (contact information only); processed under legitimate interest |
| Work product | Ownership per contract terms; deleted after engagement + retention period |

### 5.3 Rosetta Platform (Year 3+)

| Data Type | Treatment |
|-----------|----------|
| User accounts | Email, name; processed under contract |
| Financial data analyzed | Public data (SEC Edgar); no personal financial data |
| Usage analytics | Anonymized; processed under legitimate interest or consent |
| Payment data | Processed by Stripe (PCI DSS compliant); Rosetta does not store card data |

### 5.4 Data Residency

All data stored in EU data centers (Azure EU West — Netherlands or Azure EU North — Ireland). No data transfers outside the EU/EEA.


## 6. Professional Liability Insurance

### 6.1 RC Professionnelle (Professional Civil Liability)

| Element | Detail |
|---------|--------|
| **Requirement** | Strongly recommended for IT consulting; may be required by clients |
| **Coverage** | Professional errors, omissions, negligence in service delivery |
| **Estimated premium** | EUR 1,000–1,500/year |
| **Coverage amount** | EUR 500,000–1,000,000 per claim |
| **Provider** | Luxembourg insurer (Foyer, La Luxembourgeoise, AXA Luxembourg) |

### 6.2 Additional Insurance Considerations

| Insurance | Year | Rationale |
|-----------|------|-----------|
| Professional liability (RC Pro) | Year 1 | Required for B2B consulting |
| Cyber insurance | Year 3+ | When Rosetta processes user data at scale |
| D&O insurance | Year 4+ | When hiring employees |
| Key person insurance | Year 3+ | When business value exceeds EUR 200k+ |


## 7. Anti-Money Laundering (AML)

### 7.1 Applicability

IT consulting and SaaS businesses are not directly subject to Luxembourg's AML/KYC obligations under the Law of 12 November 2004 (as amended). However:

- **Fiduciary:** The company's fiduciary is an AML-obligated professional and will perform KYC on Rosetta Technologies at onboarding
- **Bank:** The company's bank will perform AML checks on the business account
- **Stripe:** Payment processor performs its own AML/KYC on merchants

### 7.2 Best Practices

Despite not being directly obligated, Rosetta Technologies will:
- Maintain clear records of all business transactions
- Know its clients (B2B engagement agreements with identified parties)
- Report any suspicious transactions to the company's bank
- Cooperate with any regulatory inquiries


## 8. Intellectual Property Protection

### 8.1 Copyright

| IP Asset | Protection | Jurisdiction |
|----------|-----------|-------------|
| Source code (Rosetta) | Automatic copyright under Berne Convention | Luxembourg / EU |
| Sankey visualization engine | Software copyright | Luxembourg / EU |
| AI/ML models | Software copyright + trade secret | Luxembourg / EU |
| Documentation | Copyright | Luxembourg / EU |

Software is automatically protected by copyright in Luxembourg without registration. The EU Software Directive (2009/24/EC) provides harmonized protection across all EU member states.

### 8.2 Trademarks

| Mark | Class | Timeline | Registry |
|------|-------|----------|----------|
| "Rosetta Technologies" | 9, 35, 42 | Year 2 | EUIPO (EU trademark) |
| "Rosetta" (product) | 9, 42 | Year 2 | EUIPO |
| "Snakey Statements" | 9 | Year 2–3 | EUIPO |

**Cost:** EUR 850 (one class) to EUR 1,600 (three classes) per EU trademark application.

### 8.3 IP Box Regime (Article 50ter LIR)

Luxembourg's IP Box provides an 80% exemption on qualifying IP income:

| Element | Detail |
|---------|--------|
| **Qualifying IP** | Copyrighted software developed in-house |
| **Effective tax rate** | ~4.77% (vs. 21.73% standard) |
| **Nexus ratio** | 100% (all R&D performed in-house by the company) |
| **Eligibility** | Year 3+ when Rosetta generates commercial revenue |
| **Documentation requirement** | Detailed R&D logs, time tracking, cost allocation |

The founder will maintain comprehensive R&D documentation from Day 1 to ensure IP Box qualification when Rosetta becomes commercial.


## 9. Employment Law (Future Hiring)

When Rosetta Technologies hires employees (Year 3–5), it will comply with:

| Obligation | Detail |
|-----------|--------|
| **Contract type** | CDI (contrat à durée indéterminée) preferred |
| **Minimum wage** | EUR 2,703.74/month (SSM, unskilled) / EUR 3,244.49 (skilled, +20%) |
| **Working hours** | 40 hours/week (Luxembourg standard) |
| **Paid leave** | 26 working days/year minimum |
| **Social security** | Employer contribution ~12-15% of gross salary |
| **Payroll tax** | Withholding at source (prélèvement à la source) |
| **Work council** | Required at 15+ employees (not applicable initially) |


## 10. Compliance Calendar

| Month | Obligation | Authority |
|-------|-----------|-----------|
| Monthly | CCSS contributions | CCSS |
| Monthly/Quarterly | VAT return | AED |
| January 1 | NWT valuation date | ACD |
| March 31 | Annual accounts filing deadline (RCS) | RCS |
| May 1 | Annual VAT return | AED |
| May 31 | Corporate tax return (IRC) | ACD |
| May 31 | Municipal tax return (ICC) | Commune |
| June 30 | Annual general meeting (or written resolution) | Internal |


*This document is part of the Rosetta Tech. business plan package for autorisation d'établissement.*
*See [README](README.md) for document index and Ministry submission checklist.*
