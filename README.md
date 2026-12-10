# E-commerce Order Management & WMS Fulfillment System Design

<!--**Author:** Azalina K. — Systems & Technical Business Analyst  --> 
**Domain:** E-commerce, Order Management (OMS), Payment Gateways, Warehouse Management (WMS)

## 📌 Project Overview
This repository contains system analysis artifacts for an end-to-end e-commerce checkout and warehouse fulfillment flow. The architecture addresses key high-load retail challenges: preventing overselling via soft inventory reservations (15-minute TTL), ensuring payment idempotency, and automating downstream dispatch to a Warehouse Management System (WMS).

---

## 📂 Repository Artifacts
1. **Business Process Model (BPMN 2.0):** [`bpmn-checkout-flow.png`](./bpmn-checkout-flow.png) — Cross-functional workflow between Customer, OMS/Payment Gateway, and WMS.
2. **REST API Specification (OpenAPI 3.0.3):** [`ecommerce-oms-api.yaml`](./ecommerce-oms-api.yaml) — Swagger contract for order creation (`POST /orders`) and payment webhook handling (`POST /webhooks/payment`) ([Swagger UI Preview](./swagger-ui-preview.png)).
3. **Business Process Diagram (BPMN 2.0):** Embedded below.
4. **System Sequence Diagram (UML):** Embedded below.
5. **Product Requirements Document (PRD & User Stories):** [PRD-order-checkout.md](./PRD-order-checkout.md) — Functional specs, order state machine, and edge cases.
---
## 📊 Business Process Diagram (BPMN 2.0)

![BPMN Checkout & Fulfillment Flow](./bpmn-checkout-flow.png)
## 🔄 System Sequence Diagram (Checkout, Payment & WMS Dispatch)

```mermaid
sequenceDiagram
    autonumber
    actor Customer as Customer (Web/Mobile)
    participant OMS as Order Service (OMS)
    participant INV as Inventory Service
    participant PAY as Payment Gateway
    participant WMS as Warehouse (WMS)

    Customer->>OMS: POST /api/v1/orders (Idempotency-Key, cart, address)
    activate OMS
    OMS->>INV: POST /inventory/reserve (order_id, items, ttl=15m)
    activate INV

    alt Out of Stock
        INV-->>OMS: 409 Conflict (insufficient_stock)
        OMS-->>Customer: 409 Conflict ("Item out of stock")
    else Stock Reserved (15 min TTL)
        INV-->>OMS: 200 OK (reservation_id, status: RESERVED)
        deactivate INV
        OMS->>PAY: POST /payments/init (order_id, amount, currency)
        activate PAY
        PAY-->>OMS: 200 OK (payment_url, payment_id)
        deactivate PAY
        OMS-->>Customer: 201 Created (order_id, PENDING_PAYMENT, payment_url)
        deactivate OMS

        Customer->>PAY: Redirect & Complete Payment
        activate PAY

        alt Payment Succeeded
            PAY->>OMS: Webhook: POST /webhooks/payment (status: PAID)
            deactivate PAY
            activate OMS
            OMS->>INV: POST /inventory/commit (reservation_id)
            OMS->>WMS: Publish Event / POST /wms/fulfillment-orders
            OMS-->>Customer: Push/Email: Order Paid & Sent to Warehouse
            deactivate OMS
        else Payment Failed or 15m Timeout
            PAY-->>OMS: Webhook: FAILED / Cron Timeout
            activate OMS
            OMS->>INV: POST /inventory/release (reservation_id)
            OMS-->>Customer: Push/Email: Order Cancelled
            deactivate OMS
        end
    end
```

---

## 🛠 Key Architectural & Analytical Decisions
* **Oversell Prevention (Soft Reservation):** Inventory is soft-locked for 15 minutes (`ttl=900s`) upon checkout initiation and automatically released if payment fails or times out.
* **Idempotency:** `POST /orders` enforces a mandatory `Idempotency-Key` header to prevent duplicate orders during mobile network retries.
* **Webhook Security:** Incoming payment status updates (`POST /webhooks/payment`) are validated via `X-Webhook-Signature` (HMAC-SHA256) before triggering WMS fulfillment.
