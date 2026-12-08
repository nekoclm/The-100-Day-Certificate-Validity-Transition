# The 100-Day Certificate Validity Transition

**An Enterprise Survival Checklist for March 15, 2027 and the 47-Day TLS Lifecycle Ahead**

By **Eric Lindquist** — Principal Consultant, [Neko Consulting](https://nekoclm.com)

---

## Why This Repository Exists

The CA/Browser Forum ballot shrinking maximum publicly trusted TLS certificate lifetimes—and Domain Control Validation (DCV) data reuse windows—is compressing enterprise renewal cycles faster than manual processes can survive:

| Effective Date | Max TLS Validity | Max DCV Reuse | Approx. Renewal Cadence | Status |
| :--- | :--- | :--- | :--- | :--- |
| **March 15, 2026** | 200 days | 200 days | ~1.8 renewals / year | Active baseline |
| **March 15, 2027** | **100 days** | **100 days** | **~3.6 renewals / year** | **Immediate target** |
| **March 15, 2029** | **47 days** | **10 days** | **~7.8 renewals / year** | **End-state target** |

When validity drops to 100 days—and DCV reuse eventually drops to 10 days—manual CSR generation, email-based domain validation, hardcoded certificate thumbprints, and CAB-gated renewals become guaranteed outage triggers.

This repository provides a **living, practitioner-focused checklist and architectural guide** designed to help organizations eliminate operational bottlenecks before the March 15, 2027 cutoff.

---

## Who This Is For

* **InfoSec & PKI Managers** planning ownership, policy updates, Standard Change approvals, and alerting SLAs
* **Security & Enterprise Architects** evaluating Native ACME vs. Enterprise CLM (Venafi TPP / TLS Protect Cloud) and hybrid ACME-proxy patterns
* **IAM, PKI & Infrastructure Engineers** automating DCV (`_acme-challenge` CNAME delegation), tuning renewal thresholds, validating CA connectors, and eliminating brittle manual workflows

---

## What's Covered

* **Scope & Key Definitions:** Distinguishing publicly trusted TLS subscriber certificates from internal PKI, code signing, and SSH credentials, plus clear definitions for validity periods vs. DCV reuse windows.
* **Immediate Preparation Checklist (Pre-March 15, 2027):** Actionable readiness checks across:
  * Operational ownership & corporate PKI standards
  * Network TLS discovery & team-based inventory hygiene
  * CLM / Venafi pipeline tuning, renewal thresholds, and non-prod driver/connector testing
  * Automated DCV (`DNS-01` / `HTTP-01` and CNAME delegation)
  * Pre-approved Standard Changes & day-1 renewal failure alerting
* **ACME vs. Enterprise CLM Trade-Offs:** Side-by-side comparison, where native ACME breaks at enterprise scale, and the **Hybrid ACME Proxy** pattern using Venafi TPP / TLSPC.
* **Workload Decision Matrix:** Practical routing guidance across Direct ACME, CLM-Proxied ACME, and Push/Agent orchestration.
* **Anti-Patterns to Eliminate Now:** Manual push queues, leaf pinning/hardcoded thumbprints, excessive wildcard reliance, T-minus-7 renewal triggers, expiry-segmented policy trees, and unrotated service accounts.

---

## Repository Contents

* [`100daycertvalidity.checklist.odt`](./100daycertvalidity.checklist.odt) — LibreOffice Writer version of the checklist 
* [`100daycertvalidity.checklist.docx`](./100daycertvalidity.checklist.docx) / `.pdf` — Formatted document edition for offline sharing and internal distribution

---

## How to Use & Maintain

1. **Fork or clone** the checklist into your internal engineering wiki or issue tracker to baseline your current CLM/PKI readiness.
2. **Start with discovery, ownership, and DCV automation** before tuning renewal thresholds or onboarding new endpoints.
3. **Watch this repository** for updates as CA/B Forum timelines progress and real-world edge cases emerge across enterprise environments.

Issues and pull requests with practical field notes, edge cases, or suggestions are welcome.

---

## Advisory & Contact

Need a second set of eyes on your CLM architecture, Venafi TPP/TLSPC policy structure, or 100-day readiness plan?

* **Website:** [nekoclm.com](https://nekoclm.com)
* **Direct Technical Advisory:** `contact@nekoclm.com`
