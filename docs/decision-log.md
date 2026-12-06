# Decision Log
## Garbage Sorting and Compaction Machine

Each decision lists the reason, the evidence, the date, and the approval status.

| ID | Date | Decision | Reason | Evidence | Approval |
|---|---|---|---|---|---|
| D-001 | 2026-12-06 | Baseline is design v1.4 in `docs/`. The "Recovered Baseline" plan is not adopted. | v1.4 has deliberate decisions. The owner wants the minimum needed to work. | Owner instruction; `01` section 9; `03`; `04`; `05`; `06` | Owner approved |
| D-002 | 2026-12-06 | Project folder and repo name: `garbage-sorting-and-compaction-machine`. | Matches the GitHub repo and the vault `repos:` key. | Repo `github.com/janreinhartp/garbage-sorting-and-compaction-machine` | Owner approved |
| D-003 | 2026-12-06 | Conveyor drive verification is deferred. The conveyor runs on/off only for now. | Most safety is hardwired and the owner wants to proceed without it. | Owner instruction | Owner approved. Milestone 5 and Milestone 7 remain blocked. |
| D-004 | 2026-12-06 | I/O is two N4D8B08 modules (8 relay outputs and 8 NPN inputs each). | 16 DO and 16 DI cover 13 DO and 15 DI with spares. | `Knowledge/Components/N4D8B08-rs485-io-module.md`; `07-io-schedule.md` | Owner approved |
| D-005 | 2026-12-06 | I/O channel mapping as in `07-io-schedule.md`, following the v1.4 DI and DO numbers. | Keeps the v1.4 numbering. Module A holds DI-01 to DI-08 and DO-01 to DO-08. Module B holds the rest. | `07-io-schedule.md` | Owner approved |
| D-006 | 2026-12-06 | Slave IDs are set on the DIP switches and held as `null` in config until wired. | The modules are not yet wired. Firmware must not hardcode an ID. | `05` section 14; `07` section 2 | Pending wiring |
| D-007 | 2026-12-06 | N4D8B08 writes use function 0x06 and 0x10 only. Function 0x0F is not used. | The datasheet documents only 0x06 and 0x10. The fish-shredder firmware uses 0x0F, which is unverified. | `Knowledge/Components/N4D8B08-rs485-io-module.md` | Engineering decision, recorded |
| D-008 | 2026-10-20 | Conveyor positioning is stop-and-sort, timed from DI-01. No second camera and no gate-while-running. | Lower risk without new parts. | `docs/superpowers/specs/2026-10-20-technical-risk-hardening-design.md` | Approved for documentation |
| D-009 | 2026-10-20 | Milestone 5 is a hard gate: at least 20 consecutive in-zone stops per station before automatic sorting. | Conveyor repeatability is the main sorting risk. | Hardening spec section 3.2; `06` Milestone 5 | Approved for documentation. Currently deferred with D-003. |
| D-010 | 2026-10-20 | Core SQLite schema and repositories move to Milestone 1. | Recovery and counters must be testable before the dashboard. | Hardening spec section 5 | Approved for documentation |
| D-011 | 2026-10-20 | Press feedback is retracted-sensor only. Extension is timed. | No extend sensor in the default build. | `01` section 9 | Resolved in `01` |
| D-012 | 2026-10-20 | Bins are named by position. Categories are Admin-assignable only while IDLE and the bin is empty. | Categories can change without rewiring. | `01` section 9; `05` section 8 | Resolved in `01` |
| D-013 | 2026-10-20 | Classifier is transfer-learned MobileNet on TensorFlow Lite. The YOLO and NCNN option in the recovered plan is not used. | Part of the v1.4 baseline (D-001). | `05` section 1; `01` section 9 | Owner approved as part of D-001 |
| D-014 | 2026-10-20 | Dashboard uses login with Viewer, Operator and Admin roles, argon2 hashing, CSRF and lockout. | Secure local-network access. | `05` section 9; `01` section 9 | Resolved in `01` |
| D-015 | 2026-10-20 | Air pressure and all safety, guard, drive, and overload trips are hardwired. Not Modbus inputs and no pressure transmitter. | Keeps hazardous-motion protection independent of software. | `02`; `04` section 2 and 3.4; `06` Milestone 3 | Approved as part of D-001. The recovered plan's pressure monitoring is not adopted. |
