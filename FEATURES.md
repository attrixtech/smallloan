# Thrumble SmallLoan (`thrumble.smallloan`) — Complete Feature Guide

**Branded under Thrumble** | **Developed by:** Attrix Technologies | **Marketed by:** Infusionn Pvt. Ltd.

---

## 1. Executive Overview

**Thrumble SmallLoan** (`thrumble.smallloan`) is a compact, single-branch **Gold Loan & Girvi Management Software** tailored for Indian jewellers, sarafa merchants, pawnbrokers, and small gold-backed lending businesses. Built on Laravel 13 and Livewire 4 with a dense, light-themed financial UI, it manages the complete collateralized lending lifecycle—from customer KYC onboarding and gold ornament appraisal to loan origination, multi-method interest accrual, immutable repayment receipts, maturity renewals, and safeguarded gold release handovers.

### Target Business & Core Value Proposition
- **Ideal Target Buyer in India:** Independent jewellery shops, sarafa bazaar lenders, traditional girvi/pawn operators, and small-scale gold loan businesses operating from a single branch that want to replace paper registers (`girvi bahi`) with auditable digital records.
- **Core Value Proposition:**
  - Instant collateral valuation using configurable daily purity rates (`24K`, `22K`, `20K`, `18K`) and automated net gold weight calculation (`Gross Weight - Stone Weight`).
  - Live Loan-to-Value (LTV) visibility against RBI benchmark norms (`75–85%` indicator) and estimated monthly EMI preview at loan origination.
  - Five interest calculation engines (`Monthly`, `Daily`, `Annual`, `Flat`, `Reducing Balance`) with real-time accrued interest and settlement calculation prior to collecting payments.
  - Immutable payment ledger (`is_immutable = true`) and transactional audit trail (`financial_logs`) using `DB::transaction()`.
  - Accidental gold release safeguard that blocks handover of unsettled loans unless an explicit override and justification are recorded.

### Codebase Metrics Summary

| Metric | Value (Verified in Codebase) |
| :--- | :--- |
| **Core ERP Modules** | 10 Livewire modules (`Dashboard`, `Customers`, `Pledges`, `Loans`, `Payments`, `Renewals`, `GoldRelease`, `Reports`, `Users`, `Settings`) + Session Auth |
| **Eloquent Models** | 9 (`User`, `BusinessSetting`, `Customer`, `Loan`, `PledgedItem`, `Payment`, `LoanRenewal`, `GoldRelease`, `FinancialLog`) |
| **Database Tables** | 12 tables across 4 migrations (`users`, `password_reset_tokens`, `sessions`, `cache`, `cache_locks`, `jobs`, `job_batches`, `failed_jobs`, `business_settings`, `customers`, `loans`, `pledged_items`, `payments`, `loan_renewals`, `gold_releases`, `financial_logs`) |
| **Web Routes** | 14 routes in `routes/web.php` (10 module routes, 3 auth routes, 1 root redirect) + `/up` health endpoint |
| **API Routes** | 0 (`routes/api.php` not present) |
| **User Roles** | 2 (`admin` / Administrator, `staff` / Staff Operator) |
| **Architecture** | Single-business, single-branch monolith (Laravel 13 + Livewire 4 + Tailwind CSS 3 + Vite 6) |

---

## 2. Technology Stack & Architecture

