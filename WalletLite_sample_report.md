# Wallet-Lite API — Sample System Testing Report

> **Working template:** Replace every `[placeholder]` with your team's information and real Postman observations. This report is a test-design example based on `api-references.md` and `business-rules.md`. It does **not** claim that the API was executed or that any defect was found. Do not submit expected results as actual results.

## Team Information

| Field | Details |
|---|---|
| Course / Assignment | System Testing — Wallet-Lite API |
| Team members | [Name — Student ID] |
| Test environment / Base URL | [Course-provided base URL] |
| Test execution date | [YYYY-MM-DD] |
| Tester(s) | [Names] |
| Postman collection | `[StudentIDs]_SystemTesting.json` |

## 1. Test Plan

### 1.1 Objective and scope

The objective is to verify the Wallet-Lite API's externally observable behaviour for customer, agent, merchant and admin workflows. Testing covers authentication, wallet access, money movement, fees and commissions, limits, PIN protection, idempotency, ledger consistency, payment-request lifecycles, refunds, disputes, KYC, administrative actions, filtering, authorization and boundary conditions.

The API reference is the source for endpoint contracts and response codes. The business-rules document is the source for the wallet-wide rules applied across relevant endpoints. The report records tests and outcomes; it does not reproduce the full API specification.

### 1.2 Test setup and test data

Use only the team's assigned environment and its assigned `X-STQA-Key`. Keep that key private. All amounts below are integer poisha (`100` poisha = `1` BDT).

Prepare independent accounts and record their IDs/phones securely in the team's local test-data sheet:

| Alias | Role | Initial state / purpose |
|---|---|---|
| C1 | Customer | Active, BASIC, known PIN, sufficient balance |
| C2 | Customer | Active, BASIC, known PIN; transfer recipient / payer |
| C3 | Customer | Active; ownership and access-control negative tests |
| A1 | Agent | Active, known PIN, float loaded |
| M1 | Merchant | Active, known PIN, receives merchant payments and refunds |
| ADM | Admin | Seeded test admin account; admin-only actions |
| S1 | Customer | Suspended account for suspended-user checks |

Create separate data for tests that change state (PIN lockout, KYC status, request lifecycle, dispute lifecycle, refund totals, reversals). Reset the team database only when a clean test database is intentionally required; reset deletes test data.

### 1.3 Common test rules and expected invariants

| Rule area | Expected behaviour to verify |
|---|---|
| Money representation | Amounts are positive integer poisha; reject zero, negative, decimal and non-numeric values where a positive integer is required. |
| Double-entry ledger | Each transaction's ledger entries sum to zero; wallet and system-account money is conserved. |
| Send fee | `round-half-up(amount × 1%)`, bounded by 500–2,500 poisha. Sender debit = amount + fee. |
| Cash-in | Customer fee is zero; agent commission = `round-half-up(amount × 0.5%)`. Agent float is debited by amount; customer is credited by amount. |
| Cash-out | Fee = `round-half-up(amount × 1.5%)`, bounded by 1,000–5,000 poisha. Agent commission = `floor(fee × 70 / 100)`. Customer debit = amount + fee. |
| Merchant payment | Merchant fee = `min(round-half-up(amount × 1%), 10,000)`. Customer debit = amount; merchant net credit = amount − merchant fee. |
| Customer tiers | BASIC: per outgoing 500,000; daily 1,000,000; monthly 3,000,000; max wallet 2,500,000 poisha. FULL: 2,500,000; 5,000,000; 20,000,000; max wallet 50,000,000 poisha. |
| Limit usage | Limits apply to completed sends, cash-outs and merchant payments. Usage follows Dhaka calendar days/months. Cash-in, refunds and reversals do not count as outgoing usage. |
| PIN | Money movement, refunds, payment acceptance and PIN changes require the acting user's 5-digit PIN. Three consecutive wrong attempts lock the PIN for 30 minutes; a correct PIN clears the counter. |
| Idempotency | Required on endpoints marked in the API reference. Key length 8–64 characters; per-user retention 24 hours. Same successful replay returns original result and `Idempotent-Replayed: true`; changed request with same key returns 409. |
| Permissions | Users see only their own wallet/statement and permitted transactions/requests. Role restrictions and suspended-account rules must be enforced. |
| Concurrency | Concurrent balance, limit, refund and idempotency operations must not overspend, exceed limits, duplicate a payment or lose fee-return amounts. |
| Time boundaries | Test exact expiry/window boundaries using the test clock where enabled; do not assume server time. |

