# Phase 1: Domain, API, local Postgres, tax engine

**Goal:** a C# API on your machine that stores dash sessions, earnings and expenses in Postgres and calculates what you owe, with every tax rule covered by xUnit tests.
**Not in Phase 1:** Azure, UI, screenshots, AI. Those are deliberately later phases.

---

## 1. Solution layout

```
DashLedger.sln
src/
  DashLedger.Domain/          entities, enums, tax engine. NO EF, NO ASP.NET references
  DashLedger.Infrastructure/  DbContext, EF configurations, migrations
  DashLedger.Api/             endpoints, DI wiring, appsettings
tests/
  DashLedger.Domain.Tests/    xUnit: pure tax/rule logic (fast, no DB)
  DashLedger.Api.Tests/       xUnit + Testcontainers: real Postgres in Docker
docker-compose.yml            local Postgres
```

**PE:** the tax math lives in a project that knows nothing about databases or web. So you can test it in milliseconds and it can't be broken by a DB change.
**Term:** *Clean/Onion architecture*, dependency rule: `Api → Infrastructure → Domain`, never the reverse.

---

## 2. Data model

### Conventions (apply to every table)

| Rule | Why |
|---|---|
| Money = `decimal` → `numeric(12,2)` | `double` can't represent 0.10 exactly. Money bugs are fireable at a tax firm |
| Miles = `decimal` → `numeric(9,1)` | Odometers show tenths |
| Timestamps = `DateTimeOffset` (UTC) → `timestamptz` | Npgsql throws on non-UTC `DateTime` written to `timestamptz` |
| Calendar days = `DateOnly` → `date` | An expense date has no time zone |
| IDs = `Guid` (v7, `Guid.CreateVersion7()`) | Sortable by creation time, safe to generate client-side (iPhone Shortcut later) |
| Enums stored as **strings** | Readable in SQL/Power BI; reordering an enum can't corrupt data |
| `CreatedAt` / `UpdatedAt` on every table | Set automatically in `SaveChangesAsync` |

### Tables

**AccountOwner**: whose name is on the 1099. Deductions belong to this person.
| Column | Type | Notes |
|---|---|---|
| Id | Guid PK | |
| DisplayName | text | |
| EntraObjectId | text? unique | Null until Phase 3 (Entra ID) |

**TaxYear**: per-year IRS/SSA constants. *(I renamed your `MileageRate`; see "Pushback" below.)*
| Column | Type | Notes |
|---|---|---|
| Year | int PK | |
| MileageRatePerMile | numeric(5,3) | 2025 = 0.700, 2026 = 0.725 |
| SocialSecurityWageBase | numeric(12,2) | 2026 = 184,500 (verify on ssa.gov) |
| SeTaxMinimum | numeric(12,2) | 400.00. No SE tax below this |
| SourceUrl | text | Where you verified it |

**TaxSettings**: your choices, per owner per year. Unique `(AccountOwnerId, Year)`.
| Column | Type | Notes |
|---|---|---|
| Id | Guid PK | |
| AccountOwnerId | FK | |
| Year | int FK → TaxYear | |
| VehicleMethod | enum `StandardMileage` / `ActualExpenses` | Drives the gas/repairs flag |
| IncomeTaxRateEstimate | numeric(5,4) | e.g. 0.1200. Your estimate, labeled as one |
| StateIncomeTaxRate | numeric(5,4) | Texas = 0 |

**DashSession**: one stretch of dashing, odometer to odometer. This is where *all* miles come from.
| Column | Type | Notes |
|---|---|---|
| Id | Guid PK | |
| AccountOwnerId | FK | |
| StartedAt / EndedAt | timestamptz / timestamptz? | Null EndedAt = in progress |
| StartOdometer / EndOdometer | numeric(9,1) / numeric(9,1)? | CHECK `EndOdometer >= StartOdometer` |
| StartOdometerScreenshotId / End… | FK? | Phase 4 |
| Notes | text? | |
Miles = `End − Start`, **computed, not stored**. Stored derived values drift out of sync.

**EarningsEntry**: *missing from your list; added.* Income for a day or session from the DoorDash earnings screen.
| Column | Type | Notes |
|---|---|---|
| Id | Guid PK | |
| AccountOwnerId | FK | |
| DashSessionId | FK? | Optional link |
| Date | date | |
| BasePay, Tips, Adjustments | numeric(12,2) | Adjustments = peak pay, challenges, etc. |
| ActiveMinutes, Deliveries | int | |
| OnOrderMiles | numeric(9,1)? | DoorDash's number, for comparison only |
| SourceScreenshotId | FK? | Phase 4 |

