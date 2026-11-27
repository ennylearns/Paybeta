# Paybeta NGN MVP Guide (Monnify: Transfers + Cards)

Build blueprint for an NGN payment orchestration platform (modeled on `bachs.io`) accepting **NGN bank transfers** (virtual accounts) and **NGN cards** (Visa, Mastercard, Verve) via **Monnify** for MVP speed, with a scale path to direct **Wema Bank** rails.

- **Operating model:** Technology & orchestration provider (not a bank, not a Merchant of Record). Monnify processes regulated rails and settles into your Nigerian corporate bank account (`T+0` by 10 PM).
- **Core invariants:** Every balance movement is **double-entry** in integer **kobo**; every mutation is **idempotent**; every incoming payment webhook is **HMAC-SHA512 verified and requery-verified** against Monnify before crediting; card inputs stay inside Monnify's SDK/checkout (**SAQ-A** scope).

---

## Execution Steps

### 1. Incorporate & Onboard on Monnify
1. Register a **CAC Limited Liability Company (Ltd)** (Business Name fails fintech underwriting) and obtain company **TIN**, **MemArt**, **CAC Status Report**, and directors' **BVN/NIN/ID/utility bills**.
2. Open a **Nigerian corporate bank account** (any commercial bank; Wema/Providus/GTBank all work) for `T+0` settlement and fee sweeps.
3. Sign up on `https://monnify.com` to get instant sandbox credentials (`API Key`, `Secret Key`, `Contract Code`), then submit KYB docs to go live and request **Disbursements (Payouts API)** activation.
   - **Hard guardrail:** Disclose your sub-merchant/platform model during KYB and use Monnify sub-accounts/splits rather than disguising aggregation as a single store; undisclosed aggregation triggers account freezes.

**Done when:** Corporate bank account is linked, live KYB + Disbursements are approved (or sandbox is active for dev), and `POST /api/v1/auth/login` returns a valid Bearer token against `https://sandbox.monnify.com`.

---

### 2. Establish Compliance & KYB Gate
1. Publish three legal documents before onboarding live merchants:
   - **Merchant Terms:** State Paybeta is a technology provider, merchant is seller of record, rolling reserve rules apply, and 90-day dispute ceiling is `< 1%`.
   - **Privacy Policy:** Aligned to **NDPA 2023** (72h breach notice, DPO contact) + statutory retention (**5 years** transactions under MLPA; **7 years** KYC/KYB under CBN rules).
   - **Acceptable Use Policy (AUP):** Block unregulated crypto, betting, adult content, and shell aggregation.
2. Integrate an automated Nigerian KYB provider (**Dojah**, **Smile ID**, or **Prembly**) to verify sub-merchant **CAC number + Director BVN/NIN + bank account name match** before toggling a merchant from `test` to `live`.
3. Enforce **PCI-DSS SAQ-A**: render card entry exclusively through Monnify's hosted checkout or drop-in JS SDK so raw card PANs never touch Paybeta servers.

**Done when:** Legal docs are live, KYB API verifies CAC + BVN/NIN end-to-end in staging, and zero card PAN fields exist in Paybeta's frontend or backend code.

---