**Fee calculation examples to use as arithmetic checks (default configuration):**

- Send of 150,050 poisha: 1% = 1,500.5, rounded half up to **1,501** poisha.
- Cash-in of 100,100 poisha: 0.5% = 500.5, rounded half up to **501** poisha commission.
- Cash-out of 100,000 poisha: 1.5% = **1,500** fee; agent share = floor(1,500 × 70%) = **1,050**.
- Merchant payment of 10,050 poisha: 1% = 100.5, rounded half up to **101** merchant fee.

Environment variables may override default fee/limit values. Confirm the environment configuration before treating a different configured value as a defect.

### 1.4 Endpoint test specifications

For each row, execute the positive test and the relevant negative/boundary tests. Expected status codes below follow the API reference. “Check” means inspect both the response and resulting state using permitted read endpoints / test-state endpoint.

| Endpoint | Test inputs / choices | Expected response and status | Business-rule checks |
|---|---|---|---|
| `GET /_internal/health` | No application token; assigned gateway access key | Healthy status and version; **200** | Service availability. |
| `POST /_internal/reset-database` | No body; only when clean reset is intended | Reset confirmation; **200** | Confirm seeded admin/system accounts restored and test data cleared. Destructive test-only endpoint. |
| `GET /_internal/db-state` | No application token; assigned gateway access key | Snapshot arrays; **200** | Use to verify users, wallets, system accounts, transactions, ledger, requests, disputes and KYC state. |
| `POST /_internal/clock` | Valid timezone ISO timestamp; `null`; malformed timestamp | Clock set/cleared **200**; invalid timestamp **400** | Use controlled time for expiry, 7-day dispute, 30-day refund, 24-hour reversal and date-based limits. Test endpoint only. |
| `POST /auth/register` | Valid customer/agent/merchant; missing field; invalid role; malformed phone; short password; invalid PIN; duplicate email/phone | Valid registration **201**; invalid fields **400**; duplicate **409** | New customer starts BASIC/unverified; wallet starts at zero for customer, agent and merchant. |
| `POST /auth/login` | Valid credentials; missing fields; unknown email; wrong password | Valid **200**; missing **400**; invalid credentials **401** | Suspended users can log in; verify JWT is issued and protected routes accept it. |
| `GET /me` | Valid token; missing/invalid token | User object **200**; missing token **401** | Returned identity/role/status matches authenticated account. |
| `POST /me/pin` | Correct current PIN/new 5-digit PIN; missing field; invalid/same PIN; wrong current PIN; locked PIN | Success **200**; validation **400**; PIN errors/lockout **401/403** per reference | Shared PIN failure counter; successful correct PIN clears counter; verify new PIN works and old PIN fails. |
| `GET /wallet` | Customer BASIC, customer FULL, agent, merchant, admin, no token | Wallet and limits **200**; no token **401**; admin **403** | Tier/limit values correct; agent/merchant `maxBalance` is null; compare usage to completed outgoing transactions. |
| `GET /wallet/statement` | Own statement; `sort_by=asc/desc`; valid and invalid filters; another user's data attempt; admin | Own entries **200**; no token **401**; admin **403**; invalid query **400** | Oldest-first balanceAfter chain reconciles with debit/credit amounts; no other user's entries exposed. |
| `POST /transactions/send` | Customer to customer; amount 1,000 minimum; fee boundaries; invalid recipient; wrong role/PIN; limit/balance edge; replay key | Success **201**; endpoint errors per reference; shared checks apply | Sender fee 1% bounded 500–2,500; ledger balances; recipient balance cap; outgoing limits; suspended sender/recipient; idempotency. |
| `POST /transactions/cash-in` | Agent to active customer; commission rounding; insufficient float; wrong role; suspended customer; customer near max balance | Success **201**; invalid target/role/balance errors per reference | Customer pays no fee; agent commission 0.5%; float debited; customer max-balance enforced; outgoing limits skipped. |
| `POST /transactions/cash-out` | Customer to agent; fee min/max and rounding; wrong role; invalid/suspended agent; insufficient balance | Success **201**; failures per reference | Customer fee 1.5%, bounded 1,000–5,000; agent gets 70% rounded down; customer debit amount + fee. |
| `POST /transactions/merchant-payment` | Customer to merchant; fee and cap; wrong role; invalid/suspended merchant; insufficient balance | Success **201**; failures per reference | Merchant fee 1%, capped 10,000; customer debit amount; merchant net credit amount − fee; outgoing limit and ledger checks. |
| `GET /transactions` | Customer/agent/merchant own list; admin list; sort/filter; invalid filter | Array **200**; no token **401**; invalid query **400** | Non-admin sees only transactions where they are sender or receiver; verify filtering and sort order. |
| `GET /transactions/:id` | Participant, non-participant, admin, missing ID, no token | Transaction with permitted ledger/timeline **200**; non-owner **403**; missing **404**; no token **401** | Non-admin ledger entries limited to their own account; admin can see all. |
| `GET /transactions/:id/timeline` | Participant/non-participant/admin; sort/filter; invalid query | Timeline **200**; access/not-found errors as transaction detail; invalid query **400** | Chronological default; event ordering and visibility correct. |
| `POST /transactions/:id/refund` | Receiving merchant; partial then final refund; 100 minimum; over-refund; wrong merchant; non-merchant payment; reversed/old transaction; insufficient merchant funds | Success **201**; failures per reference | Customer receives exact refund amount; fee return uses floor for partial and remainder on final refund; total fee returned equals original merchant fee; refund does not reduce limit usage; original transaction/timeline updated. |
| `POST /payment-requests` | Customer/merchant requester; customer payer; min amount 1,000; expiry 5–1,440; invalid/self/suspended payer; 10 pending limit | Pending request **201**; failures **400/403/404/409** as specified | `expiresAt` correct; payer must be customer; requester and payer roles/ownership respected. |
| `GET /payment-requests` | Requester, payer, admin; sort/filter; unrelated user | Array **200**; no token **401**; invalid query **400** | Customer/merchant sees requests where they are requester or payer; admin sees all; status reflects expiry at request time. |
| `GET /payment-requests/:id` | Requester, payer, admin, unrelated user, missing ID | Request **200**; unauthorized **403**; missing **404**; no token **401** | Only requester, payer or admin can view. |
| `POST /payment-requests/:id/accept` | Payer with correct PIN; wrong user/role; expired; accepted/declined; duplicate/concurrent accepts; idempotency replay | Resulting transaction **201**; role/owner **403**; missing/expired/final state **400/404/409** per reference | Runs send or merchant-payment rules for exact request amount; PIN/idempotency/limits/fees apply; only one transaction for concurrent accepts. |
| `POST /payment-requests/:id/decline` | Payer; non-payer; wrong role; expired/already final; missing ID | Declined request **200**; errors **401/403/404/409** | Payer only; no PIN/idempotency key; lifecycle moves pending → declined only. |
| `POST /disputes` | Customer disputes own eligible merchant payment; valid reason; invalid reason; non-owner; old/reversed/fully refunded/already disputed transaction | Dispute opened **201**; errors per reference | Only merchant payments; 7-day window inclusive at exactly 7×24h; one dispute per transaction; timeline event added. |
| `GET /disputes` | Customer, merchant, admin; filters/sort; unrelated user | Array **200**; no token **401**; invalid query **400** | Customer/merchant sees disputes where they are party; admin sees all. |
| `GET /disputes/:id` | Customer, merchant, admin, unrelated user, missing ID | Dispute **200**; unauthorized **403**; missing **404** | Only dispute parties/admin can view. |
| `POST /kyc` | Customer with valid fullName/NID/DOB; age boundary; malformed NID/date; duplicate NID; repeat submission | Submitted **201**; validation **400**; duplicate/state **409**; role **403** | 18 or older on Dhaka date; NID 10/13/17 digits; full name 2–100 chars; status becomes submitted. |
| `GET /kyc` | Customer with/without submission; agent/merchant/admin; no token | Latest submission **200**; no submission **404**; wrong role **403**; no token **401** | Customer-only and returns latest own submission. |
| `GET /admin/kyc` | Admin; non-admin; no token; filters/sort/invalid query | Array **200**; non-admin **403**; no token **401**; invalid query **400** | Admin-only listing; filtering matches allowed fields. |
| `POST /admin/kyc/:userId/approve` | Admin approves submitted KYC; unknown user; already reviewed | Verified submission **200**; missing **404**; wrong state **409** | User `kycStatus=verified`, tier becomes FULL; confirm FULL limits on `/wallet`. |
| `POST /admin/kyc/:userId/reject` | Admin with 1–200 char reason; missing reason; unknown user; wrong state | Rejected submission **200**; missing reason **400**; missing user **404**; wrong state **409** | `rejectionReason` stored; user status rejected and tier remains BASIC; rejected user may resubmit per lifecycle. |
| `POST /admin/agents/:id/float` | Admin loads positive amount; non-agent; unknown user; amount above FLOAT_POOL | Float-load transaction **201**; invalid amount/target/pool errors **400/404** | FLOAT_POOL decreases and agent wallet increases equally; ledger balances. |
| `POST /admin/users/:id/status` | Admin suspends/reactivates customer/agent/merchant; invalid status; admin target; same status | User **200**; invalid **400**; missing **404**; already same **409** | Suspended users cannot initiate money movement; money cannot be sent to suspended recipient; login remains possible. |
| `POST /admin/transactions/:id/reverse` | Admin reverses eligible send/cash-in/cash-out/merchant payment; at 24h boundary; old; already reversed; refunded; credited party spent funds | Reversal **201**; errors **400/404/409** | Fees/commissions mirrored; original status reversed; ledger conserves money; usage no longer counts; reversal blocked if any refund or credited party cannot cover debit. |
| `POST /admin/disputes/:id/review` | Admin reviews opened dispute; missing/already reviewed | Updated dispute **200**; missing **404**; wrong state **409** | Lifecycle opened → under_review; non-admin rejected by common admin authorization. |
| `POST /admin/disputes/:id/resolve` | Admin refund partial/full or reject; invalid decision/amount/note; wrong state; merchant insufficient funds | Resolved dispute **200**; validation/state/funds errors per reference | Refund follows refund fee-return formula; admin is actor; no PIN/idempotency; partial refund closes dispute; rejection stores note; failure leaves dispute under_review and unchanged. |