**Expense**
| Column | Type | Notes |
|---|---|---|
| Id | Guid PK | |
| AccountOwnerId | FK | |
| Date | date | |
| Category | enum | `Parking, Tolls, Phone, Gear, CarLoanInterest, Gas, Repairs, CarWash, Insurance, Other` |
| Amount | numeric(12,2) | CHECK `> 0` |
| BusinessPercent | numeric(5,2) | 0–100, default 100 (phone ≈ your real %) |
| Description | text? | |
| ReceiptScreenshotId | FK? | Phase 4 |
Deductibility is **not a column**. It's computed from `Category` + `TaxSettings.VehicleMethod`. If it were stored, switching methods would leave stale flags.

**Screenshot**: Phase 4 *(designed now, migrated then)*
| Column | Type | Notes |
|---|---|---|
| Id | Guid PK | |
| AccountOwnerId | FK | |
| Kind | enum `Odometer, Earnings, Offer, OrderUpdate, Receipt` | |
| BlobPath | text | |
| Status | enum `Uploaded, Extracted, Reviewed, Rejected, Failed` | Review = human in the loop |
| ExtractedJson | jsonb? | Raw model output, kept for audit |
| ReviewedJson | jsonb? | What you confirmed |
| ModelName | text? | Which model produced it |

**Order**: Phase 5 *(designed now, migrated then)*
| Column | Type | Notes |
|---|---|---|
| Id | Guid PK | |
| DashSessionId | FK | Owner comes through the session |
| Status | enum `Offered, Accepted, Declined, PickedUp, Delivered, Cancelled` | Current state only |
| OfferedAt | timestamptz | |
| Restaurant | text | |
| OfferPay | numeric(12,2) | |
| OfferMiles | numeric(9,1) | |
| CustomerDistanceMiles, DropoffZone | nullable | Filled after accept |
| FinalPay | numeric(12,2)? | Tips can change after delivery |
| Decision, DecisionReason | enum?, text? | Output of *your* rules, e.g. "$1.62/mi < $2.00 min" |
| RuleSnapshot | jsonb? | The rule values used, so old decisions still make sense after you change rules |

**OrderEvent**: Phase 5. Append-only history. **Never updated or deleted.**
| Column | Type | Notes |
|---|---|---|
| Id | Guid PK | |
| OrderId | FK | |
| FromStatus / ToStatus | enum? / enum | |
| OccurredAt | timestamptz | |
| ScreenshotId | FK? | |
**Term:** *state machine + audit log.* `Order.Status` is "where it is now"; `OrderEvent` is "how it got there".

### Pushback on your spec

