# Changelog

## 0.6.0 — Phase 5: multi-branch scale (2026-12-09)

Repository renamed to **fitcognix5-16**; the demo now lives at https://wowcars777.github.io/fitcognix5-16/ (Vite base `/fitcognix5-16/` in `web/vite.config.ts`, `.github/workflows/deploy.yml` and the prebuilt `docs/`).

**Multi-branch**
- New **branch manager** role (`MANAGER` on the API, "Manager" in the web and phone demos). The owner sees every branch; a manager sees only their own, and the API refuses (403) a request for any other branch.
- **Franchise onboarding**: eight-step checklist with GSTIN checksum validation; go-live creates the branch (`/api/franchise/applications`, owner only).
- **Branch P&L**: collections, GST, payroll, operating costs, franchise royalty, EBITDA and margin per branch and consolidated (`GET /api/branches/:id/pnl`; web P&L tab with CSV / Excel / PDF).
- **Staff payroll and attendance**: roll call and self clock-in, pay terms, payroll runs (draft → approved → paid) with loss of pay, PT commission, PF, ESI and Karnataka professional tax; payroll registers as CSV / XLSX / PDF and PDF payslips.
- **Member transfers**: value-preserving quotes between price tiers, request → destination approves; the member, membership and login move in one transaction (`/api/transfers`). Members can request a move from the web Membership page.
- **Analytics warehouse**: `BranchMonthlyFact` rebuilt nightly (02:30 IST) or on demand, cross-branch ranking (`GET /api/analytics/branches`) and export. The web admin dashboard shows a cross-branch comparison for the owner.
- Migration `20261209090000_phase5_multi_branch`; seed adds three branch managers, pay terms, last month's staff attendance, expenses, a franchise application and a pending transfer.
- Mobile: Branches screen (owner switcher across branches and the network total; manager pinned to their branch), `lib/domain/branch_ops.dart` mirror with tests, en / hi / kn strings.

**Gaps closed**
- Discount coupons at web checkout (with admin management) and on the invoice; referral code, invites and reward days on the web Membership page.
- Goodwill / medical extension (+7 days) from the admin renewals list.
- GST invoice as PDF: `GET /api/payments/:id/invoice.pdf` (dependency-free PDF writer, `server/src/common/pdf.ts`) and a clean print-to-PDF invoice on the web.
- PDF added to report exports (`/api/reports/export/:kind?format=pdf`) and a one-page owner report on the web admin dashboard.

**Other**
- Web demo roster grown to 860 members across three branches so branch economics are realistic; trainer desk lists the 60 most recent of a trainer's members.
- Negative amounts now render as −₹… instead of ₹-….
- Tests: web `npm test` (form engine + 28 branch-ops checks); server 95 tests (21 new: engine parity with the web, PDF writer, role scoping over HTTP).