### 1.5 Cross-endpoint scenario coverage

1. **Customer-to-customer send:** register/login C1 and C2 → fund C1 through permitted test setup → send → inspect `/wallet`, `/wallet/statement`, `/transactions/:id`, and database state. Reconcile fee and all ledger entries.
2. **Agent cash-in / customer cash-out:** load A1 float as admin → cash-in to C1 → cash-out from C1 through A1 → reconcile commission, fees, float and balances.
3. **Merchant payment and refund:** C1 pays M1 → M1 makes a partial refund → M1 makes final refund → verify cumulative `feeReturned`, customer receipt, merchant net debit, original `refundedAmount` and timeline.
4. **Payment request lifecycle:** create request → inspect as requester and payer → accept once; separately create another request and decline; use fake clock to test expiry exactly at `expiresAt`.
5. **KYC upgrade:** C1 submits KYC → ADM approves → confirm FULL tier and changed limits. Separate path: reject → confirm BASIC remains → resubmit.
6. **Dispute lifecycle:** customer opens eligible dispute → admin reviews → resolve by refund and separately by rejection; verify dispute state, refund transaction and timeline.
7. **Reversal:** admin reverses eligible transaction within 24 hours → verify mirrored ledger and original status; repeat after window and after refund to verify rejection.
8. **Concurrency:** send two simultaneous requests near balance/limit boundary; concurrently accept one payment request with different keys; concurrently issue partial refunds. Verify no duplicate transaction, overspend, over-refund or ledger imbalance.

