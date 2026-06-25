# 🛠️ Functional Specification Document (FSD)

<table>
<tr><td><strong>Document ID</strong></td><td>FSD-RETURNS-2026-001</td></tr>
<tr><td><strong>Project</strong></td><td>AI-Powered Returns Portal</td></tr>
<tr><td><strong>Version</strong></td><td>1.0 — Final</td></tr>
<tr><td><strong>Date</strong></td><td>June 14, 2026</td></tr>
<tr><td><strong>Author</strong></td><td>Nilesh — Lead Business Analyst</td></tr>
<tr><td><strong>Reviewed By</strong></td><td>Karan Malhotra — Chief Technology Officer</td></tr>
<tr><td><strong>Audience</strong></td><td>Development team, QA team, Technical Project Manager</td></tr>
</table>

---

## Table of Contents

1. [System Overview & Scope](#1-system-overview--scope)
2. [System Architecture](#2-system-architecture)
3. [Image Recognition API Specification](#3-image-recognition-api-specification)
4. [Business Rules & Decision Logic](#4-business-rules--decision-logic)
5. [Shopify Webhook Integration](#5-shopify-webhook-integration)
6. [Data Model](#6-data-model)
7. [Error Handling & Resilience](#7-error-handling--resilience)
8. [Non-Functional Requirements](#8-non-functional-requirements)
9. [Traceability to Business Requirements](#9-traceability-to-business-requirements)

---

## 1. System Overview & Scope

### 1.1 Purpose
The **AI-Powered Returns Portal** automates the validation of customer returns using computer vision analysis. It is a customer-facing responsive web application integrated with Shopify (order & refund management) and a custom image recognition microservice (product condition evaluation).

### 1.2 Key System Goals
| # | Goal | Metric |
| :--- | :--- | :--- |
| 1 | Automate standard return processing | ≥ 85% of returns resolved without human intervention |
| 2 | Reduce refund turnaround time | From 3–5 days to < 2 hours for auto-approved returns |
| 3 | Eliminate erroneous refunds | Error rate reduced from ~2% to < 0.1% |
| 4 | Provide escalation path for edge cases | 60–85% confidence range routed to manual review |

---

## 2. System Architecture

### 2.1 High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         SYSTEM BOUNDARY                                │
│                                                                         │
│  ┌──────────────────┐         ┌──────────────────┐                     │
│  │  Customer Portal  │         │  Admin Dashboard  │                     │
│  │  (React SPA)      │         │  (Internal Users)  │                     │
│  └────────┬──────────┘         └────────┬──────────┘                     │
│           │                             │                               │
│           └──────────┬──────────────────┘                               │
│                      │                                                  │
│              ┌───────▼────────┐                                         │
│              │   API Gateway   │                                         │
│              │   (Express.js)  │                                         │
│              └──┬──────────┬──┘                                         │
│                 │          │                                             │
│        ┌────────▼──┐   ┌──▼────────────┐    ┌────────────────────────┐  │
│        │ Returns   │   │ AI Vision     │    │ Notification Service   │  │
│        │ Service   │   │ Engine        │    │ (Email + SMS)          │  │
│        │           │   │ (GCV API)     │    │                        │  │
│        └──┬────────┘   └──────────────┘    └────────────────────────┘  │
│           │                                                             │
│    ┌──────▼──────────┐                                                  │
│    │  PostgreSQL DB   │                                                  │
│    │  (AWS RDS)       │                                                  │
│    └─────────────────┘                                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
           │                              │
  ┌────────▼────────────┐      ┌──────────▼──────────────┐
  │  EXTERNAL: Shopify  │      │  EXTERNAL: Logistics    │
  │  Admin API +        │      │  Provider API           │
  │  Refund Webhooks    │      │  (Delhivery / Shiprocket)│
  └─────────────────────┘      └─────────────────────────┘
```

### 2.2 Technology Stack

| Layer | Technology | Justification |
| :--- | :--- | :--- |
| Frontend | React 18 (SPA) | Component-based; fast rendering; Shopify Polaris compatible |
| Backend | Node.js + Express | Lightweight; async I/O for image upload handling |
| Database | PostgreSQL (AWS RDS) | Relational; ACID compliance for refund records |
| AI Engine | Google Cloud Vision API | Pre-trained; 99%+ accuracy on object/tag detection |
| Hosting | AWS (EC2 + S3 for images) | Existing infrastructure; India region (ap-south-1) |
| Payment | Razorpay (via Shopify) | Already integrated in Shopify store |

---

## 3. Image Recognition API Specification

### 3.1 Endpoint Details

| Property | Value |
| :--- | :--- |
| **Method** | `POST` |
| **Route** | `/api/v1/returns/inspect-image` |
| **Content-Type** | `multipart/form-data` |
| **Authentication** | Bearer token (JWT) |
| **Rate Limit** | 100 requests/minute per IP |

### 3.2 Request Parameters

| Parameter | Type | Required | Validation Rules |
| :--- | :--- | :--- | :--- |
| `order_id` | String | ✅ | Must match existing Shopify order; format: `ORD-YYYY-NNNN` |
| `sku` | String | ✅ | Must match an item SKU within the specified order |
| `return_reason` | String | ✅ | One of: `wrong_size`, `wrong_color`, `defective`, `not_as_described`, `changed_mind` |
| `image_file` | File (binary) | ✅ | **JPEG or PNG only**; max file size **5MB**; min resolution 640×480px |

### 3.3 Success Response (HTTP 200)

```json
{
  "request_id": "req-987654321-abc",
  "order_id": "ORD-2026-9988",
  "sku": "APP-FASH-M-09",
  "analysis_timestamp": "2026-06-25T07:12:00Z",
  "evaluation": {
    "condition_score": 92.4,
    "confidence_threshold": 85.0,
    "detected_tags": [
      {
        "label": "price_tag_attached",
        "confidence": 0.98
      },
      {
        "label": "no_visible_stains",
        "confidence": 0.95
      },
      {
        "label": "unworn",
        "confidence": 0.91
      }
    ],
    "detected_anomalies": []
  },
  "processing_outcome": {
    "recommended_action": "APPROVE",
    "route_to_support": false,
    "rejection_reason_code": null
  }
}
```

### 3.4 Error Responses

| HTTP Code | Error Code | Description | Client Action |
| :--- | :--- | :--- | :--- |
| `400` | `INVALID_FILE_FORMAT` | Uploaded file is not JPEG or PNG | Display: "Please upload a JPEG or PNG image." |
| `400` | `FILE_TOO_LARGE` | File exceeds 5MB limit | Display: "Image must be under 5MB. Please compress and retry." |
| `400` | `RESOLUTION_TOO_LOW` | Image resolution below 640×480 | Display: "Image is too small. Please take a clearer photo." |
| `404` | `ORDER_NOT_FOUND` | Order ID does not exist in Shopify | Display: "We couldn't find this order. Please check your Order ID." |
| `408` | `AI_ENGINE_TIMEOUT` | Vision API did not respond within 8 seconds | Route to manual queue (fail-safe) |
| `429` | `RATE_LIMIT_EXCEEDED` | Too many requests from this IP | Display: "Please wait a moment and try again." |
| `500` | `INTERNAL_ERROR` | Unexpected server error | Route to manual queue; log error; alert ops |

---

## 4. Business Rules & Decision Logic

### 4.1 Three-Tier Decision Matrix

| AI Condition Score | Action | System Workflow | Customer Communication |
| :--- | :--- | :--- | :--- |
| **≥ 85.0%** | ✅ **Auto-Approve** | 1. Generate return shipping label (Shiprocket API) <br>2. Trigger Shopify Refund API <br>3. Mark ticket as "Resolved — Auto" <br>4. Log decision with AI labels for audit | **SMS:** "Your return for [SKU] is approved! Refund of ₹[amount] initiated. Pickup label attached." <br>**Email:** Includes prepaid shipping label PDF |
| **60.0% – 84.9%** | ⏳ **Escalate to Support** | 1. Route to Manual Review Queue (admin dashboard) <br>2. Freeze Shopify refund state <br>3. Display image + AI labels + score to support agent <br>4. Agent makes APPROVE or REJECT decision | **Email:** "Your return is being reviewed by our specialists. You'll receive an update within 24 hours." |
| **< 60.0%** | ❌ **Auto-Reject** | 1. Freeze ticket state <br>2. Log rejection reason codes (e.g., `no_tags`, `visible_wear`, `wrong_product`) <br>3. Mark ticket as "Rejected — Auto" | **Email:** "We're unable to approve this return. Reason: [specific reason]. If you believe this is an error, please contact support." |

### 4.2 Threshold Configuration

> ⚡ **Important:** Thresholds are stored as **configurable parameters** in the database — not hard-coded. This allows the operations team to tune thresholds based on real-world data without requiring a code deployment.

| Parameter | Default Value | Adjustable By | Range |
| :--- | :--- | :--- | :--- |
| `auto_approve_threshold` | 85.0 | Admin dashboard | 70.0 – 95.0 |
| `auto_reject_threshold` | 60.0 | Admin dashboard | 40.0 – 70.0 |
| `max_image_size_mb` | 5 | Environment config | 2 – 10 |
| `ai_timeout_seconds` | 8 | Environment config | 5 – 15 |

---

## 5. Shopify Webhook Integration

### 5.1 Refund Trigger Flow

Once the system determines `recommended_action = APPROVE`, the backend sends a refund payload to Shopify:

**Endpoint:** `POST https://{store}.myshopify.com/admin/api/2026-04/orders/{order_id}/refunds.json`  
**Authentication:** Shopify Admin API access token (stored in environment variables; never in source code)

### 5.2 Outbound Refund Payload

```json
{
  "refund": {
    "currency": "INR",
    "notify": true,
    "note": "AI-Portal Auto-Approved Return (ID: req-987654321-abc, Score: 92.4%)",
    "shipping": {
      "full_refund": true
    },
    "refund_line_items": [
      {
        "line_item_id": 10987654321,
        "quantity": 1,
        "restock_type": "return",
        "location_id": 48392019
      }
    ],
    "transactions": [
      {
        "parent_id": "tx_abc123xyz",
        "amount": "2499.00",
        "kind": "refund",
        "gateway": "razorpay"
      }
    ]
  }
}
```

### 5.3 Expected Response (HTTP 201)

```json
{
  "refund": {
    "id": 509562969,
    "order_id": 450789469,
    "created_at": "2026-06-25T07:15:00+05:30",
    "processed_at": "2026-06-25T07:15:02+05:30",
    "note": "AI-Portal Auto-Approved Return (ID: req-987654321-abc, Score: 92.4%)",
    "refund_line_items": [
      {
        "id": 104689539,
        "quantity": 1,
        "line_item_id": 10987654321,
        "subtotal": 2499.00
      }
    ]
  }
}
```

---

## 6. Data Model

### 6.1 Core Entities (ERD Summary)

| Entity | Key Fields | Relationships |
| :--- | :--- | :--- |
| **ReturnRequest** | `request_id` (PK), `order_id`, `sku`, `return_reason`, `status`, `created_at`, `resolved_at` | Has one `ImageAnalysis`; belongs to one `Order` |
| **ImageAnalysis** | `analysis_id` (PK), `request_id` (FK), `image_url`, `condition_score`, `detected_tags` (JSONB), `detected_anomalies` (JSONB), `recommended_action` | Belongs to one `ReturnRequest` |
| **ManualReview** | `review_id` (PK), `request_id` (FK), `reviewer_id`, `decision` (APPROVE/REJECT), `review_notes`, `reviewed_at` | Belongs to one `ReturnRequest` |
| **RefundTransaction** | `refund_id` (PK), `request_id` (FK), `shopify_refund_id`, `amount`, `currency`, `gateway`, `status`, `created_at` | Belongs to one `ReturnRequest` |

### 6.2 Return Request Status Lifecycle

```
SUBMITTED → ANALYZING → [AUTO_APPROVED | ESCALATED | AUTO_REJECTED]
                              │              │
                              │         MANUAL_REVIEW
                              │         ┌────┴────┐
                              │     APPROVED   REJECTED
                              │         │
                              └─────────┤
                                        ▼
                                  REFUND_PROCESSING → REFUND_COMPLETED
                                        │
                                  (If Shopify fails)
                                        ▼
                                  REFUND_PENDING (manual retry)
```

---

## 7. Error Handling & Resilience

| Scenario | System Behaviour | Rationale |
| :--- | :--- | :--- |
| **Unsupported file format** (`.pdf`, `.heic`, `.bmp`) | Intercept at upload; display validation error; refuse submission. Do not send to API. | Prevents unnecessary API calls and server processing |
| **AI engine timeout** (> 8 seconds) | Capture timeout error; log incident; route return to **Escalate** queue. Do NOT auto-approve or auto-reject. | **Fail-safe principle:** on error, always default to human review |
| **AI engine returns malformed response** | Log raw response; route to **Escalate** queue; alert engineering Slack channel | Prevents data corruption from unexpected API changes |
| **Shopify refund API returns 4xx** | Log error; mark refund as "Failed — Client Error"; alert ops; do NOT retry (likely bad data) | Client errors won't resolve with retries |
| **Shopify refund API returns 5xx** | Retry up to **3 times** with exponential backoff (2s → 4s → 8s). If all retries fail: mark as "Pending Refund"; alert ops dashboard; send customer email: "Refund processing delayed — we'll update you shortly." | Server errors are often transient |
| **Shopify refund API returns 429 (rate limit)** | Back off for 60 seconds; retry once; if still 429, queue for batch processing in 15 minutes | Shopify enforces 2 requests/second for refund endpoints |
| **Image upload fails (network error)** | Display: "Upload failed. Please check your connection and try again." Allow retry without re-entering form data. | Preserve user effort; mobile networks are unreliable |

---

## 8. Non-Functional Requirements

| Category | Requirement | Target |
| :--- | :--- | :--- |
| **Response Time** | Image analysis + decision response | ≤ 8 seconds (95th percentile) |
| **Availability** | Portal uptime | 99.5% (excluding scheduled maintenance) |
| **Scalability** | Concurrent return submissions | Support 50 simultaneous uploads |
| **Security** | Image storage | Encrypted at rest (AES-256); auto-deleted after 90 days |
| **Security** | API authentication | JWT tokens; 1-hour expiry; refresh via secure endpoint |
| **Audit** | Decision logging | Every auto-approve/reject decision logged with timestamp, score, labels, and request ID |
| **Data Retention** | Return request records | Retained for 3 years (legal/compliance) |

---

## 9. Traceability to Business Requirements

| Business Requirement (from Discovery) | Functional Specification Section | Coverage |
| :--- | :--- | :--- |
| Self-service portal with Order ID authentication | §3 (API Request Params: `order_id`) | ✅ Covered |
| AI Vision evaluation of product condition | §3 (Image Recognition API) | ✅ Covered |
| 3-tier confidence routing | §4 (Decision Logic Matrix) | ✅ Covered |
| Shopify refund webhook on auto-approval | §5 (Shopify Webhook Integration) | ✅ Covered |
| Logistics integration for return shipping | §4.1 (Auto-Approve workflow: Shiprocket API) | ✅ Covered |
| Manual support review queue | §4.1 (Escalate workflow) | ✅ Covered |
| Fail-safe on API errors | §7 (Error Handling: always route to manual on failure) | ✅ Covered |
| Max 5MB, JPEG/PNG only | §3.2 (Request Params), §7 (Error: unsupported format) | ✅ Covered |

---

<p align="center"><em>— End of Document —</em></p>
