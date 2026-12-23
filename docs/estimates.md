# Sprint estimates and actuals

One-week sprint: December 23–29, 2026. Estimated effort until local deployment: 16 hours plus
2 hours contingency; hard ceiling 20 hours. Vite dev server counts as deployment. Includes
manual verification, review and deployment effort. Calendar waits are separate; feedback
assumed within one working day. No comparable completed delivery history or actual hours.

| Task | Size | Estimated contribution until deployed | Dependencies / assumptions | Actual hours |
| --- | --- | --- | --- | --- |
| S1-001 planning | S | 2h | Human-approved package; setup prerequisite | Unknown |
| S1-002 database/API/runtime | M | 6h | Human merge of setup/planning; Docker/images available | Unknown |
| S1-003 expense screen | M | 4h | Human merge of S1-002 | Unknown |
| S1-004 deployment/acceptance | M | 4h | Human merges of S1-002/S1-003; local runtime usable | Unknown |
| Shared contingency | — | 2h | No scope expansion; report forecasts above 20h | — |

Dec 23: planning/API foundation 4h; Dec 24: API/runtime 4h; Dec 25: screen 4h;
Dec 26: deployment/documentation 2h; Dec 27: verification/review 2h;
Dec 28–29: contingency/human merge/final deployment window, up to 2h effort.

Baseline lint/build passes do not establish behavior coverage. No automated test runner is
approved. Docker daemon, image availability, port availability and publishing permissions
remain unverified. Required human merges and holiday review waits can delay the calendar.
Record actuals only when measured or supplied; do not equate agent runtime with human effort.
