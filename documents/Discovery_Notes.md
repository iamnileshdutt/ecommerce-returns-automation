# 🗣️ Discovery Session Notes

<table>
<tr><td><strong>Document ID</strong></td><td>DSN-RETURNS-2026-001</td></tr>
<tr><td><strong>Project</strong></td><td>AI-Powered Returns Portal</td></tr>
<tr><td><strong>Session Date</strong></td><td>June 10, 2026 · 10:00 AM – 12:30 PM IST</td></tr>
<tr><td><strong>Location</strong></td><td>Client Conference Room (Virtual: Google Meet)</td></tr>
<tr><td><strong>Facilitator</strong></td><td>Nilesh — Lead Business Analyst</td></tr>
</table>

### Attendees

| # | Name | Role | Department | Attendance |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Amit Sen | Head of Operations | Operations & Logistics | ✅ Present |
| 2 | Priya Nair | Chief Financial Officer | Finance | ✅ Present |
| 3 | Karan Malhotra | Chief Technology Officer | Engineering | ✅ Present |

### Session Objective
Capture current business pain points, operational metrics, financial baselines, and technical constraints regarding the startup's manual returns processing. Assess the feasibility and expected ROI of implementing an AI-assisted automated returns workflow.

---

## 🎙️ Session Transcript

### Section 1 · Operational Baseline & Pain Points
*Facilitated with: Amit Sen (Head of Operations)*

**BA (Nilesh):** Amit, let's start with you. Can you walk me through the current returns volume and how your team handles them today?

**Amit (Operations):** Sure. Right now, we are seeing a massive surge. We average about **200 returns per week**. Mostly it's fashion items — wrong size, wrong colour — and some electronics. The workflow is entirely manual. Here's what happens step by step:

1. Customer emails us a support ticket requesting a return.
2. Support agent searches for the order in Shopify.
3. Agent emails the customer back requesting photos of the product (to verify tags/condition).
4. We wait for the customer to reply — this alone takes **1–2 business days**.
5. Agent inspects the photos manually and makes a judgement call.
6. Agent creates a reverse pickup shipment in our logistics provider dashboard.
7. Once returned to the warehouse, the item is inspected *again* physically.
8. Agent triggers a manual refund via our payment gateway (Razorpay).

**BA (Nilesh):** And how much time does a support agent spend on a single return, end-to-end?

**Amit (Operations):** If you sum up the active touchpoints — the emails, the Shopify lookup, the photo inspection, the logistics setup, and the refund — it's about **12 to 15 minutes of direct staff labour per return request**. And that doesn't include the waiting time between emails, which frustrates customers. Some customers just dispute the charge with their bank instead of waiting — and *that* costs us even more.

**BA (Nilesh):** How many support staff are currently dedicated to returns processing?

**Amit (Operations):** We have 3 junior support agents. Returns consume roughly **50–60% of their total bandwidth**. They should be handling pre-sales queries, order issues, and VIP customer follow-ups, but returns eat into all of that.

> **📌 Key Data Point Captured:**  
> 200 returns/week · 12–15 min labour per return · 3 support agents, 50-60% bandwidth consumed by returns.

---

### Section 2 · Financial Impact & Investment Appetite
*Facilitated with: Priya Nair (Chief Financial Officer)*

**BA (Nilesh):** Priya, from a financial perspective, what are the hard costs associated with this manual process?

**Priya (CFO):** Let me give you the numbers. We hire junior support staff at an average fully-loaded hourly rate of **₹200** (that includes salary, benefits, and workspace costs). With 200 returns a week requiring ~15 minutes each, that's about **50 hours of support labour per week** dedicated purely to returns processing.

Annualised, that's:
- 50 hours/week × 52 weeks = **2,600 hours/year**
- 2,600 hours × ₹200/hour = **₹5,20,000/year** in direct labour costs

But the hidden cost is *errors*. We've had cases where support staff approved refunds for products that were clearly used — tags removed, packaging opened, even stains on garments. Or they refunded the wrong amount because they looked at the wrong order. We estimate manual errors cost us an additional **₹80,000 per year** in wrongful refunds.

**Total annual cost of the manual returns process: ₹6,00,000.**

**BA (Nilesh):** What would be an acceptable payback period and ROI target for a development investment?

**Priya (CFO):** Our board has two conditions:
1. **Payback period of 18 months or less** — we're a startup; capital is precious.
2. The ongoing cloud and API costs must be **significantly lower** than the labour savings — at least 60% lower annually.

If both conditions are met, I can get approval. Ideally, we want to show at least **₹5,00,000 in net cumulative savings by Year 3**.

> **📌 Key Data Point Captured:**  
> ₹5,20,000/yr labour + ₹80,000/yr errors = ₹6,00,000/yr total cost.  
> Payback target: ≤ 18 months. Year 3 savings target: ≥ ₹5L.

---

### Section 3 · Technical Landscape & API Feasibility
*Facilitated with: Karan Malhotra (Chief Technology Officer)*

**BA (Nilesh):** Karan, let's talk tech. How is the current e-commerce stack set up, and what would integration look like?