## 2. Test Cases

> The following are **test-case specifications**, not execution results. After running them, add the real response status, response summary and last six digits of `_lab.requestId`. Never mark a test Pass/Fail until it has actually been executed.

| ID | Short Title | Endpoint | Pre-conditions | Steps | Expected Status Code + Result | Actual Status Code + Result | Verdict |
|---|---|---|---|---|---|---|---|
| TC-001 | Register valid customer | `POST /auth/register` | Unique email/phone | Submit valid customer body and 5-digit PIN | 201; active BASIC customer, unverified | Not run | Not run |
| TC-002 | Reject invalid phone | `POST /auth/register` | Unique email | Submit phone with invalid format | 400; phone validation error | Not run | Not run |
| TC-003 | Login valid account | `POST /auth/login` | Registered active user | Submit correct email/password | 200; JWT token returned | Not run | Not run |
| TC-004 | Reject missing token | `GET /wallet` | None | Call without Bearer token | 401; Missing token | Not run | Not run |
| TC-005 | Verify BASIC wallet limits | `GET /wallet` | C1 BASIC | Call with C1 token | 200; BASIC limits match rule table | Not run | Not run |
| TC-006 | Block admin wallet access | `GET /wallet` | ADM token | Call endpoint | 403; admin has no wallet | Not run | Not run |
| TC-007 | Send with valid PIN and fee | `POST /transactions/send` | C1 funded; C2 active; fresh idempotency key | Send 150050 poisha with valid PIN | 201; fee 1501 poisha; sender debit 151551 | Not run | Not run |
| TC-008 | Reject send below minimum | `POST /transactions/send` | C1 token; fresh key | Send 999 poisha | 400; amount must be at least 1000 | Not run | Not run |
| TC-009 | Reject send to suspended customer | `POST /transactions/send` | Recipient S1 suspended | Send to S1 phone | 400; recipient suspended | Not run | Not run |
| TC-010 | Same-key replay is idempotent | `POST /transactions/send` | First request succeeded; same user/key/body | Repeat identical request | Original result; `Idempotent-Replayed: true`; no second transaction | Not run | Not run |
| TC-011 | Different body with same key | `POST /transactions/send` | Key already used by same user | Reuse key with different amount/body | 409; no second transaction | Not run | Not run |
| TC-012 | Cash-in commission rounding | `POST /transactions/cash-in` | A1 has float; C1 below max balance | Cash-in 100100 poisha | 201; fee 0; commission 501 poisha | Not run | Not run |
| TC-013 | Cash-in does not consume outgoing limit | `POST /transactions/cash-in` | Customer near outgoing limit | Perform cash-in and inspect usage | 201; outgoing usage unchanged | Not run | Not run |
| TC-014 | Cash-out fee and agent share | `POST /transactions/cash-out` | C1 funded; A1 active | Cash-out 100000 poisha | 201; fee 1500; agent commission 1050 | Not run | Not run |
| TC-015 | Merchant fee rounding | `POST /transactions/merchant-payment` | C1 funded; M1 active | Pay 10050 poisha | 201; merchantFee 101; customer debit 10050; merchant net credit 9949 | Not run | Not run |
| TC-016 | Statement balance chain | `GET /wallet/statement` | C1 has multiple ledger entries | Request `sort_by=asc`; reconcile each entry | 200; every balanceAfter follows previous balance ± entry amount | Not run | Not run |
| TC-017 | Prevent other-user statement access | `GET /wallet/statement` | C1 and C2 tokens | Call with C1 token; confirm no C2 entries | 200; only C1 ledger entries | Not run | Not run |
| TC-018 | Payment request expires at boundary | `POST /payment-requests/:id/accept` | Pending request; fake clock set to expiresAt | Attempt accept at `now == expiresAt` | 409; payment request has expired | Not run | Not run |
| TC-019 | Concurrent accept creates one payment | `POST /payment-requests/:id/accept` | One pending request; payer token/PIN | Send two simultaneous accepts with different keys | One 201 transaction; other 409; exactly one transaction exists | Not run | Not run |
| TC-020 | Reject duplicate dispute | `POST /disputes` | Existing dispute for same merchant payment | Submit another dispute for same transaction | 409; dispute already exists | Not run | Not run |
| TC-021 | KYC age boundary | `POST /kyc` | Customer; DOB exactly 18 years before Dhaka current date | Submit valid NID/name/DOB | 201; status submitted | Not run | Not run |
| TC-022 | KYC approval upgrades tier | `POST /admin/kyc/:userId/approve` | Submitted KYC; ADM token | Approve then GET `/wallet` | 200; KYC verified and tier FULL | Not run | Not run |
| TC-023 | Refund final fee remainder | `POST /transactions/:id/refund` | Merchant payment 10050, fee 101; first refund 3333 returned 33 | Refund remaining 6717 | 201; feeReturned 68; total returned fee exactly 101 | Not run | Not run |
| TC-024 | Reversal restores original position | `POST /admin/transactions/:id/reverse` | Eligible transaction within 24h; credited account has funds | Reverse and inspect wallets/ledger | 201; mirrored ledger; original status reversed; balances/fees restored | Not run | Not run |
| TC-025 | Reject reversal after refund | `POST /admin/transactions/:id/reverse` | Original merchant payment has `refundedAmount > 0` | Attempt reversal | 409; transaction has refunds and cannot be reversed | Not run | Not run |
| TC-026 | Suspended user cannot move money | Any applicable money-movement endpoint | S1 suspended and logged in | Attempt money movement | Rejected; no transaction or ledger mutation | Not run | Not run |

