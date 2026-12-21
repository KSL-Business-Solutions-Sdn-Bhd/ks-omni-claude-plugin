---
name: autocount-accounting-rules-and-controls
description: Apply verified AutoCount Accounting rules for Special and Control Accounts, Journal Entry and Cash Book Debit/Credit posting, AR/AP Knock Off, Contra, Deposits, multi-debtor payments, stock costing, Period Lock, Tax Inclusive, and Multi-Currency. Use whenever classifying G/L accounts, preparing Journal/Cash Book/AR/AP/Stock entries, diagnosing AutoCount posting rejections, or reconciling financial statements.
---

# AutoCount Accounting Rules & Controls

Use this skill to apply AutoCount Accounting's actual ledger, posting, control-account, and system-setting rules (verified against AutoCount 2.2 SDK behavior). This skill does not restrict any module, document type, or permission—always inspect live Account Book data and respect server responses.

## 1. Special & Control Accounts (`SpecialAccType`)

In AutoCount `GLMast`, system-managed accounts carry a `SpecialAccType` code. Always verify real account codes using `search_chart_of_accounts` or `get_reference_data` (never hardcode `300-0000` or `400-0000`):

- **`SDC` / `SCC` (Debtor / Creditor Control) & `SDR` / `SCR` (Party Sub-Accounts)**: Each Debtor (`SDR`) and Creditor (`SCR`) is stored in `GLMast` under its `ParentAccNo` (`SDC`/`SCC`). Never post trade party balances directly into `SDC`, `SCC`, `SDR`, or `SCR` via a raw `JournalEntry` or Cash Book entry—use A/R, A/P, Sales, or Purchase documents. When creating a new Debtor or Creditor, assign the Account Book's real `SDC`/`SCC` control account.
- **`SBK` (Bank), `SCH` (Cash), `SDP` (Deposit), `SOP` (Others)**: Payment Methods can only bind to these four special account types. Customer/supplier deposits and deposit refunds must use `ARDeposit` / `APDeposit` with an `SDP` payment method—do not record them as raw Cash Book entries (deposit refunds automatically generate a Cash Book Payment Voucher; forfeitures post to the book's configured Forfeit account).
- **`SBS` / `SOS` / `SCS` (Balance / Opening / Closing Stock)**: System-reserved inventory control accounts—never post direct transactions into them.
- **`SFA` / `SAD` (Fixed Asset / Accumulated Depreciation)**: Paired for Net Book Value reporting. Standard depreciation posts **Dr Depreciation Expense / Cr `SAD`**.
- **`SRE` (Retained Earnings)**: Unique per Account Book for automatic year-end profit/loss roll-forward—do not select it in routine operational entries.

## 2. System Account Types (`AccType`) & Debit/Credit Directions

- **Balance Sheet Accounts**:
  - Normal **Dr (+)** / **Cr (−)**: `FA` (Fixed Assets), `OA` (Other Assets), `CA` (Current Assets).
  - Normal **Cr (+)** / **Dr (−)**: `CP` (Capital), `RE` (Retained Earning), `CL` (Current Liabilities), `LL` (Long Term Liabilities), `OL` (Other Liabilities), and contra-asset `SAD` (Accumulated Depreciation).
- **Profit & Loss Accounts**:
  - Normal **Cr (+)** / **Dr (−)**: `SL` (Sales), `OI` (Other Incomes), `EI` (Extra-Ordinary Income).
  - Normal **Dr (+)** / **Cr (−)**: `SA` (Sales Adjustments such as returns/discounts), `CO` (Cost of Goods Sold), `EP` (Expenses), `TX` (Taxation). `AP` is Appropriation A/C.
- **`JournalEntry` Hard Rules**:
  1. Total **Debit must equal Credit** and must be non-zero.
  2. When the Account Book enforces dimension balancing, debits and credits must also balance **within each Project and Department**.
  3. Match `JournalType` to the book's `EntryType`: `0` PaymentMethod (e.g., `BANK`, `CASH`), `1` JournalEntryOnly (e.g., `GENERAL` for `JournalEntry`), `2` A/R or Sales (e.g., `SALES`), `3` A/P or Purchase (e.g., `PURCHASE`). Verify real codes via `get_business_context` or `get_reference_data`.
  4. Supply a verified `taxCode` on any taxable journal line; do not run A/R & A/P Contra or Foreign Currency Revaluation as a raw `JournalEntry`.
- **Automatic Posting Directions by Document Type**:
  - **`PaymentVoucher` (Cash Payment)**: Auto **Cr** Payment Method Bank/Cash account; lines take **Dr** expense/asset/other accounts.
  - **`ReceiptVoucher` (Cash Receipt)**: Auto **Dr** Payment Method Bank/Cash account; lines take **Cr** income/other accounts.
  - **`ARInvoice` / `ARDebitNote`**: Auto **Dr** `SDC`/`SDR`; lines take **Cr** revenue accounts. **`ARCreditNote`** reverses (**Cr** `SDC`/`SDR` / **Dr** return or allowance).
  - **`APInvoice` / `APDebitNote`**: Auto **Cr** `SCC`/`SCR`; lines take **Dr** expense/asset accounts. **`APCreditNote`** reverses (**Dr** `SCC`/`SCR` / **Cr** expense or return).

## 3. Contra, Knock-Off & Multi-Debtor/Creditor Payments

- **A/R & A/P Contra**: When one entity is both customer and supplier, never fake an offset with a raw `JournalEntry` hitting `SDC`/`SCC`/`SDR`/`SCR`. Use A/R & A/P Contra through the book's configured Temporary Contra Account (`tempAccNo`) to knock off both ledgers cleanly.
- **Knock-Off Rules**: Always check `get_open_items` before allocating payments. Never exceed an invoice's remaining open balance, respect the book's knock-off date rule (cannot be earlier than the invoice date when enforced), and never infer knock-offs solely from matching amounts. Unapplied payments remain On-Account until knocked off.
- **Single Payment Offsetting 2 Different Debtors (or Creditors)**: One `ARPayment` / `APPayment` belongs to a single party only—never bundle two parties into one payment or adjust `SDC`/`SCC`/`SDR`/`SCR` directly via `JournalEntry`. Present both official AutoCount options and confirm which the user prefers:
  1. **Option 1 — Two Separate Payments (recommended for drafting)**: Draft two separate `ARPayment` (or `APPayment`) records, one per party knocking off its own open invoices. Remind the accountant to combine both receipts via **`G/L > Bank Slip`** in AutoCount for single-line bank reconciliation.
  2. **Option 2 — Full Payment Under Primary Party + Contra Clearing Account**: Record the full `ARPayment` under Debtor A (leaving Debtor B's share unapplied), create an `ARCreditNote` for Debtor B and a matching `ARDebitNote` for Debtor A posted against the same Contra clearing account. Explicitly remind the accountant in AutoCount to tick **`Is Credit Journal`** on the CN, tick **`Is Debit Journal`** on the DN, and knock off Debtor A's unapplied balance against the new DN (these checkboxes and Bank Slip creation are completed in AutoCount).

## 4. Critical Account Book Settings & Posting Diagnostics

- **Fiscal Year & Period Lock**: Transaction dates must fall inside an active Fiscal Year and unlocked period. When a posting or save fails on date/period restrictions, check `get_reference_data` (`referenceType="accounting_period_status"`) instead of misreporting it as a permission denial.
- **Periodical Stock vs. Live Stock & 5 Costing Methods**: Periodical-stock books take P&L/BS closing stock from **`G/L > Stock Value Maintenance`** (`SBS`/`SOS`/`SCS`); missing monthly stock entries distort COGS and gross profit—flag this when analyzing statements. AutoCount supports `FixedCost`, `WeightedAverage`, `FIFO`, `LIFO`, and `MostRecently` (with optional location/batch grouping and serial-number costing). On `StockAdjustment`, positive quantities require unit cost while negative quantities use system costing.
- **Transfer & Approval Preconditions**: Native `FullTransfer` accepts `FullDetails`, `OneDocumentToOneItem`, or `ManyDocumentToOneItem`. Source documents must belong to the same party, remain active, be approved (when Approval Workflow is enabled), and not already be transferred; preserve source item codes when transferring.
- **Tax Inclusive, Bank Charges, Multi-Currency & Credit Control**:
  - Set `inclusiveTax` from the current source document and company history (`get_business_context`); do not guess blindly.
  - When a Cash Book or Deposit entry includes bank-charge tax, specify a valid `bankChargeTaxCode` (tax cannot be negative or exceed the bank charge).
  - Leave `currencyRate` omitted unless explicitly requested so AutoCount applies the configured rate. Realized FX gain/loss posts at Knock Off; unrealized posts at Foreign Currency Revaluation.
  - Credit and overdue limits may include outstanding `SO`/`DO`/`PO`/`GRN` and post-dated cheques depending on the book's Credit Control settings.
  - Duplicate supplier invoice numbers may be blocked by book policy; check and ask before overriding.
