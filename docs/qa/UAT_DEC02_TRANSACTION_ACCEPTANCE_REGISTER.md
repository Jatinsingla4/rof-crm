# UAT-DEC02 Transaction Acceptance Register

Prepared 2 Dec 2026. **Environment status: NOT READY.** No scenario has been executed. No result below is a test result.

## 0. Rules for every scenario

- Run only on the isolated UAT deployment (section 1). Stop at once if any step could touch production data or an external system.
- Maker and checker are different logins (UAT-MAKER, UAT-CHECKER, section 1). Never test with a super_admin login except where a scenario says so.
- Every record created is prefixed `UAT-DEC02` and entered in the Record Log (section 4) when created.
- Do not turn on or change any flag or statutory value unless the scenario's "Required configuration" says so and ROF has approved it in writing.
- Status is one of PASS, FAIL, BLOCKED, NOT EXECUTED. Only the independent QA tester sets PASS or FAIL. Developer smoke runs must be labelled "DEV SMOKE" and never count as acceptance.
- Default cleanup (C1) is to discard the UAT database. Nothing is deleted from a shared database.

## 1. Environment (measured on 2 Dec 2026; database rows updated 3 Dec 2026)

| Item | State | Evidence |
|---|---|---|
| Vercel project | One project, `rof-crm` (team threezinc). Git auto-deploy is off (`vercel.json`). | Vercel project and deployment list |
| Latest deployment | Production: `READY`, commit `b6181e5` (merge of PR 17). | Vercel deployment list |
| UAT preview deployment | **Exists (3 Dec 2026).** `https://rof-moimk8s9v-threezinc.vercel.app` (id `dpl_GpCUFABbAvLGo5HqBxVnLkC5VmdF`), `target` null (Preview, not production), `READY`, built from a clean checkout of `b6181e527f98878aeead7b8b4cc9f3edc609ad6a`. `GET /api/health` returns 200 (the app accepted `APP_ENV=staging`). Vercel SSO protection is on. | Vercel deployment record, health call |
| Environment variables | Production keeps its 6 (`APP_ENV`, `DATABASE_URL`, `ENCRYPTION_KEY`, `JWT_SECRET`, `NODE_ENV`, `SMTP_SECRET`), unchanged (created 27 to 49 days ago). **Preview now has 5, added 3 Dec:** `DATABASE_URL` (pooled UAT string), `APP_ENV=staging`, `NODE_ENV=production`, new random `JWT_SECRET`, new random `ENCRYPTION_KEY`. All sensitive. No `SMTP_SECRET` in Preview. | Vercel env list (values hidden) |
| Neon access | `neon` CLI signed in (3 Dec) to org `Jatin` (`org-dawn-mode-01416344`). Neon connector still not authorised. | CLI check |
| Isolated Neon database | **Exists (3 Dec).** Separate Neon project `rof-crm-uat-dec02` (`patient-sun-33879915`), region `aws-ap-southeast-1`, database `neondb`. Not a branch of production (`ROF`, `muddy-fog-93444826`). Baseline schema (123 tables) and seed loaded, migrations run to 156 (`All migrations completed`). Host differs from the production host (checked before every write). Two seed migrations logged errors and were skipped by the runner (006 document templates, 048 TDS sample data). Connection string not recorded here. | Neon CLI, migration log |
| Preview deployment on isolated DB | **Exists**, using the Preview-scoped UAT `DATABASE_URL`. A database round trip through the app has not been shown yet (needs a login, M4). | Vercel env list |
| Local database | No `psql` or Docker on this machine. | Shell check |
| Maker and checker accounts | **Exist (3 Dec).** `UAT-DEC02-MAKER` (`17ff8e92-cea4-408e-8a9d-09d39ae00bd8`, role `project_manager`, maker on new_applicant, edit_applicant, unit_shifting, applicant_transfer, broker_payment_entry, receipt, interest_waiver, jv_refund_drcr, broker_range_entry; no checker right) and `UAT-DEC02-CHECKER` (`d51bc87e-a21f-47f1-992a-a413b5e27ccb`, role `accounts_finance`, checker on receipt, interest_waiver, jv_refund_drcr, broker_range_entry, company_rebate; no maker right). Neither is super_admin. Both can log in on the preview (login call returned success for each). Both have unit-status access `all` (set 4 Dec: they were first created with `none`, which in this app shows no units at all; corrected on the UAT database). The roles are the developer's choice, not an ROF decision: if QA finds a screen blocked by role, report it as BLOCKED and ROF decides. Passwords are in a local owner-only file, not in this repo; hand over by password manager. | DB read, login call |
| Skipped migrations (checked 7 Dec) | **006** (9 base document templates) fails on an unescaped apostrophe (`We're`, line 1187, inside an `E'...'` string), so on any fresh database the whole migration is rolled back. A one-character fix (`We''re`) was applied to a disposable copy of the UAT database and the migration then ran: 9 templates added (NOC, possession, cancellation, welcome, custom, BBA, plus allotment, demand and receipt duplicating 3 existing global ones) and one extra project `ROF Standard Templates`. **Not applied to the UAT database and not changed in the repository**: it adds a project without the `UAT-DEC02` prefix and duplicate template types, and no scenario of the 18 uses documents. The UAT database already holds 5 global templates (ATS, conveyance deed, allotment, payment receipt, demand letter), so "no templates" is wrong; the missing ones are NOC, possession, cancellation, welcome, custom and BBA. **048** (demo TDS rows for three named customers who exist only in the original database) fails on a foreign key and is rolled back: no rows, no scenario impact. | Migration log, disposable-branch run |
| Fixture creation (developer smoke test, 7 Dec, not an acceptance test) | On a disposable copy of the UAT database behind a scratch preview of `b6181e5` (both deleted afterwards): `UAT-DEC02-MAKER` created a tower, a unit and an applicant (HTTP 201 each) and listed the unit; `UAT-DEC02-CHECKER` was refused (HTTP 403) when creating an applicant and a tower. So no separate setup account was needed. A booking, payment plan and receipts were not tried. The UAT database itself was not written to. | HTTP calls |
| Seeded default account | The migrations seed `testuser@rof.com` as **super_admin with the published password `password123`** (migration 059). On the UAT database it was **disabled** on 3 Dec (`is_active` false, token version raised); a login attempt with it now returns 401. **Production checked 3 Dec 2026 (one read-only query, approved by the owner): the account does not exist** (no row by id `ffffffff-ffff-ffff-ffff-ffffffffffff` or by email), so nothing to disable there. Production has 2 active super_admin users. No production write was made. | DB read, login call |
| UAT master data | `UAT-DEC02 Company` (`9b2b6242-d1c1-4364-948e-5067d1b40fb8`) and `UAT-DEC02 Project` (`92d5e20f-e50d-4f47-89d0-2c2d1515e211`, RERA and licence fields hold the synthetic text `UAT-DEC02-SYNTHETIC`). Both users are linked to them. **No towers, units, applicants or receipts exist yet**: each scenario creates its own `UAT-DEC02` test data. | DB read |
| Production protection | No write, deploy or env change was made to the production Neon project or to Vercel. Production was only read: host name compared, then on 3 Dec one read-only query on `users` (default account and super_admin count; no password hashes or customer data). | CLI calls |