### 2.1 Test execution record

For every executed request, record:

- Full request method, URL, query parameters, headers (redact `X-STQA-Key`, password, PIN and Bearer token in report screenshots).
- Sanitized request body and response body.
- HTTP status code and response time if useful.
- `_lab.requestId`; use its last six digits as the test-case ID if following the assignment convention.
- Relevant before/after wallet balances, transaction IDs, ledger entries and state.
- Postman collection request name matching the test-case ID.

## 3. Defect Reports

**No defects are asserted in this sample.** Add a defect only after reproducing an observed mismatch against the API reference/business rules.

### Defect template

#### Defect [last six digits of `_lab.requestId`]

| Field | Details |
|---|---|
| ID | [Last 6 digits of `_lab.requestId`] |
| Title | [Short, specific statement of observed incorrect behaviour] |
| Severity | [Critical / High / Medium / Low — explain impact] |
| Endpoint | [HTTP method and endpoint] |
| Test Case No. | [TC-ID] |
| Environment | [Environment/build/date] |
| Request ID | [Full `_lab.requestId`, if permitted] |
| Flag | [Root cause / cascading / duplicate / independent] |

**Pre-conditions**
1. [Account role/status/tier and starting balance.]
2. [Required prior transaction or lifecycle state.]

**Steps to Reproduce**
1. [Login as the relevant role.]
2. [Send the exact sanitized request; include method, path, query, relevant headers and body.]
3. [Inspect response and verify state using the relevant read endpoint.]