1. **`MileageRate` → `TaxYear`.** Your SE formula is wrong above the Social Security wage base (12.4% stops there; 2.9% Medicare doesn't). The wage base is a per-year number too. One table of year constants, not one table per constant. You won't earn $184k dashing, but at a tax firm "it's fine for my numbers" is not an answer.
2. **AccountOwner "on everything" → on aggregate roots only** (AccountOwner, TaxSettings, DashSession, EarningsEntry, Expense, Screenshot). `Order` gets its owner through `DashSession`. Copying the FK everywhere lets an order end up with a different owner than its session. **Term:** *denormalization*; do it only for a measured performance reason.
3. **You had no income table.** Order pay is unreliable for taxes: tips change, and you won't screenshot every order. `EarningsEntry` is the income source; at year end, reconcile it against the 1099-NEC (the 1099 wins).
4. **Only Phase 1 tables get migrated now:** AccountOwner, TaxYear, TaxSettings, DashSession, EarningsEntry, Expense. Screenshot/Order/OrderEvent are designed but added when their feature lands. **Term:** *YAGNI*. Migrations make adding tables cheap; unused tables are dead weight.

---

## 3. Tax engine spec (you write this, I review)

Pure static functions in `DashLedger.Domain/Tax/`. No DB, no `DateTime.Now`; pass the date in.

| Rule | Spec | Test cases (expected) |
|---|---|---|
| Rounding | One helper: `Math.Round(x, 2, MidpointRounding.AwayFromZero)`. C#'s default is **banker's rounding** | `2.345 → 2.35` (default would give 2.34) |
| Mileage deduction | `miles × TaxYear.MileageRatePerMile` | 1,000 mi in 2026 → **725.00**; year missing from table → throws, no silent default |
| Expense deductibility | Gas/Repairs/CarWash/Insurance → `NotDeductibleUnderStandardMileage` when method = StandardMileage. Parking, Tolls, Phone, Gear, CarLoanInterest → deductible × BusinessPercent | Phone $80 @ 40% → **32.00**; Gas under StandardMileage → 0 + flag |
| Net profit | gross income − mileage deduction − deductible expenses (can be negative) | |
| SE tax | `base = net × 0.9235`; if `base < 400` → 0; else `min(base, wageBase) × 0.124 + base × 0.029` | net 10,000 → **1,412.96**; net 434 → **61.32**; net 433 → **0.00**; net −500 → **0.00** |
| Half-SE deduction | `SE tax / 2` | net 10,000 → **706.48** |
| Set-aside | `SE tax + max(0, net − halfSE) × incomeRate + same × stateRate` (an estimate, label it) | |
| Quarter mapping | Jan–Mar → Q1, **Apr–May** → Q2, **Jun–Aug** → Q3, Sep–Dec → Q4. Quarters are uneven | May 31 → Q2; Jun 1 → Q3 |
| Due dates | Apr 15, Jun 15, Sep 15, Jan 15 (next year). Weekend/federal holiday → next business day | Q4 2026 → **Fri Jan 15 2027**; Q4 2027 → **Tue Jan 18 2028** (Jan 15 = Sat, Jan 17 = MLK Day) |
| QBI | Not computed. Summary returns a note: "QBI deduction (up to 20%) applied at filing" | |

---

## 4. Board tickets: Epic "Phase 1: Domain & Tax Engine"

**Owner** column: **Me** = I generate it and you review it; **You** = you write it and I review it like a PR.

| # | Story | Pts | Owner | Acceptance criteria |
|---|---|---|---|---|
| 1 | Spike: C# essentials (4h timebox) | 2 | You | Console kata: `record Order(decimal Pay, decimal Miles)`; LINQ for avg $/mi, best order, total; uses nullable refs, `async Main`. Notes in `docs/learning.md` |
| 2 | Dev environment + Azure DevOps Boards | 1 | You | All install checks pass (section 5); Azure DevOps org + project; these tickets imported; Boards ↔ GitHub connected so `AB#12` in a commit links the ticket |
| 3 | Solution scaffold + local Postgres | 2 | Me | Layout from section 1; `docker compose up -d` starts Postgres 17; `dotnet build` + `dotnet test` green; `.editorconfig`, nullable + warnings-as-errors on |
| 4 | Entities, enums, EF configurations | 3 | Me | Phase 1 tables only; conventions from section 2; CHECK constraints in configs |
| 5 | First migration + seed TaxYear 2025/2026 | 2 | Me | `dotnet ef database update` creates schema; seed via `HasData`; you can explain every line of the migration file |
| 6 | Tax: rounding, mileage, expense rules | 5 | You | All section 3 cases for those rows pass; rule is a `switch` expression on `Category` |
| 7 | Tax: SE tax, half-SE, set-aside | 5 | You | All section 3 cases pass; wage-base test included |
| 8 | Tax: quarters + due dates | 3 | You | Quarter mapping + weekend/holiday shift; MLK 2028 case passes; holidays passed in, not hardcoded inside the function |
| 9 | API: sessions, earnings, expenses CRUD | 5 | Me scaffolds, You validate | Endpoints + DTOs (entities never returned directly); validation (end odometer ≥ start, amount > 0) is yours; 400/404 correct; `ProblemDetails` errors |
| 10 | API: `GET /tax/summary?year=2026` | 3 | You | Returns gross, deductions (with flagged items), net, SE tax, half-SE, set-aside per quarter, next due date, QBI note |
| 11 | Integration tests (Testcontainers) | 3 | Me + You | Spins real Postgres; one happy path per endpoint + one 400 + one 404 |

**34 pts.** One branch + PR per story, `AB#<id>` in the commit message.

---

## 5. Timeline: honest version

You have ~5 weeks before mid-January. Six phases will not fit.

| Window | Phase |
|---|---|
| Dec 10 – Dec 21 | **1** (this doc) |
| Dec 22 – Jan 2 | **2** Angular (minimal: 3 pages, 1 chart) |
| Jan 3 – start | **3** Entra, Key Vault, Bicep, pipeline |
| During apprenticeship | 4–6 |

Phases 1 and 3 are the ones that map directly to alliant's work (C#/EF and Azure/DevOps). If something slips, cut Phase 2 scope, not 3.