**Deployed commit for UAT:** none yet. Production runs `b6181e5`. The UAT deployment should be built from `b6181e5` (current `main`) so QA tests what is live.

### Manual steps needed (nothing below has been done)

| # | Step | Owner |
|---|---|---|
| M1 | **DONE 3 Dec by the developer (see section 1); the only open part is the hand-off of the connection string to the Vercel owner.** Create a **new, separate Neon project** `rof-crm-uat-dec02` (not a branch of production, which would copy real customer data). Load `packages/api/src/db/baseline/schema_baseline.sql` and `seed_minimal.sql`, then run `npm run db:migrate` to reach migration 156. Send the connection string to the Vercel owner through the team password manager only. | Neon owner (server team) |
| M2 | **DONE 3 Dec by the developer.** In Vercel project `rof-crm`, add **Preview-scoped** variables: `DATABASE_URL` (the M1 string), `APP_ENV=staging`, `NODE_ENV=production`, fresh `JWT_SECRET`, fresh `ENCRYPTION_KEY`. Do not copy production values. Leave `SMTP_SECRET` unset so no mail password can be saved or sent. | Vercel owner |
| M3 | **DONE 3 Dec by the developer (see section 1); open: QA access to the SSO-protected URL.** Deploy commit `b6181e5` as a Preview (`vercel deploy` from a clean checkout, or the dashboard). Record the URL and the full SHA. Vercel SSO protection is on, so the QA testers must be team members or get a bypass link from the Vercel owner. | Vercel owner |
| M4 | **DONE 3 Dec by the developer (see section 1), except units and the credential hand-over.** On the UAT database only: create project `UAT-DEC02 Project`, a company, one unit set, and the logins UAT-MAKER (create receipts, no approval right) and UAT-CHECKER (approval right, no creation right). Leave `super_admin` for the owner only. Give each a one-time password through the password manager. | Application admin (ROF) |
| M5 | Read the five settings in section 2 on the UAT deployment and write the values into the table. | Application admin |
| M6 | For UAT-18: load the dependencies in section 5. | ROF Finance |