**Expected:** [Exact expected status, response fields, fee/commission, balances, ledger or lifecycle state. Cite the applicable business rule.]

**Actual:** [Exact observed status and response/state. Include requestId and evidence.]

**Impact:** [What user/account/money/state is affected.]

**Evidence:** [Postman request/response name, screenshot or exported collection item.]

**Reproducibility:** [e.g. 3/3 attempts, with setup conditions.]

> Do not report a defect when the only difference is an environment-variable override. Confirm the configured fee/limit values first. Do not report an expected error response as a defect.

## 4. Individual Reflections

> One short paragraph per team member; keep the combined section to approximately one page.

**[Member Name — Student ID]:** I was responsible for [endpoints/scenarios]. I prepared and executed [number] test cases covering [positive, negative, boundary, authorization, fee/limit, concurrency etc.]. I verified results using [Postman / state inspection / ledger reconciliation]. My main contribution was [specific contribution], and I learned [brief reflection].

**[Member Name — Student ID]:** I was responsible for [endpoints/scenarios]. I prepared and executed [number] test cases covering [areas]. I verified [specific behaviours] and documented [reproducible defects or confirmed outcomes]. My main contribution was [specific contribution], and I learned [brief reflection].

**[Member Name — Student ID]:** I was responsible for [endpoints/scenarios]. I prepared and executed [number] test cases covering [areas]. I contributed to [collection automation / test data / evidence / defect reproduction]. My main contribution was [specific contribution], and I learned [brief reflection].

