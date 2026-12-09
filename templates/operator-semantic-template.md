# RxJS Operator Semantic Template

Reactive Knowledge Unit (RKU) — operator template

- Knowledge ID: `operator.<operatorName>`
- RxJS version: `7.8.2` (change when targeting another version)
- Specification scope: `<default behavior or explicitly named parameterization>`
- Dimension registry version: `<version>`
- Validation status: `<draft | reviewed | verified>`
- Sources: `<versioned implementation, documentation, tests, or formal specification>`

## 1. Semantic Identity — What is it?

| Property | Definition |
|---|---|
| Operator | `<operatorName>` |
| Topology | `<external input/output topology; internal topology if relevant>` |
| Family | `<canonical reactive family>` |
| Strategy | `<canonical reactive strategy>` |
| Fundamental concept | `<central reactive concept>` |
| Canonical intention | `<what the user wants to achieve>` |
| Behavioral definition | `<when a trigger occurs, what happens>` |
| Parameterization | `<required/optional parameters, defaults, and behavioral variants>` |

## 2. Semantic Vocabulary — Which terms are associated with it?

| Semantic cluster | Related terms | Meaning in this context |
|---|---|---|
| `<cluster>` | `<term, term, term>` | `<context-specific meaning>` |

Treat individual terms as retrieval cues, not unconditional synonyms.

## 3. Semantic Intentions — How do humans express its behavior?

| Intention ID | Natural-language intention | Required context or qualification |
|---|---|---|
| `<OP>-I01` | `<I want to …>` | `<when this maps to the operator>` |
| `<OP>-I02` | `<Whenever …, …>` | `<when this maps to the operator>` |
| `<OP>-I03` | `<When …, then …>` | `<when this maps to the operator>` |

Include paraphrases that express the same canonical strategy, not merely related concepts.

## 4. Domain Examples — Where can it be applied?

| Domain | Business intention | Incoming values/events | Expected output or effect on the workflow |
|---|---|---|---|
| `<domain>` | `<domain-specific intention>` | `<what arrives>` | `<what happens over time>` |

Separate the operator's reactive behavior from user-supplied domain computation.

## 5. Semantic Vector — Which behavioral properties does it possess?

Use stable dimension IDs from a shared, versioned registry. The following are proposed initial dimensions; finalize their definitions in the registry before comparing operators.

| Dimension ID | Value | Qualification / evidence |
|---|---|---|
| `state.retainsInternalState` | `<value>` | `<condition/source>` |
| `value.emissionPolicy` | `<value>` | `<condition/source>` |
| `time.trigger` | `<value>` | `<condition/source>` |
| `time.introducesScheduling` | `<value>` | `<condition/source>` |
| `concurrency.innerPolicy` | `<value>` | `<condition/source>` |
| `cancellation.policy` | `<value>` | `<condition/source>` |
| `termination.completionPolicy` | `<value>` | `<condition/source>` |
| `termination.errorPolicy` | `<value>` | `<condition/source>` |
| `sharing.introducesSharing` | `<value>` | `<condition/source>` |
| `sharing.replayPolicy` | `<value>` | `<condition/source>` |
| `lifetime.subscriptionScope` | `<value>` | `<condition/source>` |

Boolean dimensions use `true`/`false`; categorical and numeric dimensions use registry-defined values. Reserve `unknown` for missing evidence and `notApplicable` for irrelevant dimensions. In a query, `unspecified` means no constraint, not `false`. Parameter-dependent values must retain their conditions. If a binary vector is derived, record its registry version and dimension order; do not assign arbitrary similarity scores.

## 6. Semantic Neighbors — Which operators have related behavior?

| Operator or strategy | Relationship | Shared behavior |
|---|---|---|
| `<neighbor>` | `<same family | alternative strategy | specialization | complementary | other>` | `<why they are related>` |

A semantic neighbor is not necessarily behaviorally interchangeable.

## 7. Semantic Discriminators — What makes its behavior distinct?

| Compared with | Select this operator when … | Select the alternative when … | Distinguishing policy |
|---|---|---|---|
| `<neighbor>` | `<required behavior>` | `<incompatible or alternative requirement>` | `<explicit difference>` |

- Positive selection rule: `<necessary behavioral requirements and relevant preconditions>`
- Exclusion rule: `<behavioral requirement that rules this operator out>`
- Ambiguity rule: `<missing information needed to decide among candidates>`
- Verification reference: `<test, Mealy transition, LTL obligation, or other supporting evidence>`

---

Retrieval principle: Discover by Similarity. Select by Semantics. Compose by Rules. Verify by Specification.

This template is a curated semantic retrieval record, not a replacement for the full operator specification. Record parameter variants, lifecycle edge cases, and provenance in linked specifications. Do not mark an operator verified until the relevant claims have been checked against the targeted RxJS version.
