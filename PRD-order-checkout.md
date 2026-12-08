# PRD: E-commerce Checkout, Inventory Reservation & WMS Fulfillment Dispatch

**Document Status:** Approved for Development  
**Author:** Azalina K. — Systems & Technical Business Analyst  
**Version:** 1.0  
**Related Artifacts:**  
* Business Process Diagram: [`bpmn-checkout-flow.png`](./bpmn-checkout-flow.png)  
* OpenAPI Specification: [`ecommerce-oms-api.yaml`](./ecommerce-oms-api.yaml)  

---

## 1. Business Goal & Context
When customers proceed to checkout in the web/mobile storefront, the platform must prevent overselling high-demand SKUs while ensuring seamless payment processing and automated order dispatch to the Warehouse Management System (WMS). 

**Key Objectives:**
* Eliminate overselling by applying a 15-minute soft inventory lock during payment.
* Automatically release unpurchased stock if a payment fails or times out.
* Ensure reliable, idempotent order handoff from OMS to WMS upon payment confirmation.

---

## 2. User Story & Acceptance Criteria

### US-101: Soft Inventory Reservation & Payment Initiation at Checkout
> **As a** registered customer,  
> **I want** my selected cart items to be temporarily reserved while I complete my online payment,  
> **So that** the items do not sell out mid-transaction and my order is immediately sent to the warehouse once paid.

#### Acceptance Criteria (Gherkin)
* **Scenario 1: Successful checkout and payment**
  * **Given** a customer has valid items in their cart that are available in `Inventory Service`,
  * **When** the customer submits the order (`POST /api/v1/orders`) with a valid `Idempotency-Key`,
  * **Then** the system places a 15-minute soft reservation (`ttl=900s`), creates the order in `PENDING_PAYMENT` status, and returns a `payment_url`.
  * **And** once the Payment Gateway sends a verified `PAID` webhook, the order transitions to `PAID` -> `SENT_TO_WMS`, inventory is permanently committed, and a fulfillment task is dispatched to WMS.

* **Scenario 2: Insufficient stock at checkout**
  * **Given** one or more items in the customer's cart no longer have sufficient available-to-sell (ATS) quantity,
  * **When** the customer submits the order,
  * **Then** the system rejects the request with HTTP `409 Conflict` (`INSUFFICIENT_STOCK`), returns the list of unavailable SKUs, and does not create an order.

* **Scenario 3: Payment failure or 15-minute timeout**
  * **Given** an order is in `PENDING_PAYMENT` status with an active inventory reservation,
  * **When** the Payment Gateway returns a `FAILED` webhook OR 15 minutes elapse without payment confirmation,
  * **Then** the system calls `POST /inventory/release` to return stock to ATS, updates the order status to `CANCELLED`, and notifies the customer.

---

## 3. Order Lifecycle & State Machine

| Status | Description | Trigger / Transition Event | Next Possible Statuses |
| :--- | :--- | :--- | :--- |
| **`PENDING_PAYMENT`** | Order created; stock soft-locked for 15 min; awaiting customer payment. | `POST /orders` succeeds (`201 Created`). | `PAID`, `CANCELLED` |
| **`PAID`** | Payment confirmed via verified Payment Gateway webhook. | `POST /webhooks/payment` (`status: PAID`) + valid HMAC signature. | `SENT_TO_WMS` |
| **`SENT_TO_WMS`** | Inventory deduction committed; fulfillment task transmitted to WMS. | Successful commit in Inventory Service & event published to WMS. | `PACKED`, `CANCELLED` *(exception)* |
| **`PACKED`** | Warehouse staff picked and packed all items in WMS. | Inbound status update from WMS (`ORDER_PACKED`). | `SHIPPED` |
| **`SHIPPED`** | Parcel handed over to last-mile courier carrier. | Inbound status update from WMS (`ORDER_SHIPPED`). | `DELIVERED` |
| **`CANCELLED`** | Terminal state. Soft reservation released; order will not be fulfilled. | Payment `FAILED` webhook OR 15-minute TTL expiration cron job. | *(None — Terminal)* |

---

## 4. Edge Cases & Error Handling Rules

1. **Concurrency / Race Condition (Last Item in Stock):**
   * *Case:* Two customers click "Place Order" for the last remaining unit (`qty = 1`) at the exact same millisecond.
   * *Rule:* `Inventory Service` must execute atomic locking (e.g., Redis distributed lock or `SELECT ... FOR UPDATE` in PostgreSQL). The first request receives `200 OK`; the second immediately receives `409 Conflict`.
2. **Duplicate Payment Webhooks (At-Least-Once Delivery):**
   * *Case:* Due to network latency, the Payment Gateway sends the same `PAID` webhook (`event_id: evt_33910293`) twice.
   * *Rule:* OMS must deduplicate incoming webhooks by `event_id`. If the event was already processed, OMS returns `200 OK` (`ACKNOWLEDGED`) without triggering duplicate WMS dispatch or stock commits.
3. **Late Payment After 15-Minute Timeout:**
   * *Case:* Customer leaves the payment tab open, the 15-minute timer expires (order moves to `CANCELLED` and stock is released), and the customer completes payment at minute 17.
   * *Rule:* If the order is already `CANCELLED` when the `PAID` webhook arrives, OMS must not send the order to WMS. Instead, OMS flags the transaction for automated refund via Payment Gateway API and notifies customer support.
4. **Network Retry on Order Creation:**
   * *Case:* Mobile client loses connectivity right after sending `POST /orders` and retries the request.
   * *Rule:* OMS checks the `Idempotency-Key` header. If a matching key exists within 24 hours, OMS returns the original `201 Created` payload (`order_id` and `payment_url`) without creating a duplicate order.

---

## 5. Non-Functional Requirements (NFRs)
* **Security:** All incoming webhooks must be authenticated via `X-Webhook-Signature` (HMAC-SHA256). Raw cardholder data must never touch OMS servers (PCI DSS scope isolation).
* **Performance:** `POST /orders` response time must not exceed **500 ms (p95)** excluding external Payment Gateway latency.
* **Observability:** All cross-service calls (`OMS -> Inventory`, `OMS -> Payment`, `OMS -> WMS`) must propagate a unified `X-Correlation-ID` header for distributed tracing.
