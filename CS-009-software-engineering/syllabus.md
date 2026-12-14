# CS-009 syllabus

## Learning outcomes
Specify and verify software requirements; design maintainable components; select and implement meaningful tests; review/refactor code; automate build and verification; understand safe release, secure design and reliability; defend engineering choices with evidence.

| ID | Module | Topics |
|---|---|---|
| CS-009.01 | Requirements engineering | Functional/nonfunctional requirements, constraints, acceptance criteria; trace requirements to evidence. |
| CS-009.02 | Software development lifecycle | Iterative delivery, Agile practices, estimates, risk, change and scope management. |
| CS-009.03 | Software design principles | SOLID, DRY, KISS, YAGNI, cohesion, coupling, information hiding and separation of concerns; discuss context and trade-offs. |
| CS-009.04 | Design patterns | Factory, strategy, observer, adapter, dependency injection; prefer simple implementations and justify patterns. |
| CS-009.05 | Software architecture | Layered, hexagonal, modular monolith and microservice architectures; interfaces, boundaries and trade-offs. |
| CS-009.06 | Testing theory | Verification vs validation; black-, white- and gray-box techniques; equivalence classes, boundary values, statement and branch coverage; limits of coverage. |
| CS-009.07 | Automated testing | Unit, integration, system, end-to-end, regression, smoke and acceptance tests; test doubles, mocks, stubs, fixtures, deterministic tests and test pyramid trade-offs. |
| CS-009.08 | Advanced testing | Property-based testing, mutation testing, fuzzing, workload/performance tests and fault injection; reproducible seeds and bounded workloads. |
| CS-009.09 | Development methodologies | Test-driven development (TDD), behavior-driven development (BDD), acceptance-test-driven development; compare when each is beneficial. |
| CS-009.10 | Refactoring | Code smells, technical debt, behavior-preserving changes, characterization tests and legacy code. |
| CS-009.11 | Version control | Branches, merges, pull requests, review, conflict resolution and useful commit history. |
| CS-009.12 | Build systems | Compilation and build automation, dependency and package management, pinned versions, reproducible builds. |
| CS-009.13 | Continuous integration and delivery | CI gates, test isolation, artifacts, staging, deployment checks, release management and rollback. |
| CS-009.14 | Secure software engineering | Threat modeling, authorization, validation, secrets handling, dependency review and responsible isolated testing. |
| CS-009.15 | Software reliability | Logging, metrics, traces, reliability objectives, failure modes, incident response and recovery. |
| CS-009.16 | Engineering documentation | API contracts, architecture decision records, requirements, test plans and technical specifications. |

## Laboratories and cumulative evidence
- Requirements-to-test traceability and boundary/equivalence-class tests for a small CLI.
- Black-box and white-box test design for the same component; measure statement/branch coverage and explain its limits.
- Unit/integration tests with fixtures and appropriate stubs/mocks; reproduce a defect and add a failing-then-passing regression test.
- Property-based/mutation/fuzz exercise on a bounded local test subject; explain false positives, nondeterminism and limitations.
- Refactor a tested component while preserving behavior; justify patterns and write an architecture decision record; review a pull request.
- Configure repeatable CI build, static checks and automated tests; demonstrate a deliberate failure blocking acceptance; rehearse staging smoke checks and rollback in an isolated lab.
- Review a project's security and failure assumptions; demonstrate appropriate logging, fault recovery or load testing using synthetic data.

## Assessment and completion
No standalone flagship project. Complete dedicated labs plus cumulative evidence from flagship projects. Apply the common standards; assess essential competencies at L4 unless expressly scoped differently; require 80% overall with all essential gates satisfied. Foundation/non-project weights remain provisional pending confirmation. Independent technical defense: explain chosen test levels and techniques, trade-offs, reproducibility, failures, quality limitations and changes you would make. The instructor defines essential competencies and measurable gates before assessment. No production deployment or destructive testing is required.
