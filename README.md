[![Umer Azhar, backend developer. RelayCheck simulation of daily Dubai to London handoffs in 2026.](./handoff.svg)](https://azharu6368-ux.github.io/RelayCheck/)

I build tools that explain **why a data pipeline ran early, why an invoice changed, or which street repairs a budget can cover**. I work with Python, SQL and Node.js.

**Open to paid remote internships and freelance projects.** [Message me on LinkedIn](https://www.linkedin.com/in/umer-azhar-4174b7429/) · [Review my DevTrack contribution](https://github.com/Priyanshu-byte-coder/devtrack/pull/5039)

## What breaks when the clocks change?

A Dubai export starts at noon. It runs for 45 minutes and needs a 10-minute buffer. A London dashboard reads the file at 09:15. In winter the file is ready. During British Summer Time, the dashboard reads it **40 minutes early**.

I built **RelayCheck** to catch this before deployment. In the 2026 simulation, moving the London read to 09:55 clears all 210 early reads. I cross-checked 64,774 local-time samples against Python’s `zoneinfo`.

[Run the simulation](https://azharu6368-ux.github.io/RelayCheck/) · [Explore the browser app](https://github.com/azharu6368-ux/RelayCheck) · [Inspect the offline CI check](https://github.com/azharu6368-ux/relaycheck-core)

## More tools to try

| Project | What you can check | Links |
| --- | --- | --- |
| **Curbwise** | Explore 50,098 San Francisco curb-ramp records. At four intersections, a search across 512 plans found five proposed installations that raise the modelled count of corners with both ramps from 10 to 14 out of 16. | [Demo](https://azharu6368-ux.github.io/curbwise/sf.html) · [Code](https://github.com/azharu6368-ux/curbwise) |
| **WhyTheBill** | Trace a ₹21,795 increase in a sample cloud bill to individual line items. Compare two CSV exports locally and separate changes in usage, rates and adjustments. | [Demo](https://azharu6368-ux.github.io/WhyTheBill/) · [Code](https://github.com/azharu6368-ux/WhyTheBill) |
| **DaawatQuote** | See how 50 cancellations affect a caterer’s costs. Move the prep slider, then switch to the guest view to build an itemised enquiry. | [Calculator](https://azharu6368-ux.github.io/DaawatQuote/break-even.html) · [Guest view](https://azharu6368-ux.github.io/DaawatQuote/) · [Code](https://github.com/azharu6368-ux/DaawatQuote) |

## Backend and open-source work

**[DevTrack · PR #5039](https://github.com/Priyanshu-byte-coder/devtrack/pull/5039)** — I submitted a fix for generated résumés and cached drafts appearing in the wrong language. I updated prompt selection, fallback text and cache checks. All 76 tests across four relevant suites passed.

**TriageDesk** — I built a Python and SQLite API that classifies support tickets, detects duplicates and records a reason for each routing decision. I tested it with synthetic tickets.

---

B.Tech in Information Technology · Goel Institute of Technology & Management, Lucknow · Expected 2028
