# CuraVoice Financial Model - Key Assumptions

This document outlines all assumptions used in the 3-year financial forecast model for CuraVoice.

---

## REVENUE ASSUMPTIONS

### Pricing Model
- **Institutional Pricing:** $75 per student per year
- **Individual Pricing:** $100 per year
- **No volume discounts** modeled in Years 1-3
- **No price increases** modeled in Years 1-3 (conservative)

### Customer Acquisition Targets

**Year 1 (2026):**
- Target: 10 institutional partnerships
- Average program size: 500 students
- Total students: 5,000 by December 2026
- Geographic focus: Southern California

**Year 2 (2027):**
- New institutions: 10 additional partnerships
- Starting base: 2,500 (50% retention from Year 1)
- New students: 11,250
- Total students: 13,750 by December 2027
- Geographic focus: California-wide

**Year 3 (2028):**
- New institutions: 45 additional partnerships
- Starting base: 6,875 (50% retention from Year 2)
- New students: 23,437
- Total students: 30,312 by December 2028
- Geographic focus: National expansion

### Individual Subscriptions
- **Year 1:** ~2.5% of institutional student base (125 subscribers)
- **Year 2:** ~4% of institutional student base (543 subscribers)
- **Year 3:** ~4% of institutional student base (1,197 subscribers)
- **Cap:** Will not exceed 5% of institutional base at any time

### Retention & Churn
- **Annual Retention Rate:** 50%
- **Rationale:** Conservative estimate; SaaS B2B education typically sees 60-70% retention
- **Churn factors:** Student graduation, program changes, budget constraints
- **Retention improvement:** Not modeled; maintains 50% throughout forecast

### Revenue Recognition
- All contracts assumed to be **annual subscriptions**
- Revenue recognized **monthly** (1/12 of annual contract per month)
- New students added and revenue recognized starting their first full month

---

## CUSTOMER ACQUISITION ASSUMPTIONS

### Sales Cycle
- **Average Sales Cycle:** 6 months from first contact to signed contract
- **Decision Makers:** Deans, program directors, IT administrators
- **Pilot Programs:** Typically 1 semester before full commitment

### Customer Acquisition Cost (CAC)

**Institutional CAC:**
- **Early Adopters (Months 1-5):** $3,000 per institution
  - Rationale: Warm leads, existing relationships, pilot-to-paid conversions
- **Standard (Month 6+):** $5,000 per institution
  - Rationale: Cold outreach, conference leads, longer sales cycles

**Per-Student CAC:**
- **Cost:** $15-20 per student (blended $18 in model)
- **Includes:** Marketing materials, onboarding, student support
- **Applied to:** New student acquisitions only

### Marketing & Sales Strategy
- **Phase 1 (Q2-Q3 2026):** Awareness & brand building
  - Content marketing, social media, influencer partnerships
- **Phase 2 (Q3-Q4 2026):** Lead generation
  - Direct outreach, trade shows (APhA, AAMC), webinars
- **Phase 3 (Year 2+):** Conversion & retention
  - Freemium model, referral programs, email marketing

---

## EXPENSE ASSUMPTIONS

### Team & Salaries

**Founders (2):**
- **Months 1-2 (Apr-May 2026):** $2,000/month each = $4,000 total
- **Months 3-6 (Jun-Sep 2026):** $2,500/month each = $5,000 total
- **Months 7-9 (Oct-Dec 2026):** $3,000/month each = $6,000 total
- **Year 2:** $3,000/month each = $6,000/month total
- **Year 3:** $3,000/month each = $6,000/month total

**Sales Representative:**
- **Hire Date:** Q2 2027 (May 2027)
- **Salary:** $4,000/month ($48K annually)
- **Rationale:** Needed to scale institutional partnerships nationally

**Customer Success Manager:**
- **Hire Date:** Q2 2028 (May 2028)
- **Salary:** $4,000/month ($48K annually)
- **Rationale:** Required to maintain relationships and retention at 20+ institutions

### Contractors