Verified directly from [composer.json](file:///home/hexpit/thrumble/smallloan/composer.json), [package.json](file:///home/hexpit/thrumble/smallloan/package.json), [bootstrap/app.php](file:///home/hexpit/thrumble/smallloan/bootstrap/app.php), and [config/database.php](file:///home/hexpit/thrumble/smallloan/config/database.php):

| Layer | Technology / Package | Notes from Codebase |
| :--- | :--- | :--- |
| **Language** | PHP `^8.3` | Typed properties and match expressions used across Livewire & Services |
| **Backend Framework** | Laravel `^13.0` | Standard MVC + Livewire full-page components; `Schema::defaultStringLength(191)` set in `AppServiceProvider` |
| **Interactive UI** | Livewire `^4.4` (`livewire/livewire`) | Reactive modals, `wire:model.live` calculations, debounced search, pagination (`WithPagination`) |
| **Frontend Styling** | Tailwind CSS `^3.4.13`, PostCSS `^8.4.47`, Autoprefixer `^10.4.20` | Inter font (`13px` base), compact financial utility classes (`.table-compact`, `.btn-*`, `.badge-*`) in `resources/css/app.css` |
| **Asset Bundler** | Vite `^6.0.11`, `laravel-vite-plugin` `^1.2.0` | Pre-built manifest present in `public/build/manifest.json` |
| **HTTP / Charts (Declared)** | `axios` `^1.7.4`, `chart.js` `^4.6.1` | Listed in `package.json`; `Chart.js` is not currently imported or rendered in JS/Blade views |
| **PDF Package (Declared)** | `barryvdh/laravel-dompdf` `^3.1` | Listed in `composer.json`; not invoked in controllers/Livewire—printing uses HTML print modals + `@media print` CSS (`window.print()`) |
| **Database** | MySQL (default in `.env.example`: `DB_CONNECTION=mysql`), SQLite fallback in `config/database.php` | Relational schema with foreign keys (`cascadeOnDelete`, `restrictOnDelete`, `nullOnDelete`) and soft deletes on `customers`, `loans`, `pledged_items` |
| **Session / Cache / Queue** | `database` driver (`.env.example`) | Migrations include `sessions`, `cache`, `jobs`, `job_batches`, `failed_jobs` |
| **Auth / RBAC** | Laravel `web` session guard (`Eloquent` provider on `App\Models\User`) | Custom `AuthController` (`showLogin`, `login`, `logout`) + `role` column (`admin`, `staff`) |
| **Dev & Testing Tooling** | `laravel/tinker`, `laravel/pail`, `laravel/pint`, `laravel/sail`, `phpunit/phpunit` `^12.0`, `mockery/mockery`, `fakerphp/faker` | Standard Laravel dev dependencies; no custom feature/unit tests included |

---

## 3. User Roles & Access Control

Defined in [0001_01_01_000000_create_users_table.php](file:///home/hexpit/thrumble/smallloan/database/migrations/0001_01_01_000000_create_users_table.php), [User.php](file:///home/hexpit/thrumble/smallloan/app/Models/User.php), [AuthController.php](file:///home/hexpit/thrumble/smallloan/app/Http/Controllers/AuthController.php), [routes/web.php](file:///home/hexpit/thrumble/smallloan/routes/web.php), and [layouts/app.blade.php](file:///home/hexpit/thrumble/smallloan/resources/views/layouts/app.blade.php).

### Roles & Portals
1. **Administrator (`admin`)**
   - `User::isAdmin()` returns `$this->role === 'admin'`.
   - Full access to all 10 sidebar modules including **Users** (`/users`), which has `'adminOnly' => true` in the sidebar navigation.
   - Seeded demo account: `admin@thrumble.smallloan` / `admin123` (`Admin Manager`).
2. **Staff Operator (`staff`, default role)**
   - Standard operator/cashier role for daily branch operations (Customers, Gold Pledges, Loans, Payments, Renewals, Gold Release, Reports, Settings).
   - **Users** navigation link is hidden in the sidebar for non-admin users.
   - Seeded demo account: `staff@thrumble.smallloan` / `staff123` (`Sanjay Verma (Cashier)`).

### Authentication & Guard Details
- **Guard:** `web` session guard (`config/auth.php`).
- **Routes:**
  - `guest` middleware: `GET /login`, `POST /login` (supports `remember` checkbox and `redirect()->intended(route('dashboard'))`).
  - `auth` middleware: `POST /logout` (invalidates session & regenerates CSRF token) and all 10 Livewire ERP routes.
- **Quick Demo Shortcuts on Login Screen (`auth/login.blade.php`):** 1-click buttons for **"Login as Admin"** and **"Login as Staff"** pre-fill demo credentials and submit the login form.
- **Access Control Implementation Note:** While the sidebar hides `Users` from `staff` users, `routes/web.php` applies only `middleware('auth')` (no role middleware/policy on `/users` or `GoldRelease` overrides), and `AuthController::login()` does not currently reject users where `is_active === false`.

---

## 4. Detailed Module-by-Module Feature Breakdown

### 4.1 Authentication & Shell Layout (`AuthController`, `layouts/app.blade.php`)
- **Login Portal:** Branded card (`TS` badge, dynamic `shop_name` from `BusinessSetting`), email/password validation, error banner, "Remember me" toggle, version badge (`v1.0.0`), and 1-click Admin/Staff demo shortcuts.
- **Persistent App Shell:**
  - Fixed left sidebar (`w-60`, hidden during print via `.no-print`) with 10 module links, active route highlighting, logged-in user avatar initial/name/role, and logout button.
  - Top header bar showing live shop status indicator, dynamic `shop_name`, **Live Gold Rate Ticker** (`24K`, `22K`, `18K` per gram in `₹`), current server date (`l, d M Y`), and quick action buttons (`New Loan`, `Receive Payment`).
  - Flash notification banners (`session('success')`, `session('error')`) with dismiss buttons.

### 4.2 Financial Dashboard (`app/Livewire/Dashboard.php`)
- **6 Live KPI Cards:**
  1. **Active Loans** (`status = 'Active'`)
  2. **Outstanding Principal** (sum of `current_balance_principal` across `Active` and `Overdue` loans)
  3. **Interest Collected** (all-time sum of `payments.interest_amount`)
  4. **Total Customers** (`Customer::count()`)
  5. **Due Today** (`status = 'Active'` and `maturity_date = today`, highlighted in amber when `> 0`)
  6. **Overdue Loans** (`status = 'Overdue'`, highlighted in rose when `> 0`)
- **Actionable Alert & Activity Tables:**
  - **Maturity Alerts (Due Today & Next 7 Days):** Top 5 `Active`/`Overdue` loans maturing on or before `today + 7 days`, ordered ascending by `maturity_date`, with direct **Pay** and **Renew** links.
  - **Recent Payments Collected:** Latest 5 payment receipts showing Receipt No, Customer, Mode badge, Interest, Principal, and Total Paid.
  - **Recent Loan Bookings:** Latest 5 loans showing Loan No, Issue Date, Customer, Net Gold Weight (`g`), Valuation, Principal Disbursed, Rate (`% pm`), Status badge, and **Details** link.

### 4.3 Customer Management (`app/Livewire/Customers.php`)
- **Automatic Customer Code Generation:** Sequential `CUST-XXXX` (`Customer::generateCode()`, using `withTrashed()->latest('id')` to prevent reuse).
- **Registration & Editing Fields:**
  - Contact: `name` (req), `mobile` (req), `secondary_phone`, `email`.
  - Address: `address` (req), `city` (default `Mumbai`), `state` (default `Maharashtra`), `pincode` (default `400001`).
  - Indian KYC & ID Verification: `pan_number` (auto-uppercased on save), `aadhaar_number`, `id_proof_type` (`Aadhaar`, `PAN`, `Voter ID`, `Driving License`, `Passport`), `id_proof_number` (in DB/seeder; note: `id_proof_number` is not rendered as a separate input in the Create/Edit modals).
  - Metadata: `notes`, `status` (`active`, `inactive`).
- **Directory Search & Filtering:** Debounced (`300ms`) search across `name`, `mobile`, `customer_code`, `pan_number`, and `aadhaar_number`; status filter (`all`, `active`, `inactive`); paginated 12 records per page.
- **Calculated Portfolio Attributes:**
  - `total_outstanding`: Sum of `current_balance_principal` across `Active` and `Overdue` loans.
  - `total_gold_pledged_grams`: Sum of `net_gold_weight` across `Pledged` items.
- **Customer Profile & Ledger Modal (`viewProfile`):** Displays 4 summary cards (Total Outstanding, Gold In Vault, Contact, KYC Verification), complete **Pledge Contracts & Loan History** table, and complete **Payment Receipts History** table.
- **Safe Archival (Soft Delete):** `deleteCustomer()` blocks deletion if the customer has any `Active` or `Overdue` loans; otherwise performs `SoftDeletes` archival after confirmation modal. Records `customer_created` event in `financial_logs`.

### 4.4 Gold Pledge Management & Vault Inventory (`app/Livewire/Pledges.php`)
- **Vault Position Summary Bar:** Shows total matching items count, total Net Gold Weight (`g`) of `Pledged` items, total Vault Collateral Valuation (`₹`), and custody status indicator.
- **Item Attributes & Categories:**
  - Categories: `Ring`, `Chain`, `Bangle`, `Necklace`, `Coin`, `Earring`, `Bracelet`, `Mangalsutra`, `Pendant`, `Other`.
  - Purities: `24K` (99.9%), `22K` (91.6%), `20K` (83.3%), `18K` (75.0%).
  - Weights (3 decimal precision): `gross_weight`, `stone_weight`, auto-calculated `net_gold_weight = max(0, round(gross - stone, 3))`.
  - Auto-Valuation: Selecting purity pulls the saved rate (`gold_rate_24k`/`22k`/`20k`/`18k`) from `BusinessSetting` and computes `valuation_amount = round(net_gold_weight * gold_rate_per_gram, 2)`.
  - Vault Tracking: `packet_number` (auto-suggested `PKT-XXXX`), `locker_reference` (e.g., `Locker A - Tray 1`), `remarks`, and `status` (`Pledged`, `Released`, `Auctioned`).
- **Search & Multi-Filter:** Search by `item_name`, `packet_number`, `locker_reference`, customer `name`/`mobile`, or `loan_no`; filter by `categoryFilter`, `purityFilter`, and `statusFilter`; paginated 15 items per page.
- **Edit Modal & Printable Vault Tag:** Edit pledged item attributes and recalculate weights/valuation live; printable dashed **Vault Security Pledge Tag** modal displaying Packet Number, Locker Reference, Item Description, Customer, Loan No, Gross/Stone/Net Gold Weight, Purity, Valuation, Pledge Date, and Status (see Section 9 for a variable-name mismatch note on `printTag`).

### 4.5 Loan Origination & Portfolio Management (`app/Livewire/Loans.php`)
- **Automatic Loan Numbering:** `LN-YYYY-XXXX` (`Loan::generateLoanNo()`, e.g., `LN-2026-0001`).
- **Borrower Selection & Inline Quick Customer Registration:** Select from active customers or toggle `+ New Customer` directly inside the loan origination modal (`createQuickCustomer()`) to create a customer with Name, Mobile, Address, optional Aadhaar, and optional PAN, automatically selecting them and logging `customer_created`.
- **Multi-Item Collateral Builder:**
  - Dynamically add/remove ornament rows (`addItemRow`, `removeItemRow`).
  - Per-row live calculation of `net_gold_weight` and `valuation_amount` based on purity rate and weight inputs.
  - Automatic aggregation of `total_pledged_items`, `total_gross_weight`, `total_stone_weight`, `total_net_weight`, and `total_valuation_amount`.
- **Live LTV & Estimated EMI Preview:**
  - `ltv_ratio = (principal_amount / total_valuation_amount) * 100`, highlighted in rose if `> 80%` with RBI benchmark note (`75-85%`).
  - Displays live **Est. Monthly EMI (P+I)** using `InterestCalculator::calculateEmi()`.
- **Loan Terms & Dates:**
  - Principal (minimum `₹500`), Interest Rate (`% Per Month` or `% Per Annum`), Calculation Method (`monthly`, `daily`, `reducing_balance`, `flat`, `annual`), Disbursement Date (`issue_date`), Tenure in Months (auto-computes `maturity_date`), and Notes/Guarantor Reference.
- **Transactional Persistence (`DB::transaction`):** Creates `Loan` (`status = 'Active'`), inserts all `PledgedItem` records (`status = 'Pledged'`), and logs `loan_created` in `financial_logs` with item count, net weight, and LTV metadata.
- **Loan Statement Modal (`viewLoan`):**
  - Automatically runs `$loan->checkAndUpdateOverdueStatus()` (transitions `Active` ↔ `Overdue` based on `maturity_date` vs today).
  - Displays Principal Balance vs Original Principal, Interest Rate & Method, Total Interest Collected, Collateral Net Weight & Valuation, **Live Interest Calculation & Settlement Breakdown** (Days Elapsed, Gross Interest Accrued, Net Interest Due, Full Settlement Total), Pledged Jewellery table, and Payment Receipts History table.
- **Printable Pledge Agreement & Gold Loan Receipt:** Formatted voucher with shop header/address/phone, Loan & Customer details, 3-column Financial Terms summary (Sanctioned Principal, Assessed Gold Value, Net Pure Gold Wt), itemized pledged ornaments table, 3 standard pledge terms, and dual signature blocks (Borrower Signature/Thumb Impression & Authorized Signatory).

### 4.6 Interest Calculation Engine (`app/Services/InterestCalculator.php`)
Supports 5 configurable interest calculation methods and both `per_month` and `per_annum` rate inputs (converting `per_annum` to `monthlyRate = rate / 12`):
1. **Monthly (`monthly`):** Girvi minimum 1-month rule: `months = max(1, ceil(days / 30))`; `gross = principal * (monthlyRate / 100) * months`.
2. **Daily (`daily`):** `dailyRate = (monthlyRate / 30) / 100`; `gross = principal * dailyRate * days`.
3. **Annual (`annual`):** Exact-day annual basis: `gross = principal * (annualRate / 100) * (days / 365)`.
4. **Flat (`flat`):** Full tenure flat interest: `gross = principal * (monthlyRate / 100) * tenure_months`.
5. **Reducing Balance (`reducing_balance`):** Based on current remaining `current_balance_principal` and fractional months `max(1, days / 30)`: `gross = principal * (monthlyRate / 100) * monthsPassed`.

- **Renewal Interest Window:** If the loan has been renewed (`loan_renewals`), interest days are measured from the latest `renewal_date` when it is later than `issue_date`.
- **Net Interest & Settlement:** `net_interest_due = max(0, gross_interest_accrued - total_interest_paid)`; `total_settlement_amount = current_balance_principal + net_interest_due`.
- **Monthly EMI Helper (`calculateEmi`):** Computes flat EMI (`(P / n) + (P * r)`) or standard amortized EMI (`P * r * (1+r)^n / ((1+r)^n - 1)`) with interest and principal split against current balance.

### 4.7 Payment Collections & Immutable Receipts (`app/Livewire/Payments.php`)
- **Automatic Receipt Numbering:** `REC-YYYY-XXXX` (`Payment::generatePaymentNo()`).
- **Real-Time Interest & Settlement Preview:** Selecting an `Active` or `Overdue` loan and `payment_date` triggers `InterestCalculator::calculate($loan, $payment_date)` and displays Principal Balance, Interest Paid Earlier, Accrued Interest Due, Monthly EMI (P+I), and Full Settlement Total.
- **5 Payment Types (with Auto-Fill Defaults):**
  - `interest_only`: Pre-fills `interest_amount = net_interest_due`, `principal = 0`.
  - `principal_only`: Pre-fills `interest = 0`, `principal = min(5000, current_balance)`.
  - `partial_both`: Pre-fills `interest = net_interest_due`, `principal = 25% of current_balance`.
  - `monthly_emi`: Pre-fills `monthly_emi_interest` and `monthly_emi_principal`.
  - `full_settlement`: Pre-fills full `net_interest_due` and full `current_balance_principal`.
- **Adjustments & Payment Modes:**
  - Supports editable `interest_amount`, `principal_amount`, `penalty_amount` (late fee), and `discount_amount` (concession/waiver), computing `total_amount_paid = max(0, interest + principal + penalty - discount)`.
  - Validation prevents `principal_amount` from exceeding `current_balance_principal` and requires `total_amount_paid >= 1`.
  - Payment Modes: `cash` (Cash Counter), `upi` (GPay/PhonePe/Paytm), `bank_transfer` (NEFT/RTGS/IMPS), `cheque`, plus optional `reference_number` (Txn/UTR/Cheque #) and `notes`.
- **Transactional Ledger Update & Auto-Closure:**
  - Creates immutable `Payment` (`is_immutable = true`, `principal_balance_after`, `received_by`).
  - Increments `loan.total_interest_paid` and `loan.total_principal_paid`, reduces `loan.current_balance_principal`.
  - Automatically sets `loan.status = 'Closed'`, `closed_at = now()`, and `settlement_discount` when `principal_balance_after <= 0` or `payment_type === 'full_settlement'`.
  - Records `payment_received` in `financial_logs`.
- **Search, Filter & Printable Voucher:** Filter by `typeFilter` and `modeFilter`, search by `payment_no`, `reference_number`, customer `name`/`mobile`, or `loan_no`; print official **Payment Receipt / Acknowledgement** voucher with itemized breakdown and signature lines.

### 4.8 Loan Renewals & Tenure Extensions (`app/Livewire/Renewals.php`)
- **Automatic Renewal Numbering:** `RNW-YYYY-XXXX` (`LoanRenewal::generateRenewalNo()`).
- **Renewal Workflow:**
  - Select an `Active` or `Overdue` loan; displays current maturity date, principal balance, days elapsed, and accrued interest due.
  - Extends maturity date (`new_maturity_date` calculated from `max(loan.maturity_date, renewal_date) + extension_months`).
  - Supports collecting `interest_cleared_amount`, `principal_adjustment` (negative to reduce principal; positive to top-up, validated so new principal `> 0`), and `renewal_fee` across `cash`, `upi`, `bank_transfer`, or `cheque`.
- **Transactional Execution (`DB::transaction`):**
  - If total cash collected (`interest + abs(negative_principal_adj) + renewal_fee`) `> 0`, creates a linked immutable `Payment` record and updates `loan.total_interest_paid` / `total_principal_paid`.
  - Creates `LoanRenewal` record preserving `previous_maturity_date`, `new_maturity_date`, `payment_id`, `principal_adjusted`, `new_principal_amount`, `renewal_fee`, and `processed_by`.
  - Updates `loan.maturity_date`, `loan.current_balance_principal`, and resets `loan.status = 'Active'` (bringing overdue loans back to active standing).
  - Records `loan_renewed` in `financial_logs`.
- **Printable Renewal Voucher:** Prints **Pledge Renewal & Maturity Extension Endorsement** showing old vs. new maturity dates, interest cleared, renewal fee, continuing principal, and signature lines (see Section 9 for a Blade property-name mismatch note).

### 4.9 Gold Release & Handover (`app/Livewire/GoldRelease.php`)
- **Automatic Certificate Numbering:** `REL-YYYY-XXXX` (`GoldRelease::generateReleaseNo()`).
- **Eligible Loan Lookup:** Lists loans that still have at least one `PledgedItem` with `status = 'Pledged'`, auto-populating borrower name and ID proof details upon selection.
- **Accidental Release Safeguard:**
  - Checks `$isSettled = ($loan->status === 'Closed' || $loan->current_balance_principal <= 0)`.
  - If unsettled, displays a prominent **ACCIDENTAL RELEASE SAFEGUARD TRIGGERED** warning showing the exact outstanding principal balance, and **blocks submission** unless `is_authorized_override` is checked AND a non-empty `override_reason` is entered.
  - Records `is_authorized_override`, `override_reason`, and `authorized_by` (`auth()->id()`) on the `gold_releases` record.
- **Recipient Verification:** Records `handed_over_to`, `recipient_relation` (`self`, `spouse`, `nominee`, `authorized_rep`), `recipient_id_proof`, and `recipient_signature_note`.
- **Transactional Release (`DB::transaction`):**
  - Creates `GoldRelease` certificate record.
  - Marks all `Pledged` items on the loan as `Released`, setting `released_at = now()` and `release_receipt_no = $releaseNo`.
  - Records `gold_released` in `financial_logs` and opens the printable **Certificate of Gold Jewellery Release & Handover** immediately after processing.

### 4.10 Reports & Auditing (`app/Livewire/Reports.php`)
- **7 Interactive Report Tabs:**
  1. **Daily Collection:** Date picker (`dailyDate`); KPI cards for Total Collected, Interest Collected, Principal Recovered, and Cash vs UPI/Bank split; itemized payments table with time, mode, and balance after.
  2. **Monthly Collection:** Month & Year selectors; KPI cards for Total Monthly Collection, Net Interest Income, and Principal Capital Recovered; monthly payments table.
  3. **Active Loans:** All `Active` loans with total count, total outstanding principal, dates, rate, net gold weight, and valuation.
  4. **Overdue Loans:** All `Overdue` loans ordered by oldest maturity date, calculating live **Days Overdue** and total **At Risk Principal**.
  5. **Closed Loans:** All `Closed` loans ordered by `closed_at` showing issue date, settled date, original principal, and total interest earned.
  6. **Customer Ledger:** Customer selector displaying borrower summary, current total outstanding, and chronological **Loan & Repayment Statement** (Debit Advances vs Credit Payments).
  7. **Vault & Collateral Summary:** Portfolio-wide summary of all `Pledged` items (Total Items, Net Pure Gold in Locker, Total Collateral Valuation, and **Portfolio LTV Coverage %** = `totalOutstanding / vaultTotalValuation * 100`) plus full locker inventory table.
- **Exports:** Streaming CSV export (`exportCsv()`) for `daily`, `monthly`, `active_loans`, `overdue_loans`, and `closed_loans`, plus `window.print()` print support on all tabs.

### 4.11 User Management & System Settings (`app/Livewire/Users.php`, `app/Livewire/Settings.php`)
- **User Management (`/users`):** Search users by name, email, or mobile; create/edit staff (`staff`) or administrator (`admin`) accounts with mobile, password (hashed via `Hash::make`), and `is_active` toggle; delete confirmation modal with self-deletion prevention (`$id == auth()->id()`).
- **System Settings (`/settings`):** 4 configuration tabs backed by key-value `business_settings` table and `users` table:
  1. **My Profile:** Update user's name, email (unique validation), and mobile.
  2. **Security & Password:** Current password verification (`Hash::check`) and confirmed password update (min 6 chars).
  3. **Business Settings & Receipts:** Configure `shop_name`, `phone_number`, `shop_address`, `receipt_header`, `receipt_footer`, `default_interest_rate`, `default_interest_method`, and `default_loan_tenure_months`.
  4. **Daily Gold Rates:** Update per-gram market valuation rates for `24K`, `22K`, `20K`, and `18K` gold (reflected immediately in the top header ticker and new pledge/loan valuations).
  *(See Section 9 for Livewire method/property naming mismatches present in `settings.blade.php`.)*

---

## 5. Dashboards, Analytics, Reports & Exports

- **Dashboard KPIs:** Active Loans count, Outstanding Principal (`₹`), Total Interest Collected (`₹`), Total Customers count, Loans Due Today count, Overdue Loans count.
- **Dashboard Operational Feeds:** Maturity Alerts (due today + next 7 days with direct Pay/Renew actions), Recent Payments Collected (5), Recent Loan Bookings (5).
- **Financial Reports (7 Tabs):** Daily Collection, Monthly Collection, Active Loans, Overdue Loans, Closed Loans, Customer Ledger, Vault & Collateral Summary.
- **Downloadable Exports:**
  - **CSV Export (`Reports::exportCsv()`):** Streams RFC-compliant CSV via `response()->streamDownload()` (`report-{activeTab}-{timestamp}.csv`) for Daily Collection, Monthly Collection, Active Loans, Overdue Loans, and Closed Loans.
- **Print-Ready Views (`window.print()` + `@media print` CSS):**
  - Gold Loan Pledge Agreement / Receipt (`loans.blade.php`)
  - Vault Security Pledge Tag (`pledges.blade.php`)
  - Official Payment Receipt / Acknowledgement (`payments.blade.php`)
  - Loan Renewal & Maturity Extension Endorsement (`renewals.blade.php`)
  - Certificate of Gold Jewellery Release & Handover (`gold-release.blade.php`)
  - Financial Reports (`reports.blade.php`)
- **PDF & Charting Note:** Although `barryvdh/laravel-dompdf` (`^3.1`) is in `composer.json` and `chart.js` (`^4.6.1`) is in `package.json`, no PDF download routes/controllers or Chart.js canvas charts are implemented in the application code; printing relies on browser Print / Save-as-PDF dialogs.

---

## 6. Indian Business & Compliance Features

- **INR Currency & Formatting:** All monetary values formatted with the `₹` symbol (`number_format(..., 2)`), default currency `INR` in `BusinessSetting`, and `APP_TIMEZONE=Asia/Kolkata` in `.env.example`.
- **Indian Gold Loan / Girvi Domain Workflows:**
  - Traditional **Girvi** monthly minimum 1-month interest rule (`max(1, ceil(days / 30))`), plus daily, annual, flat, and reducing-balance schemes.
  - Gold purity tiers aligned to Indian jewellery standards: `24K (99.9%)`, `22K (91.6%)`, `20K (83.3%)`, `18K (75.0%)`.
  - Indian jewellery categories including `Mangalsutra`, `Bangle`, `Chain`, `Necklace`, `Ring`, `Coin`, `Earring`, `Bracelet`, `Pendant`.
  - Gross weight, stone weight (`ghat`/stone deduction), and Net Pure Gold weight (`g` to 3 decimals).
  - Loan-to-Value (`LTV%`) calculation displayed with explicit RBI benchmark callout (`RBI norm: up to 75-85%`).
- **Indian KYC Identification:** Supports **PAN Number** (`pan_number`, auto-uppercased), **Aadhaar Number** (`aadhaar_number`), **Voter ID**, **Driving License**, and **Passport**, plus City/State/Pincode fields (seeded with Mumbai/Maharashtra Zaveri Bazaar demo data).
- **Indian Payment Modes & References:** Supports **Cash Counter** (`cash`), **UPI** (`upi` — GPay/PhonePe/Paytm), **Bank Transfer** (`bank_transfer` — NEFT/RTGS/IMPS), and **Cheque** (`cheque`) with UTR/Transaction/Cheque reference tracking.
- **Compliance & Audit Safeguards:** Immutable payment records (`is_immutable = true`), `SoftDeletes` on master/contract records, `financial_logs` audit trail, and mandatory override justification for releasing gold on unsettled loans.
- **Not Present in Codebase:** There is no GST/CGST/SGST/IGST tax invoicing, HSN/SAC codes, BIS HUID tracking, or WhatsApp/SMS notification integration.

---

## 7. Data Model & Core Entities

Verified from [2026_01_01_000010_create_girvi_tables.php](file:///home/hexpit/thrumble/smallloan/database/migrations/2026_01_01_000010_create_girvi_tables.php) and `app/Models/*.php`:

| Entity / Model | Table | Key Fields & Relationships |
| :--- | :--- | :--- |
| **`User`** | `users` | `name`, `email`, `mobile`, `role` (`admin`/`staff`), `photo_path`, `is_active`; `hasMany` `Loan` (`created_by`), `hasMany` `Payment` (`received_by`) |
| **`BusinessSetting`** | `business_settings` | Key-value store (`key`, `value`, `group`) with `get()`, `set()`, `getAll()` helpers |
| **`Customer`** | `customers` | `SoftDeletes`; `customer_code` (`CUST-XXXX`), contact, address, `pan_number`, `aadhaar_number`, `id_proof_type`, `id_proof_number`, `status`; `hasMany` `Loan`, `PledgedItem`, `Payment` |
| **`Loan`** | `loans` | `SoftDeletes`; `loan_no` (`LN-YYYY-XXXX`), `belongsTo` `Customer` & `User` (`created_by`), `principal_amount`, `interest_rate`, `interest_rate_type`, `interest_calculation_method`, `issue_date`, `maturity_date`, `tenure_months`, aggregate weights/valuation, `ltv_ratio`, `total_interest_paid`, `total_principal_paid`, `current_balance_principal`, `status` (`Active`/`Closed`/`Overdue`), `closed_at`, `settlement_discount`; `hasMany` `PledgedItem`, `Payment`, `LoanRenewal`, `GoldRelease` |
| **`PledgedItem`** | `pledged_items` | `SoftDeletes`; `belongsTo` `Loan` (nullable) & `Customer`, `item_name`, `category`, `gross_weight`, `stone_weight`, `net_gold_weight`, `purity`, `gold_rate_per_gram`, `valuation_amount`, `packet_number`, `locker_reference`, `status` (`Pledged`/`Released`/`Auctioned`), `released_at`, `release_receipt_no` |
| **`Payment`** | `payments` | `payment_no` (`REC-YYYY-XXXX`), `belongsTo` `Loan` (`restrictOnDelete`), `Customer` (`restrictOnDelete`), `User` (`received_by`), `payment_date`, `payment_type`, `interest_amount`, `principal_amount`, `penalty_amount`, `discount_amount`, `total_amount_paid`, `payment_mode`, `reference_number`, `principal_balance_after`, `is_immutable` (`true`) |
| **`LoanRenewal`** | `loan_renewals` | `renewal_no` (`RNW-YYYY-XXXX`), `belongsTo` `Loan`, `Customer`, `Payment` (nullable), `User` (`processed_by`), `previous_maturity_date`, `new_maturity_date`, `renewal_date`, `interest_cleared_amount`, `principal_adjusted`, `new_principal_amount`, `renewal_fee` |
| **`GoldRelease`** | `gold_releases` | `release_no` (`REL-YYYY-XXXX`), `belongsTo` `Loan`, `Customer`, `User` (`authorized_by`, `processed_by`), `release_date`, `items_count`, `total_net_weight`, `handed_over_to`, `recipient_relation`, `recipient_id_proof`, `recipient_signature_note`, `is_authorized_override`, `override_reason` |
| **`FinancialLog`** | `financial_logs` | Append-only audit log (`$timestamps = false`, `created_at` only): `user_id`, `event_type`, `reference_no`, `customer_id`, `loan_id`, `amount`, `description`, `metadata` (JSON) |

---

## 8. APIs, Automation & Integrations

- **REST APIs & Webhooks:** None. The application has no `routes/api.php`, no Sanctum/Passport tokens, and no incoming/outgoing webhooks. All interactions run through Livewire web routes (`routes/web.php`).
- **Artisan Console Commands & Scheduled Tasks:** `routes/console.php` contains only Laravel's default `inspire` command; there are no custom scheduled jobs or cron commands for automated overdue updates or reminders. Overdue status updates (`Loan::checkAndUpdateOverdueStatus()`) execute on demand when viewing a loan in `Loans::viewLoan()`.
- **Notifications & External Hooks:** No email notifications, SMS gateways, or WhatsApp integrations are implemented (`MAIL_MAILER=log` in `.env.example`).
- **Multi-Branch / Multi-Tenant Support:** Explicitly single-business, single-branch architecture (no `branches` or `tenants` tables or scoping).

---

## 9. Deployment & Hosting Readiness

### Hosting Compatibility (Thrumble Managed Hosting)
- **Runtime:** Standard PHP `^8.3` + Laravel 13 + MySQL (or SQLite) web application with pre-built Vite assets already committed in `public/build/`.
- **Health Endpoint:** `/up` health check enabled in [bootstrap/app.php](file:///home/hexpit/thrumble/smallloan/bootstrap/app.php).
- **Environment Setup (`.env.example`):** Pre-configured with `APP_TIMEZONE=Asia/Kolkata`, `DB_CONNECTION=mysql` (`thrumble_smallloan`), `SESSION_DRIVER=database`, `QUEUE_CONNECTION=database`, `CACHE_STORE=database`.
- **Rich Demo Seeders:**
  - `DatabaseSeeder`: Seeds 2 users (`admin@thrumble.smallloan` / `admin123`, `staff@thrumble.smallloan` / `staff123`), 14 `business_settings`, 5 customers (`CUST-0001`–`CUST-0005`), 5 loans (`Active`, `Overdue`, `Closed`, `Renewed`), 7 pledged items, 5 payment receipts, 1 renewal, 1 gold release, and initial `FinancialLog`.
  - `ExtraDemoDataSeeder`: Adds 5 more customers, 5 loans (including Due Today, Daily Interest, 90-day Overdue, 18K Reducing Balance, and Closed/Released), today's collections, and release records.

### Honest Implementation Notes & Known Code Gaps
For complete accuracy during sales demos, QA, or handover, note the following discrepancies observed directly in the current codebase:
1. **Unused Declared Packages:** `barryvdh/laravel-dompdf` (`composer.json`) and `chart.js` (`package.json`) are installed as dependencies but are not invoked anywhere in PHP/JS/Blade; PDF printing relies on browser `window.print()`, and dashboard/report screens use KPI cards and HTML tables without charts.
2. **Livewire Blade ↔ Component Binding Mismatches:**
   - **Gold Pledges Tag Modal (`Pledges.php` vs `pledges.blade.php`):** `Pledges::printTag()` assigns `$this->selectedPledge`, while `pledges.blade.php` checks `@if($showTagModal && $selectedItem)` (the tag modal will not render until `$selectedPledge`/`$selectedItem` is aligned). Also `Pledges::openCreateModal()` / `saveItem()` exist in PHP but have no modal markup in `pledges.blade.php`.
   - **Renewals Modal (`Renewals.php` vs `renewals.blade.php`):** `Renewals.php` defines `$extension_months` and `$liveCalc`, whereas `renewals.blade.php` binds `wire:model.live="months_to_extend"` and checks `$liveInterestCalc`. Also the Renewal Voucher reads `BusinessSetting::get('shop_phone')` instead of `'phone_number'`.
   - **Settings Page (`Settings.php` vs `settings.blade.php`):** `settings.blade.php` submits to `updateBusinessSettings` and `updateGoldRates`, whereas `Settings.php` defines `saveBusinessSettings()` and `saveGoldRates()`; the Profile tab binds `name`/`email`/`mobile` instead of `profile_name`/`profile_email`/`profile_mobile`.
3. **Authorization & Active User Checks:**
   - `/users` is hidden from `staff` in the sidebar navigation, but has no admin middleware/check inside `Users.php` or `routes/web.php`.
   - `AuthController::login()` does not currently verify `user->is_active` on sign-in.
   - `GoldRelease::processRelease()` allows any authenticated user to check the override box rather than restricting overrides strictly to `role === 'admin'`.
4. **Unused Schema Columns / Unwired Query Params:**
   - `users.photo_path`, `customers.photo_path`, `pledged_items.photo_path`, and `business_settings` logo upload have no file upload handlers in Livewire yet.
   - Header/Dashboard shortcut query params (`?action=new`, `?action=create`, `?view_id=`, `?loan_id=`) are not consumed in the target Livewire `mount()` methods.
   - `Reports::exportCsv()` exports 5 of the 7 report tabs (`daily`, `monthly`, `active_loans`, `overdue_loans`, `closed_loans`); `customer_ledger` and `vault_summary` are print-only in the current implementation.