## 5. Coverage Summary

Complete this table after execution.

| Coverage area | Planned | Executed | Passed | Failed | Blocked / Not run |
|---|---:|---:|---:|---:|---:|
| Authentication and registration | [ ] | [ ] | [ ] | [ ] | [ ] |
| Wallet and statement | [ ] | [ ] | [ ] | [ ] | [ ] |
| Send / cash-in / cash-out / merchant payment | [ ] | [ ] | [ ] | [ ] | [ ] |
| Fees, commissions, limits and ledger | [ ] | [ ] | [ ] | [ ] | [ ] |
| PIN and idempotency | [ ] | [ ] | [ ] | [ ] | [ ] |
| Payment requests | [ ] | [ ] | [ ] | [ ] | [ ] |
| Refunds and reversals | [ ] | [ ] | [ ] | [ ] | [ ] |
| Disputes | [ ] | [ ] | [ ] | [ ] | [ ] |
| KYC | [ ] | [ ] | [ ] | [ ] | [ ] |
| Admin and permissions | [ ] | [ ] | [ ] | [ ] | [ ] |
| Filtering, boundary and concurrency | [ ] | [ ] | [ ] | [ ] | [ ] |

## 6. Submission Checklist

- [ ] Report contains actual test execution results, not only planned expectations.
- [ ] Every reported defect is reproducible and has request/response evidence.
- [ ] Test-case and defect IDs use the agreed `_lab.requestId` convention.
- [ ] Postman collection includes runnable requests and the assertions used.
- [ ] Collection execution reproduces every defect described in this report.
- [ ] Secrets (`X-STQA-Key`, passwords, PINs, JWTs) are not exposed in report evidence.
- [ ] Team reflections are included.
- [ ] ZIP and internal filenames follow the exact naming format announced by the instructor.

## References

- `api-references.md` — Wallet-Lite API endpoint contracts, request/response examples, status codes and shared validation order.
- `business-rules.md` — Money/fee rules, customer limits, PIN/idempotency requirements, lifecycles and permissions.
- `announcement.md` — Assignment deliverables, report structure and Postman collection requirements.