**Marketing Lead (Joseph) & UI/UX Contractor:**
- **Hourly Rate:** $16.50/hour
- **Hours per Month:**
  - Year 1 (Apr-Jun): 30-35 hours
  - Year 1 (Jul-Sep): 35-40 hours
  - Year 1 (Oct-Dec): 40-45 hours
  - Year 2: 40-60 hours (ramping)
  - Year 3: 60-80 hours (scaling)
- **Total Cost Year 1:** ~$5,528

### Infrastructure & Technology

**Base Infrastructure:**
- **Cost:** $500/month (Year 1) → $1,000/month (Year 2+)
- **Includes:** Cloud hosting, databases, CI/CD tools
- **Free Credits:** Google Cloud Platform (GCP) 2-year credits applied

**API Costs:**
- **LLM API:** $0.05 per minute of conversation
- **Average Usage:** 15 minutes per student per month
- **Cost per Student:** $0.75/month
- **Calculation:** $0.05/min × 15 min = $0.75/student/month

**Total Infrastructure:**
- Year 1: $500 base + ($0.75 × cumulative students)
- Year 2+: $1,000 base + ($0.75 × cumulative students × 3 months per quarter)

### Marketing

**Year 1 (2026):**
- **Apr-Jun:** $1,000-2,000/month (content, social media)
- **Jul-Sep:** $2,500-3,500/month (conference prep, ads)
- **Oct-Dec:** $4,000-6,000/month (heavy pre-Year 2 push)
- **Total Year 1:** $28,500

**Year 2 (2027):**
- **Annual Budget:** $87,000 (~$22K/quarter)
- **Focus:** Conference presence, digital ads, partnerships, content

**Year 3 (2028):**
- **Annual Budget:** $133,000 (~$33K/quarter)
- **Focus:** National campaigns, LMS integrations, case studies

### Tools & Software Subscriptions

**Year 1:**
- **Months 1-6:** $1,200/month
- **Months 7-9:** $1,500-2,000/month
- **Includes:** Figma, GitHub, Notion, Slack, Zoom, analytics tools, CRM

**Year 2-3:** Scales with team size and complexity
- $6,000-8,000 per quarter

### Legal, Accounting & Insurance

**Year 1:**
- **Initial Setup:** $2,000 (incorporation, IP filings)
- **Monthly:** $500-800/month
- **Includes:** Annual filings, basic legal counsel, accounting services

**Year 2-3:**
- **Quarterly:** $2,000-4,000/quarter
- **Includes:** Compliance, contract reviews, audits, insurance

### Travel & Events

**Year 1:**
- **Monthly:** $500-1,500/month
- **Events:** APhA Annual Meeting, AAMC conferences, local networking

**Year 2-3:**
- **Quarterly:** $4,000-9,000/quarter
- **Increased travel for sales, customer visits, national conferences**

---

## FINANCIAL METRICS ASSUMPTIONS

### Gross Margin
- **Estimated:** 85%+
- **Rationale:** Software-based model with low COGS
- **Variable costs:** Primarily API usage at $0.75/student/month

### Operating Leverage
- **Fixed Costs:** Salaries, tools, legal/accounting
- **Variable Costs:** Infrastructure scales with students, CAC scales with growth
- **Break-even:** Achieved in Q2 2027 based on model

### Cash Management
- **Starting Capital:** $250,000 (pre-seed raise)
- **Burn Rate Target:** <$30K/month in Year 1
- **Reserve Target:** Maintain $100K+ buffer for contingencies

---

## MARKET & GROWTH ASSUMPTIONS

### Market Size
- **Total US Healthcare Students:** 1.1 million+
- **California Healthcare Students:** 250,000+
- **Southern California Students:** 100,000+

### Addressable Programs
- **Year 1 Focus:** 75+ programs in SoCal
- **Year 2 Focus:** 200+ programs in California
- **Year 3 Focus:** 2,500+ programs nationally

### Penetration Rates
- **Year 1:** ~5% of SoCal market (5,000 / 100,000)
- **Year 2:** ~5.5% of CA market (13,750 / 250,000)
- **Year 3:** ~2.75% of national market (30,312 / 1,100,000)

