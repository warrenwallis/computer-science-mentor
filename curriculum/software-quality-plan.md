# Cross-course software quality plan v1.1

Software engineering is an ongoing strand beginning in CS-000. CS-009 consolidates and assesses the skills as the program progresses. Distinguish test design approach (black/white/gray box), test level (unit/integration/system/end-to-end), purpose (regression/smoke/acceptance), and specialized technique (property, mutation, fuzz, load, fault injection); a test may belong to multiple categories.

| Course | Applied verification and engineering evidence |
|---|---|
| CS-000 | Unit tests, assertions, black-box boundary cases and white-box path reasoning; debug a defect and add a regression test; run a simple automated test command. |
| CS-001 | Mathematical correctness, invariants and property-based examples; distinguish experimental evidence from formal proof. |
| CS-002 | Compare exact and heuristic solvers on synthetic fixtures; edge cases, invariant checks, regression tests, complexity and repeatable benchmark measurements. |
| CS-003 | Verify emulator instruction semantics, memory bounds and expected error behavior; measure cache behavior with documented configuration. |
| CS-004 | Thread-safe invariants, stress tests, race detection, deadlock/starvation scenarios, cancellation and bounded failure recovery. |
| CS-005 | Test supported protocol semantics, malformed requests, concurrent connections, proxy behavior and controlled load; run in local isolated environments. |
| CS-006 | Exercise persistence and transaction guarantees, isolation anomalies, write-ahead logging, interrupted writes and process-crash recovery with synthetic data. |
| CS-007 | Worker crashes, partitions, duplicate delivery, retries, lease expiration, stale messages, idempotence and recovery; assert scoped guarantees under fault injection. |
| CS-008 | Finite-difference gradient checks, reference framework comparison, numerical tolerances, reproducible training and held-out evaluation with leakage prevention. |
| CS-009 | Requirements traceability, design review, automated test strategy, refactoring, CI/CD, security, reliability and cumulative technical defense. |

## Progressive milestones
1. Foundations: learn to specify expected behavior; write deterministic unit and boundary tests; use Git and a test runner; add a regression test after a defect.
2. Computation: use invariants, reference implementations, generated inputs and complexity/performance evidence; review interfaces and design decisions.
3. Systems: combine unit and integration tests with race/memory checks, protocol/failure tests, logs and controlled workload benchmarks; automate builds and checks.
4. Distributed/intelligent systems: verify fault tolerance, idempotence, recovery and numerical behavior; trace acceptance criteria to evidence; exercise staging/release workflow, risk assessment and observability in isolated labs.
5. CS-009 closeout: independently explain testing classifications and trade-offs; review a project, refactor a bounded component while preserving behavior; demonstrate CI and evidence-based acceptance. No seventh flagship.

## Evidence policy
A test passing is not proof of correctness. Coverage identifies gaps, not quality by itself. Define practical coverage/risk goals per project; document method selection and exclusions. Preserve evidence of failures and remediation. Reuse genuine course evidence without double-crediting competency automatically. Do not use confidential or production data. Do not alter already accepted assessments retroactively.
