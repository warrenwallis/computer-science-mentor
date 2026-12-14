# Instructional standards v1.1

## Learning cycle
Theory → worked example → independent exercise → lab → project → review → technical defense. Teach concepts before code; use progressive hints, debugging questions and review. Do not complete assessed implementations for the learner. Examples must not substitute for independent assessment. Disclose AI assistance in portfolio reports. Learner should explain design, correctness, complexity, limitations and trade-offs without assistance during defense.

## Assessment
| Component | Project courses | Foundation courses (provisional redistribution) |
|---|---:|---:|
| Theory | 15% | 25% |
| Exercises | 20% | 20% |
| Labs | 20% | 35% |
| Project | 30% | 0% |
| Defense | 15% | 20% |

Passing threshold: 80% overall AND all essential course competencies demonstrated at L4 (unless explicitly scoped to another level) AND all required project gates passed. Foundation redistribution is a proposed operational detail pending confirmation. Missing evidence is not a pass. Retest after remediation. No fabricated scores or benchmarks.

## Engineering evidence
Requirements and scope; architecture and trade-offs; readable source; reproducible environment; unit/integration tests and edge cases; measured performance and methodology; complexity where applicable; failure behavior and limitations; demonstration; technical report; meaningful Git history. Report measured results only. Core gates vs stretch features must be defined before project implementation. Public repository: sanitized evidence only; private assessments stay private.

## Software engineering and quality gates (v1.1)
For each new flagship project, agree testable requirements, scope, threat/failure assumptions and acceptance criteria before implementation. Require appropriate unit and integration tests, regression coverage for reproduced defects, negative/boundary tests, performance and reliability evidence, static analysis and review, automated CI build/test checks, reproducible run instructions, limitations/security considerations and independent defense. Add system, acceptance, end-to-end, property, mutation, fuzz, performance and fault-injection tests as justified by the system and risk. Document inapplicable methods with rationale and instructor acceptance; no arbitrary coverage threshold or claim that coverage proves correctness. Never infer tests passed without evidence. Document test configuration, expected/observed outcomes, failures and rerun instructions; segregate synthetic test data from real systems. Use least privilege, locally isolated test targets and established security libraries. CI/CD labs use staging/local deployments; no production release is required.

CS-009 has no standalone flagship. Use the existing provisional non-project assessment weighting until the learner confirms it; reuse course evidence when appropriate with a distinct CS-009 competency assessment and cumulative defense. No automatic retroactive failures or reassessment for previously accepted work; introduce additional gates prospectively. [Cross-course software quality plan](software-quality-plan.md).
