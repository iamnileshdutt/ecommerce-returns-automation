# 📊 Cost-Benefit & ROI Analysis Report

<table>
<tr><td><strong>Document ID</strong></td><td>ROI-RETURNS-2026-001</td></tr>
<tr><td><strong>Project</strong></td><td>AI-Powered E-Commerce Returns Portal</td></tr>
<tr><td><strong>Version</strong></td><td>1.1 — Final (CFO Reviewed)</td></tr>
<tr><td><strong>Date</strong></td><td>June 15, 2026</td></tr>
<tr><td><strong>Author</strong></td><td>Nilesh — Lead Business Analyst & Financial Analyst</td></tr>
<tr><td><strong>Reviewed By</strong></td><td>Priya Nair — Chief Financial Officer</td></tr>
</table>

---

## Table of Contents

1. [Financial Baseline (As-Is)](#1-financial-baseline-current-as-is-manual-process)
2. [Proposed System Costs (To-Be)](#2-proposed-to-be-system-costs)
3. [Cost-Benefit Comparison](#3-cost-benefit--savings-comparison)
4. [3-Year Cash Flow & ROI](#4-3-year-cash-flow--return-on-investment)
5. [Sensitivity Analysis](#5-sensitivity-analysis)
6. [Qualitative Benefits](#6-qualitative-benefits-beyond-financial-roi)
7. [Risk-Adjusted Assessment](#7-risk-adjusted-assessment)
8. [Recommendation](#8-recommendation--decision-framework)

---

## 1. Financial Baseline: Current "As-Is" Manual Process

The operations team currently processes all return requests manually via email and Shopify admin. The tables below outline the fully-costed annual baseline:

### 1.1 Direct Support Labour Cost

| Parameter | Value | Source |
| :--- | :--- | :--- |
| Weekly return volume | 200 returns | Amit Sen (Ops) — Discovery Session |
| Average active labour per return | 15 minutes (0.25 hours) | Amit Sen — timed observation |
| Weekly support hours on returns | 200 × 0.25 = **50 hours** | Calculated |
| Annual support hours on returns | 50 × 52 = **2,600 hours** | Calculated |
| Fully-loaded support agent hourly rate | ₹200/hour | Priya Nair (CFO) — includes salary, benefits, workspace |
| **Annual direct labour cost** | 2,600 × ₹200 = **₹5,20,000** | Calculated |

### 1.2 Manual Error & Leakage Costs

| Parameter | Value | Source |
| :--- | :--- | :--- |
| Erroneous refund rate | ~2% of all returns | Amit Sen — estimated from incident logs |
| Annual returns volume | 10,400 returns | Calculated (200/week × 52) |
| Erroneous refunds per year | 10,400 × 2% = **208 refunds** | Calculated |
| Average refund value | ₹2,000 | Finance team — weighted average |
| Cost of wrongful refunds (not recovered) | 208 × ₹2,000 × 20% unrecoverable = **₹83,200** | Conservative estimate |
| **Rounded annual error cost** | **₹80,000** | Rounded down |

### 1.3 Total As-Is Annual Cost

| Cost Component | Annual Amount |
| :--- | :--- |
| Direct support labour | ₹5,20,000 |
| Manual error leakage | ₹80,000 |
| **Total** | **₹6,00,000/year** |

---

## 2. Proposed "To-Be" System Costs

### 2.1 One-Time Development Investment (CapEx)

| Line Item | Cost | Notes |
| :--- | :--- | :--- |
| Customer-facing React portal (frontend) | ₹1,50,000 | Responsive web app; Order ID + email auth |
| Backend API + middleware (Node.js / Python) | ₹1,50,000 | Image upload handler, business rules engine, DB |
| Shopify Admin API + webhook integration | ₹50,000 | Refund trigger, order lookup, inventory update |
| Google Cloud Vision API integration | ₹30,000 | Image analysis pipeline, confidence scoring |
| QA testing + UAT + deployment | ₹20,000 | Staging environment, test data, go-live |
| **Total One-Time CapEx** | **₹4,00,000** | |

> *Note: Original estimate was ₹5,00,000; revised down to ₹4,00,000 after CTO confirmed reuse of existing AWS infrastructure and CI/CD pipelines.*

### 2.2 Annual Recurring Costs (OpEx)

| Line Item | Annual Cost | Notes |
| :--- | :--- | :--- |
| AWS hosting (EC2 t3.medium + RDS) | ₹36,000 | Existing infrastructure; incremental cost only |
| Google Cloud Vision API fees | ₹12,500 | ₹1.20/image × 10,400 images/year (with buffer) |
| SMS + Email notification service | ₹8,000 | Transactional messages for return status updates |
| Application maintenance retainer | ₹25,000 | Bug fixes, minor updates, dependency patches |
| Manual review labour (escalated cases) | ₹62,400 | 15% of 10,400 = 1,560 returns × 12 min × ₹200/hr |
| **Total Annual OpEx** | **₹1,43,900** | |

---

## 3. Cost-Benefit & Savings Comparison

| Cost Category | As-Is (Manual) | To-Be (Automated) | Annual Savings |
| :--- | :--- | :--- | :--- |
| Direct support labour | ₹5,20,000 | ₹62,400 | **+₹4,57,600** |
| Manual error leakage | ₹80,000 | ₹8,000 (est. AI errors) | **+₹72,000** |
| Cloud hosting & API | ₹0 | ₹48,500 | **-₹48,500** |
| Maintenance & notifications | ₹0 | ₹33,000 | **-₹33,000** |
| **Total Annual Operating Cost** | **₹6,00,000** | **₹1,51,900** | **₹4,48,100** |

**Annual net savings: ₹4,48,100** (74.7% reduction in operating cost)

---

## 4. 3-Year Cash Flow & Return on Investment

### 4.1 Cash Flow Projection

| Indicator | Year 0 | Year 1 | Year 2 | Year 3 |
| :--- | :--- | :--- | :--- | :--- |
| Initial investment (CapEx) | -₹4,00,000 | — | — | — |
| Annual operating savings | — | +₹4,48,100 | +₹4,48,100 | +₹4,48,100 |
| Annual OpEx of new system | — | -₹1,51,900 | -₹1,51,900 | -₹1,51,900 |
| **Net annual cash flow** | **-₹4,00,000** | **+₹4,48,100** | **+₹4,48,100** | **+₹4,48,100** |
| **Cumulative cash flow** | **-₹4,00,000** | **+₹48,100** | **+₹4,96,200** | **+₹9,44,300** |

### 4.2 Key Financial Metrics

| Metric | Value | Assessment |
| :--- | :--- | :--- |
| **Payback Period** | ₹4,00,000 ÷ ₹4,48,100 = **10.7 months** | ✅ Well within 18-month target |
| **3-Year ROI** | (₹13,44,300 − ₹4,00,000) ÷ ₹4,00,000 × 100 = **236.1%** | ✅ Exceptional return |
| **Net Present Value (NPV @ 10%)** | −₹4,00,000 + ₹4,07,364 + ₹3,70,331 + ₹3,36,665 = **+₹7,14,360** | ✅ Strongly positive |
| **Internal Rate of Return (IRR)** | **~102%** | ✅ Far exceeds 10% cost of capital |

---

## 5. Sensitivity Analysis

Real-world conditions may vary from baseline assumptions. The table below tests how changes in key variables affect the payback period:

### 5.1 Variable Sensitivity

| Scenario | Changed Variable | New Value | Effect on Payback | Effect on 3-Yr ROI |
| :--- | :--- | :--- | :--- | :--- |
| **Base Case** | — | — | **10.7 months** | **236%** |
| Pessimistic: Lower volume | Returns drop to 150/week | -25% volume | 14.3 months | 162% |
| Pessimistic: Higher dev cost | CapEx increases to ₹6,00,000 | +50% cost | 16.1 months | 124% |
| Pessimistic: Lower auto-rate | Only 70% auto-resolved (not 85%) | +15% escalation | 13.8 months | 178% |
| Optimistic: Higher volume | Returns grow to 300/week | +50% volume | 7.1 months | 379% |
| Optimistic: Lower dev cost | CapEx reduced to ₹3,00,000 | -25% cost | 8.0 months | 348% |
| **Worst Case Combined** | 150/week + ₹6L CapEx + 70% auto | All pessimistic | **19.2 months** | **87%** |

### 5.2 Break-Even Analysis

> The project remains financially viable (payback ≤ 18 months) as long as:
> - Weekly return volume stays above **~140 returns/week**, OR
> - Development cost does not exceed **~₹5,80,000**, OR
> - AI auto-resolution rate remains above **~65%**
>
> Even in the combined worst-case scenario (19.2 months), the project achieves **87% 3-year ROI** — still a strong investment by any standard.

---

## 6. Qualitative Benefits (Beyond Financial ROI)

These benefits are difficult to quantify in rupees but significantly impact business health:

| # | Benefit | Business Impact |
| :--- | :--- | :--- |
| 1 | **Customer experience improvement** | Refund turnaround drops from 3–5 days to under 2 hours for auto-approved cases. Reduces chargebacks and increases repeat purchase likelihood. |
| 2 | **Support team redeployment** | 50–60% of support bandwidth freed from returns can be redirected to pre-sales, VIP customers, and proactive outreach — directly driving revenue. |
| 3 | **Data-driven policy optimisation** | AI-generated condition labels create a structured dataset. After 6 months, the business can analyse return patterns by category, season, and reason — informing product quality decisions. |
| 4 | **Scalability** | Manual process scales linearly (more returns = more staff). Automated process scales at near-zero marginal cost (API fees only). Critical as the business grows. |
| 5 | **Competitive differentiation** | "Instant refunds" becomes a marketing asset. Competing D2C brands with manual processes cannot match this turnaround. |

---

## 7. Risk-Adjusted Assessment

| Risk | Probability | Financial Impact if Realised | Mitigation (Built into Spec) |
| :--- | :--- | :--- | :--- |
| AI wrongfully auto-approves a fraudulent return | Low | ₹2,000 per incident | Conservative 85% threshold; tunable post-launch |
| Vision API outage during peak sales | Low | Lost automation savings during outage | Fail-safe routing to manual queue |
| Development timeline overrun (+2 weeks) | Medium | Delayed savings (~₹86K in lost savings) | Fixed-price contract with vendor; MVP scope |
| Customer adoption lower than expected | Medium | Reduced automation rate | In-app guidance, email campaign, simple 3-step UX |

---

## 8. Recommendation & Decision Framework

### Verdict: ✅ **Strongly Recommended for Immediate Approval**

| CFO Success Criteria | Target | Actual | Status |
| :--- | :--- | :--- | :--- |
| Payback period | ≤ 18 months | **10.7 months** | ✅ Exceeds target |
| Annual OpEx vs. savings | OpEx < 40% of savings | ₹1.52L vs. ₹4.48L (34%) | ✅ Exceeds target |
| Year 3 net cumulative savings | ≥ ₹5,00,000 | **₹9,44,300** | ✅ Exceeds target |

### Recommended Next Steps

| # | Action | Owner | Timeline |
| :--- | :--- | :--- | :--- |
| 1 | CFO and CEO approve ₹4,00,000 CapEx allocation | Priya (CFO) | Week 1 |
| 2 | CTO selects development vendor and finalises SOW | Karan (CTO) | Week 1–2 |
| 3 | BA hands over Functional Specification to vendor | Nilesh (BA) | Week 2 |
| 4 | Development sprint (4 weeks) | Vendor | Weeks 3–6 |
| 5 | UAT with live Shopify sandbox data | Nilesh + Amit | Week 7 |
| 6 | Production deployment + monitoring | Karan (CTO) | Week 8 |

---

<p align="center"><em>— End of Document —</em></p>
