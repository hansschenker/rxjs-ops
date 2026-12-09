# RxJS OPS — Public API and Semantic Knowledge

> The official API Index defines our vocabulary's coverage. Our Semantic Templates define its meaning. Our Semantic Topology defines its relationships.

**Target version:** RxJS 7.8.2  
**Status:** Architecture and roadmap; API import and semantic coverage verification are pending.  
**Created:** 2026-12-09

## 1. Purpose

RxJS OPS establishes a versioned inventory of the public RxJS API and a systematic foundation for describing its entities as human-curated, machine-readable Reactive Knowledge Units (RKUs).

Our long-term objective is to make the RxJS Reactive Computation Model accessible to both humans and LLMs, particularly through the [RxJS Construction Engine](https://github.com/hansschenker/rxjs-construction-engine).

This is not another operator reference manual, and it is not primarily a vector database. We explicitly define meaning, associate natural-language expressions with that meaning, distinguish related behavior and connect the resulting knowledge.

## 2. From API Index to Semantic Knowledge Base

```mermaid
flowchart TD
    A["Official RxJS API Index — What exists?"] --> B["Reactive Vocabulary — What kind of entity is it?"]
    B --> C["Semantic Templates — What does it mean?"]
    C --> D["Reactive Semantic Topology — How is it connected?"]
    D --> E["RxJS Semantic Knowledge Base"]
    E --> F["Retrieval and RxJS Construction Engine"]
```

| Knowledge dimension | Responsibility |
| --- | --- |
| API Index | What exists? |
| Semantic Knowledge | What does it mean? |
| Semantic Topology | How does it relate to other concepts? |

## 3. Authoritative API inventory

Use the official [RxJS API Index](https://rxjs.dev/api/index) as the documented inventory. Reconcile it with the exports and type declarations of the pinned RxJS 7.8.2 package.

| Source | Responsibility |
| --- | --- |
| [Official API Index](https://rxjs.dev/api/index) | Documented public API entities and deprecation information |
| [RxJS 7.8.2 main exports](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/index.ts) | Public root entry-point exports |
| [RxJS 7.8.2 operators exports](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/operators/index.ts) | Public operator entry-point exports |
| [RxJS 7.8.2 source code](https://github.com/ReactiveX/rxjs/tree/7.8.2/src) | Implementation evidence |
| [RxJS 7.8.2 tests](https://github.com/ReactiveX/rxjs/tree/7.8.2/spec) | Behavioral evidence |

The registry must also account for the public secondary entry points, including `rxjs/testing`, `rxjs/ajax`, `rxjs/fetch` and `rxjs/webSocket`.

Import the inventory automatically rather than copying the website by hand. Keep generated API facts separate from curated semantic descriptions. Track duplicate exports, aliases, deprecated entities, class/interface members and type-only exports. Preserve all valid import paths while avoiding duplicate canonical identities. Document any discrepancies between the published package and the documentation.

The public API inventory is not an exhaustive list of reactive concepts. Laziness, cancellation, fairness, freshness, concurrency and other abstract concepts belong to our canonical reactive vocabulary even when they are not exported symbols.

## 4. Proposed semantic classification

An API entity has an official declaration kind (function, class, interface, type alias, constant, etc.) and may have one or more semantic roles. Do not confuse these two classification axes.

| Semantic category | Examples | Responsibility |
| --- | --- | --- |
| Core abstractions | Observable, Observer | Reactive communication |
| Lifecycle | Subscription, TeardownLogic | Connection, cancellation and teardown |
| Creation | of, from, defer, interval | Production |
| Transformation | map, filter, scan | Transform values over time |
| Coordination | merge, zip, combineLatest | Combine multiple sources |
| Dynamic combination | mergeMap, switchMap, concatMap, exhaustMap | Higher-order computation |
| Distribution | Subject, ReplaySubject, share | Sharing |
| Scheduling | asyncScheduler, queueScheduler | Execution context and timing |
| Protocol | NextNotification, ErrorNotification | Communication signals |
| Type system | OperatorFunction, ObservableInput | Typed composition |
| Parameterization | ShareConfig, RetryConfig | Specialization of behavior |
| Errors | EmptyError, TimeoutError | Exceptional termination |
| Constants | EMPTY, NEVER | Fundamental source behaviors |
| Utilities | identity, noop, pipe | Functional composition |

These are proposed domain categories, not claims about the official RxJS documentation's classification. Entities can have multiple roles. For operators, retain our established Topology → Family → Strategy → Parameterization → Implementation framework.

## 5. Entity Semantic Template (EST)

Generalize the seven-perspective Operator Semantic Template (OST) into a shared Entity Semantic Template (EST). Operator, source, class, type, scheduler, constant and other entity-specific templates specialize this common foundation.

| Perspective | Question |
| --- | --- |
| 01 — Semantic Identity | What is it? |
| 02 — Semantic Vocabulary | Which words and concepts are associated with it? |
| 03 — Semantic Intentions | How do humans express its purpose or behavior? |
| 04 — Domain Examples | Where can it be applied? |
| 05 — Semantic Vector | Which explicitly defined properties does it possess? |
| 06 — Semantic Neighbors | Which entities have related behavior or meaning? |
| 07 — Semantic Discriminators | Which properties distinguish it from alternatives? |

Every knowledge unit also needs a stable identifier, schema version, RxJS version, source provenance, parameterization (where applicable), validation status and links to authoritative evidence.

The term *semantic vector* refers here to manually defined, interpretable properties. It does not imply machine-generated embeddings. Values can be Boolean, categorical or numeric. Distinguish unknown, not applicable, and false; an unspecified query requirement must not be confused with a forbidden behavior.

Operator-specific behavioral properties include source and trigger, state, value transformation, emission policy, time, concurrency, cancellation, completion, error, sharing, replay and subscription scope. Not all apply to every entity.

### 5.1 Operator example: scan versus reduce

| Perspective | scan | reduce |
| --- | --- | --- |
| Identity | Incremental accumulation | Terminal accumulation |
| Vocabulary | Running, progressive, state | Final, aggregate, fold |
| Intention | Emit each accumulated state | Emit the final accumulated result on completion |
| Domain example | Live account balance | Final invoice total |
| Semantic property | Emits intermediate results | Completion-triggered emission |
| Neighbor | reduce | scan |
| Discriminator | Emit during execution | Emit upon normal completion |

Both retain accumulation state. The emission policy distinguishes them. If the user merely says "accumulate values", the intention is ambiguous and the agent must not arbitrarily choose an operator. Empty-source behavior and parameterization must be specified in the detailed operator record.

### 5.2 Non-operator example: Subscription

| Perspective | Knowledge |
| --- | --- |
| Identity | Execution lifetime handle |
| Vocabulary | Connection, cancellation, teardown, disposal |
| Intentions | Stop receiving values, release resources, close execution |
| Domain examples | Destroy a component, leave a page, stop a game |
| Semantic properties | Cancellable, composable teardown |
| Neighbors | Unsubscribable, TeardownLogic, Subscriber |
| Discriminator | Controls execution lifetime rather than describing the value stream |

The shared seven perspectives are useful beyond operators, but not every operator dimension applies to Subscription or structural type aliases.

## 6. Semantic similarities and discriminators

Semantic similarities discover candidates. Semantic discriminators select candidates based on required behavior.

Family = Common Reactive Behavior  
Strategy = Distinct Reactive Behavior  
Discriminator = Decision-relevant property that distinguishes strategies.

Curate terms, contextual paraphrases and domain examples by hand. Treat individual terms as retrieval cues rather than unconditional synonyms. Preserve explicit positive selection rules, exclusion rules and ambiguity rules. Similarity alone is not sufficient evidence of behavioral compatibility.

```mermaid
flowchart TD
    I["Human intention"] --> S["Semantic similarity — discover candidates"]
    S --> M["Behavioral requirements / RIM"]
    M --> D["Semantic discriminators — match constraints"]
    D --> V{"Selection result"}
    V -->|Sufficient requirements, compatible candidates| C["Select or compose strategies"]
    V -->|Insufficient information| Q["Expose ambiguity"]
    V -->|No compatible candidate| N["Report incompatibility or consider composition"]
    C --> T["Verify workflow against specification"]
```

**Discover by Similarity. Select by Semantics. Compose by Rules. Verify by Specification.**

## 7. Coverage and validation

Track each canonical API entity through a knowledge lifecycle:

`Registered → Classified → Described → Connected → Verified`

- Registered: versioned declaration and entry points identified.
- Classified: official declaration kind and semantic roles recorded.
- Described: applicable template perspectives completed.
- Connected: typed relationships and neighbors linked.
- Verified: claims checked against the pinned API, implementation and relevant behavioral tests or other appropriate evidence.

Maintain a machine-readable status registry. Measure coverage against a reconciled inventory, not an illustrative list. Count unique canonical entities separately from aliases and export paths. A completed template is not automatically a verified specification.

## 8. Repository responsibilities

The repositories form a network of related knowledge, each with a distinct responsibility. Avoid duplicating their authoritative content.

| Repository | Responsibility |
| --- | --- |
| [rxjs-ops](https://github.com/hansschenker/rxjs-ops) | Official API inventory, entity classification, EST architecture, coverage and integration |
| [rxjs-operator-semantics](https://github.com/hansschenker/rxjs-operator-semantics) | Existing operator-specific semantic profiles, behavioral descriptions and semantic coordinates; integrate by reference |
| [rxjs-vocabulary](https://github.com/hansschenker/rxjs-vocabulary) | Canonical reactive vocabulary and policy concepts |
| [rxjs-55-strategies](https://github.com/hansschenker/rxjs-55-strategies) | Reactive behavioral classification |
| [rxjs-semantic-topology](https://github.com/hansschenker/rxjs-semantic-topology) | Typed relationships between concepts and API entities |
| [rxjs-from-first-principles](https://github.com/hansschenker/rxjs-from-first-principles) | Foundations of the Reactive Computation Model |
| [rxjs-operator-mealy-tuples](https://github.com/hansschenker/rxjs-operator-mealy-tuples) | Formal operator behavior |
| [rxjs-ltl](https://github.com/hansschenker/rxjs-ltl) | Temporal properties and verification obligations |
| [rxjs-rim](https://github.com/hansschenker/rxjs-rim) | Reactive Intention Model |
| [rxjs-ril](https://github.com/hansschenker/rxjs-ril) | Reactive Intention Language |
| [rxjs-construction-engine](https://github.com/hansschenker/rxjs-construction-engine) | Interpretation, reasoning and reactive workflow construction |

The existing operator-semantics repository contains [operator-profiles.json](https://github.com/hansschenker/rxjs-operator-semantics/blob/main/operator-profiles.json), an array of 111 operator profiles with semantic coordinates and action descriptions, as inspected on 2026-12-09. Its [behavioral descriptions](https://github.com/hansschenker/rxjs-operator-semantics/blob/main/rxjs-operator-behaviors.md), [coordinate arrays](https://github.com/hansschenker/rxjs-operator-semantics/blob/main/rxjs-operator-coordinate-arrays.txt) and [semantic fingerprint matrix](https://github.com/hansschenker/rxjs-operator-semantics/blob/main/RxJS-Operator-Semantic-Fingerprint-Matrix-Compact.xlsx) are additional integration sources. Reuse these resources and reconcile their coverage and semantics during OPS-04 rather than recreate their content. Their behavioral accuracy and coverage have not yet been audited.

The Construction Engine's [development plan](https://github.com/hansschenker/rxjs-construction-engine-plan) provides the wider roadmap. OPS supplies inventory and semantic knowledge infrastructure; the Construction Engine interprets intentions and constructs candidate workflows.

The proposed `rxjs-rag` project would provide retrieval and LLM access to this network; its existence and implementation are not assumed here.

## 9. Proposed project structure

```text
rxjs-ops/
├── README.md
├── registry/             # Generated versioned API inventory
├── schemas/              # Inventory and Entity Semantic Template schemas
├── templates/            # Entity-specific template specializations
├── classifications/      # Curated semantic roles and vocabulary references
├── mappings/             # Links to operator semantics and semantic topology
├── scripts/              # Inventory generation and reconciliation
├── tests/                # Schema, coverage and evidence validation
└── docs/                 # Architecture and documentation
```

This is a planned structure, not a claim that these files have already been implemented.

## 10. Development roadmap

| Milestone | Deliverable | Acceptance criterion |
| --- | --- | --- |
| OPS-01 | Public API inventory | Reproducible RxJS 7.8.2 inventory with declaration kinds, entry points, source references and documented discrepancies |
| OPS-02 | Semantic classification | Inventory entries mapped to declared roles and canonical vocabulary, with unknowns explicit |
| OPS-03 | Entity Semantic Template | Versioned shared schema and applicable specializations; validate scan, reduce and Subscription examples |
| OPS-04 | Operator semantics integration | Stable references to existing operator semantic records, with no competing copies of authoritative content |
| OPS-05 | Semantic Topology integration | Validated typed edges, neighbors and discriminator references |
| OPS-06 | Coverage and verification | Measurable registry lifecycle and evidence-backed validation |
| OPS-07 | LLM retrieval integration | Retrieve candidate entities and evidence by intention, filter by behavioral constraints and expose ambiguity |

Initial technology: TypeScript, RxJS 7.8.2, JSON/JSON Schema and deterministic tests. Embeddings and a vector database are optional later enhancements, not prerequisites. Keep human-curated semantics separate from statistical retrieval.

## 11. Architectural decision

Use rxjs-ops as the destination for the API inventory and common entity architecture. Keep the existing rxjs-operator-semantics repository intact. Connect both through stable references, versioned schemas and explicit responsibility boundaries.

**One Entity. One Canonical Identity. Seven Semantic Perspectives.**

## Contributors

- Hans Schenker — project direction and reactive domain concepts.
- ChatGPT (GPT-6.2, OpenAI) — co-author and contributor to the semantic architecture, template design and documentation.