### 3. Build the Double-Entry NGN Ledger
Implement an immutable PostgreSQL ledger (see [Ledger Reference](#ledger--data-model-reference)) before integrating any payment rail:
1. Store all monetary amounts as `BIGINT` in **kobo** (`₦100.00 = 10000`).
2. Create four account buckets per merchant: `pending`, `available`, `reserve`, and `payout_in_flight`, plus platform accounts `platform_fee_revenue` and `monnify_clearing`.
3. Enforce balanced postings (`SUM(debits) == SUM(credits)`) inside a single `SERIALIZABLE` (or row-locked) database transaction keyed by a unique `idempotency_key`.
4. Derive balances from immutable journal lines (or locked snapshots updated atomically with journal writes) rather than standalone `UPDATE balance` statements.

**Done when:** Automated tests prove concurrent credits/debits, duplicate idempotency keys, fee splits, refunds, and payouts always reconcile to zero net sum across all accounts.

---

### 4. Integrate Monnify Payment Rails
Wrap Monnify behind a clean internal `RailAdapter` interface so adding a direct bank (e.g., Wema Bank) or secondary PSP later requires zero core-service changes (see [Monnify API Reference](#monnify-api-reference)):
1. **Checkout (Cards + Dynamic Bank Transfers):** Call `POST /api/v1/merchant/transactions/init-transaction` (or `v2`) with `amount`, `currencyCode: "NGN"`, `paymentReference`, and `contractCode`; render Monnify's hosted checkout or drop-in JS SDK for NGN cards and one-time transfer NUBANs.
2. **Reserved Virtual Accounts (Permanent NUBANs):** Call `POST /api/v2/bank-transfer/reserved-accounts` to provision static NUBANs per verified merchant/customer (requires customer BVN/NIN per CBN rules).
3. **NIP Bank Payouts (Disbursements):** Call `POST /api/v2/disbursements/single` (or `/batch`) to disburse `available` merchant balances from your Monnify disbursement wallet to any Nigerian bank account.

**Done when:** Sandbox end-to-end tests succeed for (a) checkout initialization + simulated card/transfer payment, (b) reserved account creation + inbound transfer, and (c) single disbursement initiation + balance/status check.

---

### 5. Build Verified Webhooks, Settlement & Reconciliation
1. **Inbound Monnify Webhook Handler:**
   - Verify the `monnify-signature` header using `HMAC-SHA512` over the raw request body with your Monnify `Secret Key`.
   - Deduplicate using `(provider, paymentReference)`.
   - **Requery-first rule:** Always call Monnify's transaction status endpoint to confirm `paymentStatus == PAID`, `amountPaid`, and `currency == NGN` before writing any ledger credit.
   - Post double-entry split: credit merchant `available` (or `pending` for T+1 cards), credit `platform_fee_revenue`, debit `monnify_clearing`.
2. **Outbound Merchant Webhooks:** Queue signed events (`charge.succeeded`, `charge.failed`, `payout.succeeded`, `payout.failed`) with `HMAC-SHA256` signature header, timestamp, and exponential backoff retries (up to 24h).
3. **Settlement Worker:** Scheduled job (BullMQ / Temporal) sweeps `pending → available` on schedule (instant/`T+0` for transfers, `T+1` for cards) and executes automated or manual NIP payouts minus `₦50` payout fee.
4. **Daily Reconciliation Job:** Fetch Monnify settlement reports / wallet transactions daily, diff against `monnify_clearing` ledger entries, and alert immediately on any `>= ₦1` mismatch.

**Done when:** Invalid `monnify-signature` or spoofed webhook payloads are rejected, duplicate webhooks post exactly once, merchant webhooks retry on `5xx`, and reconciliation flags injected discrepancies.

---

### 6. Ship Merchant Dashboard & Developer Surface
1. **Merchant Dashboard (`app`):** Email/password + 2FA auth, KYB onboarding status, `test` / `live` API key management, webhook URL + secret configuration, payment links, transactions table, and manual/auto payout controls.
2. **Hosted Checkout (`checkout`):** Lightweight page accepting a `checkout_session_id` and launching Monnify's card/transfer flow (or displaying Paybeta-branded dynamic/reserved NUBAN details).
3. **Developer Experience (Bachs differentiator):**
   - Publish **Mintlify** docs with `/llms.txt` and OpenAPI spec.
   - Ship a minimal TypeScript SDK (`@paybeta/sdk`) + Postman collection.

**Done when:** An external test merchant can sign up, generate a checkout session via API, complete both transfer and card payments in sandbox, receive verified webhooks, and trigger a payout from the dashboard.

---

## Reference

### Monnify API Reference
- **Base URLs:** Sandbox `https://sandbox.monnify.com` | Live `https://api.monnify.com`
- **Auth:** `POST /api/v1/auth/login` with `Authorization: Basic <Base64(API_KEY:SECRET_KEY)>` → returns `Bearer` token; pass `contractCode` in transaction/account payloads.
- **Core Endpoints:**
  - Init Checkout (Cards + Dynamic Transfer): `POST /api/v1/merchant/transactions/init-transaction` (or `/api/v2/...`)
  - Create Reserved Account (Static NUBAN): `POST /api/v2/bank-transfer/reserved-accounts`
  - Single Disbursement (NIP Payout): `POST /api/v2/disbursements/single`
  - Batch Disbursement: `POST /api/v2/disbursements/batch`
  - Check Disbursement Wallet Balance: `GET /api/v2/disbursements/wallet-balance`
- **Webhook Verification:** Header `monnify-signature` = `HMAC-SHA512(rawBody, SECRET_KEY)`.
- **Settlement:** Same-day (`T+0` by 10 PM) to any linked Nigerian corporate bank account.

---

### Ledger & Data Model Reference

#### Core Tables (PostgreSQL)
```sql
CREATE TABLE ledger_accounts (
  id UUID PRIMARY KEY,
  merchant_id UUID,              -- NULL for platform/clearing accounts
  account_type TEXT NOT NULL,    -- 'pending' | 'available' | 'reserve' | 'payout_in_flight' | 'fee_revenue' | 'monnify_clearing'
  currency CHAR(3) NOT NULL DEFAULT 'NGN',
  UNIQUE (merchant_id, account_type, currency)
);

CREATE TABLE journal_entries (
  id UUID PRIMARY KEY,
  idempotency_key TEXT UNIQUE NOT NULL,
  reference TEXT NOT NULL,       -- charge_id or payout_id
  description TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE journal_lines (
  id UUID PRIMARY KEY,
  entry_id UUID NOT NULL REFERENCES journal_entries(id),
  account_id UUID NOT NULL REFERENCES ledger_accounts(id),
  direction TEXT NOT NULL CHECK (direction IN ('DEBIT', 'CREDIT')),
  amount_kobo BIGINT NOT NULL CHECK (amount_kobo > 0)
);
```

#### Example Posting: ₦10,000.00 Charge (`1.5% + ₦100` = `₦250` fee)
| Account | Direction | Amount (kobo) | Meaning |
|---|---|---|---|
| `monnify_clearing` | DEBIT | `1,000,000` | Cash receivable from Monnify settlement |
| `merchant:available` | CREDIT | `975,000` | Net merchant proceeds (`₦9,750`) |
| `platform_fee_revenue` | CREDIT | `25,000` | Paybeta gross fee (`₦250`) |

*(Total Debits = `1,000,000` == Total Credits = `1,000,000`.)*

---

### Pricing, Fees & Risk Defaults
- **NGN Transfers & Cards (Pay-in):** `1.5% + ₦100`, capped at `₦2,000` (`₦100` waived for transactions `< ₦2,500`).
- **NGN Bank Payout:** `₦50` flat per disbursement.
- **Dispute Ceiling:** Suspend instant settlement if rolling 90-day card dispute rate exceeds `0.75%` (hard cutoff `1.0%`); apply rolling reserve (`25%–50%` for 30 days) on high-risk merchants.

---

### Recommended MVP Tech Stack
- **Backend API & Workers:** TypeScript (**Fastify** or **NestJS**) or **Go**; **Zod** for request/webhook validation.
- **Data & Queues:** **PostgreSQL** (multi-AZ), **Redis**, **BullMQ** (or **Temporal** for settlement/webhook workflows).
- **Frontend:** **React + Vite + TanStack Query/Router** (Dashboard & Checkout); **Astro** (Marketing); **Mintlify** (Docs + `llms.txt`).
- **Hosting & Security:** **Railway** or **AWS (`eu-west-1`)** behind **Cloudflare** (WAF, Turnstile, rate limiting); **Sentry** (errors); **PostHog** (analytics).

---

### Scale Path (Post-MVP)
- **Direct Bank Rail (Wema Bank):** Add `WemaAdapter` (`ALATPay` + `ALAT Partner Banking`) behind `RailAdapter` once NGN transfer volume justifies negotiating lower raw NIP transfer costs and failover redundancy.
- **CBN PSSP License:** Apply once monthly NGN volume justifies direct licensing (**₦100M** unimpaired share capital + **₦100M** refundable CBN escrow + `₦100k` app / `₦1M` license fee).
- **Cross-Border Expansion:** Stablecoins (USDT/USDC via licensed VASP/Bridge) → African MoMo (Pawapay) → Global USD cards (via US/UK HoldCo + Checkout.com/Adyen/PayFac-as-a-Service).