### Confirmations to be given by the server team (none given yet)

- Database host of the UAT deployment differs from the production host: **UNCONFIRMED**
- No production environment variable is present in the Preview scope: **confirmed 3 Dec** from the env list (Preview holds only the 5 new variables; the values were generated or read for UAT, none copied from production).
- `cron` (`/api/cron/daily-status`) does not run on Preview: expected, since Vercel runs crons on production only. **UNCONFIRMED**
- Mail sending is impossible in UAT (no `SMTP_SECRET`): **no `SMTP_SECRET` in Preview, confirmed 3 Dec.** Not proven by a send attempt.

## 2. Configuration state

The values below were read on 3 Dec 2026 from the `global_settings` table of the UAT **database** (read only, nothing changed). No UAT application deployment exists yet, so the value the running app sees is still unconfirmed (M5).

| Setting | Default in code | Runtime value | Effect on acceptance testing |
|---|---|---|---|
| `agreement_snapshot_v1` | off (migration 152) | **off** (UAT DB) | Off: no booking-specific price snapshot is stored. UAT-01 then tests the existing behaviour only. Needs ROF approval to turn on. |
| `receipt_allocation_v1` | off (migration 152) | **off** (UAT DB) | Off: no persisted allocation rows. UAT-03 and UAT-05 can check balances and the derived ledger, not stored allocation rows. |
| `commission_requires_cleared_v1` | off (migration 154) | **off** (UAT DB) | Off: commission is not blocked by uncleared money. UAT-17 records current behaviour; enforcement stays open. |
| Cash receipt limit (`cash_receipt_limit_inr`, `_scope`, `_mode`) | 0 (off), receipt, warn (migration 155) | **0, receipt, warn** (UAT DB) | 0 means no limit. The amount is ROF Finance decision BR-11, so no cash-limit scenario can pass. |
| `people_id_full_roles` | empty (migration 156) | **empty** (UAT DB) | Empty: identity numbers masked for all roles. Tests of identity-number visibility depend on this. |

Do not change any of these without explicit approval.

## 3. Scenarios

Common to all: test data is created under project `UAT-DEC02 Project`, with applicants and bookings named `UAT-DEC02-<scenario>`. Evidence columns are empty until QA executes. Records created: none yet.

### UAT-01 Booking price differs from unit-master price
- Original QA: QA-001, QA-005, QA-032
- Required configuration: `agreement_snapshot_v1` state recorded. Approved GST mapping per charge head.
- Test data: unit with master price 55,00,000; booking agreed at 54,00,000 (the Rs 1,00,000 inaugural discount pattern).
- Steps: 1. Maker creates the booking at the agreed price. 2. Open Applicant File (pricing summary, tax breakup, schedule), Demand Status, Customer Due Summary.
- Expected: all screens use the booking price and its GST. Header, breakup and schedule GST agree within Rs 1 per row.
- Actual: ____ | Evidence: ____ | Records created: ____
- Cleanup: C1.
- Status: **NOT EXECUTED**

### UAT-02 Partial receipt
- Original QA: QA-033, QA-034
- Required configuration: none beyond defaults.
- Test data: one instalment of a known amount; receipt of 40% of it.
- Steps: maker records, checker approves, clearance recorded.
- Expected: receipt plus outstanding principal equals the instalment on Demand Status, Due Summary and Applicant File.
- Actual / Evidence / Records created: ____
- Cleanup: C1.
- Status: **NOT EXECUTED**

### UAT-03 Receipt exceeds instalment
- Original QA: QA-008, QA-014, QA-033; ROF decision BR-09
- Required configuration: `receipt_allocation_v1` state recorded.
- Test data: instalment X; receipt X plus 25,000.
- Steps: record, approve, clear; view Demand Status and the allocation ledger.
- Expected: 25,000 shown once as unapplied credit; collections not counted twice.
- Actual / Evidence / Records created: ____
- Cleanup: C1.
- Status: **NOT EXECUTED**