**Karan (CTO):** We run on **Shopify** for the storefront. Shopify has robust Admin REST APIs and webhooks — we can tap into order data, refund endpoints, and inventory management programmatically. We can build a lightweight **React-based customer portal** hosted on **AWS** (EC2 + RDS for PostgreSQL). When a customer wants to return an item, they log in via their Order ID + registered email, select items to return, and upload photos.

**BA (Nilesh):** How will the AI system analyse the condition of items?

**Karan (CTO):** We plan to integrate a pre-trained computer vision API — likely **Google Cloud Vision** initially, with the option to train a custom model later as our dataset grows. The API will inspect the uploaded image and return structured labels like `tags_attached`, `worn`, `stained`, or `original_packaging_intact`, each with a **confidence score** between 0 and 1.

We then apply business rules in our middleware:
- **Score > 85%** — Auto-approve: trigger Shopify refund webhook immediately, generate return shipping label automatically, and notify customer.
- **Score 60%–85%** — Escalate: route to Amit's team for manual review. The agent sees the image, the AI labels, and the score, and makes the final call.
- **Score < 60%** — Auto-reject: display a polite policy explanation to the customer with the specific reason (e.g., "Tags appear to be removed").

**BA (Nilesh):** What about security and error handling?

**Karan (CTO):** Critical considerations:
1. **File validation** — Max 5MB, JPEG/PNG only. Reject `.pdf`, `.heic`, and any executable disguised as an image.
2. **Fail-safe design** — If the Vision API times out (>8 seconds) or returns an error, the system MUST NOT auto-approve or auto-reject. It must route to the manual queue. Never lock the customer out; never auto-refund on an error.
3. **Shopify webhook resilience** — If the refund API returns a `500` error, retry up to 3 times with exponential backoff. If all retries fail, flag as "Pending Refund" and alert the ops dashboard.

> **📌 Key Data Point Captured:**  
> Stack: Shopify + React + AWS + Google Cloud Vision.  
> 3-tier routing: >85% auto-approve, 60–85% escalate, <60% auto-reject.  
> Fail-safe: always route to manual queue on API error.

---

## ✅ Decisions Log

| # | Decision | Made By | Rationale |
| :--- | :--- | :--- | :--- |
| D1 | Use Google Cloud Vision API for initial release; evaluate custom model at 50K+ return images. | Karan (CTO) | Fastest time-to-market; pre-trained model handles common product categories. |
| D2 | Set confidence thresholds at 85% (auto-approve) and 60% (auto-reject) for launch. | Karan (CTO) + Amit (Ops) | Conservative thresholds to avoid wrongful refunds during ramp-up; can be tuned based on data. |
| D3 | Payback period must be ≤ 18 months for board approval. | Priya (CFO) | Startup capital constraint; cannot justify longer-horizon ROI. |
| D4 | Fail-safe: route to manual queue on any API failure. Never auto-approve on error. | Karan (CTO) + Nilesh (BA) | Prevents financial loss from system errors. |

---

## 📋 Action Items

| # | Action | Owner | Due Date | Status |
| :--- | :--- | :--- | :--- | :--- |
| AI-1 | Build As-Is and To-Be BPMN process maps. | Nilesh (BA) | Jun 13, 2026 | ✅ Complete |
| AI-2 | Build ROI model in Excel with 3-year cash flow projections. | Nilesh (BA) | Jun 15, 2026 | ✅ Complete |
| AI-3 | Draft Functional Specification for Image Inspect API + Shopify webhook. | Nilesh (BA) | Jun 17, 2026 | ✅ Complete |
| AI-4 | Create 1-page Executive Summary for CEO/CFO. | Nilesh (BA) | Jun 18, 2026 | ✅ Complete |
| AI-5 | Review ROI model assumptions and confirm labour cost figures. | Priya (CFO) | Jun 16, 2026 | ✅ Confirmed |
| AI-6 | Provide sandbox Shopify store + Razorpay test credentials for spec validation. | Karan (CTO) | Jun 14, 2026 | ✅ Provided |

---

## 📌 Summary of Elicited Requirements

| # | Requirement Area | Key Details |
| :--- | :--- | :--- |
| 1 | **Self-Service Portal** | Customer authenticates via Order ID + email; selects items; uploads photos. |
| 2 | **AI Vision Integration** | Google Cloud Vision API evaluates product condition with confidence scoring. |
| 3 | **3-Tier Decision Engine** | Auto-approve (>85%), Escalate (60–85%), Auto-reject (<60%). |
| 4 | **Shopify Refund Webhook** | Programmatic refund triggered on auto-approval; retry logic on failure. |
| 5 | **Logistics Integration** | Auto-generate reverse pickup shipping label upon approval. |
| 6 | **Support Review Queue** | Admin dashboard for manual review of escalated cases (shows image, AI labels, score). |
| 7 | **Fail-Safe Design** | All API errors route to manual queue — never auto-approve on failure. |

---

<p align="center"><em>— End of Document —</em></p>