### Competition & Market Dynamics
- **Assumption:** First-mover advantage in multidisciplinary voice simulation
- **Competitive Response Time:** 18-24 months for credible alternatives
- **Market Education:** Healthcare institutions actively seeking communication training solutions

---

## KEY RISKS & MITIGATIONS

### Revenue Risks

**Risk:** Slower institutional adoption  
**Mitigation:** 6-month sales cycle assumption (conservative), existing partnerships provide warm leads

**Risk:** Lower pricing power  
**Mitigation:** $75/student is competitive with traditional simulation methods ($100-300/session)

**Risk:** High churn rate  
**Mitigation:** 50% retention modeled (vs. 60-70% industry standard)

### Expense Risks

**Risk:** Higher-than-expected CAC  
**Mitigation:** CAC includes both institutional ($5K) and per-student ($18) costs; room for efficiency

**Risk:** Infrastructure cost overruns  
**Mitigation:** 2-year GCP free credits, API costs capped at $0.75/student

**Risk:** Hiring delays or higher salaries  
**Mitigation:** Contractor model provides flexibility; founder salaries kept intentionally low

### Market Risks

**Risk:** Regulatory changes in healthcare education  
**Mitigation:** Product supports, not replaces, existing requirements

**Risk:** Economic downturn affecting education budgets  
**Mitigation:** Product positioned as cost-effective vs. traditional methods

**Risk:** Pandemic-related delays in institutional decisions  
**Mitigation:** Online delivery model actually accelerated by remote learning trends

---

## SCENARIO ANALYSIS

### Best Case (+25% Growth)
- Faster institutional adoption
- Higher retention (60%+)
- Premium pricing tier adoption
- Year 3 ARR: $2.84M

### Base Case (Current Model)
- Assumes all stated assumptions hold
- Year 3 ARR: $2.27M

### Conservative Case (-25% Growth)
- Slower sales cycles (9 months vs. 6)
- Lower retention (40%)
- Delayed hiring
- Year 3 ARR: $1.71M
- **Still cash-flow positive**

---

## MODEL VALIDATION

### Comparable Metrics
- **Osmosis (Medical Education SaaS):** 4-5x LTV:CAC
- **Picmonic (Visual Learning):** $120/year individual pricing
- **Shadow Health (Virtual Patients):** $75-100 per student institutional

### Industry Benchmarks
- **EdTech SaaS Gross Margin:** 70-85%
- **B2B SaaS Retention:** 60-70% annually
- **Enterprise SaaS Sales Cycle:** 6-12 months
- **Healthy LTV:CAC:** >3x

**CuraVoice Performance vs. Benchmarks:**
- ✅ LTV:CAC of 6.1x (exceeds 3x benchmark)
- ✅ Gross margin ~85% (top quartile)
- ✅ Retention 50% (conservative vs. 60-70%)
- ✅ Sales cycle 6 months (mid-range for institutional)

---

## ASSUMPTIONS UPDATE LOG

**Version 1.0 - November 4, 2025**
- Initial forecast model
- Based on beta testing feedback and existing partnerships
- Conservative growth assumptions
- 50% retention rate
- 6-month average sales cycle

**Future Updates:**
- Quarterly review of actual vs. projected
- Adjust retention rates based on Year 1 cohort data
- Update CAC based on marketing channel performance
- Refine sales cycle timing based on closed deals

---

## NOTES ON MODEL FLEXIBILITY

This model is built to be **conservative and realistic**, not optimistic. Key areas where the model could outperform:

1. **Retention:** 60-70% is typical for B2B education SaaS (vs. 50% modeled)
2. **Individual Subscriptions:** Capped at 5% but could reach 10-15% with strong product-led growth
3. **Pricing:** No price increases modeled; potential for premium tiers or upsells
4. **Sales Cycle:** Could accelerate with referrals and case studies
5. **CAC:** Expected to decrease with brand awareness and word-of-mouth

**The model is designed to under-promise and over-deliver.**

---

**Document Date:** November 4, 2025  
**Model Version:** 1.0  
**Last Updated:** November 4, 2025  
**Next Review:** Q2 2026 (after product launch)