### UAT-04 Pending receipt
- Original QA: QA-014, QA-026, QA-033
- Required configuration: none.
- Test data: receipt left in pending state.
- Steps: record only; open Collection report, Demand Status, Due Summary.
- Expected: pending money is not in realised collections and does not mark an instalment paid.
- Actual / Evidence / Records created: ____
- Cleanup: C1.
- Status: **NOT EXECUTED**

### UAT-05 Bounced receipt
- Original QA: none direct (QA-008, QA-033 for balances); reversal treatment awaits BR-09
- Required configuration: `receipt_allocation_v1` state recorded.
- Test data: a cleared cheque receipt, then marked bounced.
- Steps: record, approve, clear, mark bounced.
- Expected: balances and allocations return to the approved reversal treatment. If ROF has not approved one, record the behaviour seen and mark the result accordingly.
- Actual / Evidence / Records created: ____
- Cleanup: C1.
- Status: **NOT EXECUTED**

### UAT-06 Clearance before approval
- Original QA: QA-031, QA-012
- Required configuration: none.
- Test data: receipt in pending state.
- Steps: try to clear it as a user holding the clearance right, via the screen and via a direct API call.
- Expected: server rejects (409 or 4xx) and the receipt state is unchanged.
- Actual / Evidence / Records created: ____
- Cleanup: C1.
- Status: **NOT EXECUTED**

### UAT-07 Maker attempts self-approval
- Original QA: QA-010
- Required configuration: record whether the `super_admin` exemption applies (ROF policy decision open).
- Test data: receipt created by UAT-MAKER.
- Steps: UAT-MAKER tries to approve; repeat by API.
- Expected: server rejects. Also try as super_admin and record the result without judging it.
- Actual / Evidence / Records created: ____
- Cleanup: C1.
- Status: **NOT EXECUTED**

### UAT-08 Separate checker approval
- Original QA: QA-010
- Required configuration: none.
- Test data: receipt from UAT-07.
- Steps: UAT-CHECKER approves.
- Expected: approval succeeds; audit trail shows maker, checker, time and old and new state.
- Actual / Evidence / Records created: ____
- Cleanup: C1.
- Status: **NOT EXECUTED**

### UAT-09 Invoice against unapproved receipt
- Original QA: QA-031, QA-003
- Required configuration: project GSTIN and financial year set on the UAT project (needs an approved test value, not a real one); gate `gst_invoice_requires_cleared` state recorded.
- Test data: unapproved receipt.
- Steps: generate a GST invoice for it.
- Expected: server rejects.
- Actual / Evidence / Records created: ____
- Cleanup: C1.
- Status: **NOT EXECUTED**

### UAT-10 Invalid buyer GSTIN
- Original QA: none (post-QA change, commit `0d22f78`); QA-003 for project GSTIN
- Required configuration: none.
- Test data: GSTINs with a wrong length, wrong pattern and a valid pattern with a bad checksum.
- Steps: save each on an applicant and on an invoice.
- Expected: all three rejected with "is not a valid GSTIN".
- Actual / Evidence / Records created: ____
- Cleanup: C1.
- Status: **NOT EXECUTED**

### UAT-11 NRI/OCI/PIO applicant
- Original QA: none. No rule recorded in the register.
- Required configuration: none. ROF Finance rule not approved.
- Test data: applicant of each type.
- Steps: create booking, receipt and invoice.
- Expected: record the implemented behaviour only. **Statutory acceptance stays BLOCKED until ROF Finance approves the rule.**
- Actual / Evidence / Records created: ____
- Cleanup: C1.
- Status: **NOT EXECUTED** (statutory acceptance BLOCKED)

### UAT-12 Reversal dated before invoice
- Original QA: QA-002
- Required configuration: as UAT-09.
- Test data: a generated invoice dated D.
- Steps: reverse it with a date before D.
- Expected: server rejects the date.
- Actual / Evidence / Records created: ____
- Cleanup: C1.
- Status: **NOT EXECUTED**

### UAT-13 Receipt cancellation and invoice reversal
- Original QA: QA-002 (accounting treatment awaits ROF)
- Required configuration: as UAT-09.
- Test data: receipt with a live invoice.
- Steps: try to cancel the receipt; reverse the invoice with a credit note; cancel the receipt.
- Expected: the first step is refused; after the credit note the cancel succeeds; the original rows stay visible and the audit trail is complete.
- Actual / Evidence / Records created: ____
- Cleanup: C1.
- Status: **NOT EXECUTED**

### UAT-14 Cancelled booking transaction restrictions
- Original QA: QA-012, QA-015, QA-032
- Required configuration: none.
- Test data: booking with receipts and demands, then cancelled.
- Steps: try a new receipt, demand raise, deposit and clearance; open history screens and reports.
- Expected: new transactions rejected by the server; history still viewable.
- Actual / Evidence / Records created: ____
- Cleanup: C1.
- Status: **NOT EXECUTED**

### UAT-15 Duplicate registration
- Original QA: QA-017, QA-024
- Required configuration: none.
- Test data: two bookings with the same registration number and, separately, the same form number.
- Steps: create the second one; also by direct API call.
- Expected: server rejects both duplicates.
- Actual / Evidence / Records created: ____
- Cleanup: C1.
- Status: **NOT EXECUTED**

### UAT-16 Partial-payment interest
- Original QA: QA-026; ROF decisions BR-05, BR-06, BR-08
- Required configuration: interest master rate set to a stated test rate; BR-06 basis (receipt date or clearing date) recorded as approved.
- Test data: instalment overdue with two part-payments on known dates.
- Steps: run the interest calculation; recompute by hand over each interval of outstanding principal.
- Expected: system interest equals the hand calculation to the rupee.
- Actual / Evidence / Records created: ____
- Cleanup: C1.
- Status: **NOT EXECUTED**

### UAT-17 Broker commission eligibility
- Original QA: QA-009
- Required configuration: `commission_requires_cleared_v1` state recorded (do not change).
- Test data: broker with a booking whose booking amount is received but not cleared.
- Steps: try to pay commission.
- Expected: record current behaviour. If the flag is off, payment goes through and enforcement stays **open**, not failed.
- Actual / Evidence / Records created: ____
- Cleanup: C1.
- Status: **NOT EXECUTED**

### UAT-18 ROF ALANTE A-101 historical simulation
- Original QA: A-101 basis; ROF decisions BR-01 to BR-08
- Required configuration: see section 5.
- Test data: synthetic copy of the legacy case on `UAT-DEC02` records. No real customer data is copied.
- Steps: not defined until section 5 is complete.
- Expected: all values reconcile to the approved historical reference.
- Actual / Evidence / Records created: ____
- Cleanup: C1.
- Status: **BLOCKED** (section 5)

## 4. Record Log (fill during execution)

| Time | Scenario | Table or screen | Record ID | Created by | Cleanup done |
|---|---|---|---|---|---|
| - | - | No records created. | - | - | - |

## 5. UAT-18 prerequisites

Checked only against the documents in the repository. The environment itself could not be checked because none exists.

| Dependency | Status | Source |
|---|---|---|
| Approved historical reference (values for the legacy case) | A reconciliation file exists in `docs/applicant-file-reconciliation/`. Whether ROF has signed it as the approved reference is **not recorded**. | repo |
| Financial years back to 2020 and the GST slabs per year | **Not confirmed in any environment.** Rates BR-12 and BR-13 are recorded as empty; do not invent them. | memory of BR decisions, `I_RELEASE_VERDICT.md` |
| Project GSTIN for the simulation project | **Missing.** Needs a test value approved by ROF Finance. | `I_RELEASE_VERDICT.md` |
| GST rate per charge head (BR-07) and affordable-housing eligibility (BR-02) | Defaults approved 16 Nov per project notes; confirm they are loaded in UAT. | `E_BUSINESS_DECISION_REGISTER.md` |
| Allotment date basis (BR-01), rounding basis (BR-03/BR-04), holiday roll (BR-05), interest basis (BR-06), GST on interest (BR-08) | Confirm each is set in UAT. | `E_BUSINESS_DECISION_REGISTER.md` |
| Receipt dates, charge heads, interest master 15%, 8-row schedule | Described in the reconciliation README. Must be loaded as synthetic `UAT-DEC02` data. | `docs/applicant-file-reconciliation/README.md` |

## 6. Cleanup procedures

- **C1 (default):** discard the UAT Neon project or reset its branch. Nothing else to remove.
- **C2 (only if the UAT database must be kept):** for each Record Log row, cancel or reverse through the application, never by SQL delete, so the audit trail is kept.
