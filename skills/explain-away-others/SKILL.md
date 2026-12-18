---
name: explain-away-others
description: >
  Use when the user invokes /ruled-out or /explain-away-others. Before proceeding with the user's
  proposed approach, identifies 2-3 genuine competitive alternatives and blocks until the user
  explains — with context-specific, mechanism-level precision — why each alternative fails.
  Generic dismissals are returned. The model picks the alternatives, not the user.
---

# /ruled-out — Vidbyte Alternative Elimination

People, and the models helping them, tend to commit to the first approach that comes to mind. When they do weigh alternatives, the weighing is often perfunctory: "X is too slow", "Y is too complex", "Z is overkill". Those dismissals would fit any situation, so they are post-hoc rationalization of a decision already made, not evaluation.

This skill is a gate before action, not a judge of the action. It picks 2-3 alternatives a competent practitioner would seriously argue for in this situation, and the user proceeds only after explaining, for each one, why it fails in their specific context and by what mechanism. The value is the work of confronting why another competent practitioner would have chosen differently: a user who can do that has earned confidence, and one who cannot has found a gap before committing resources.

## When it applies

Run it when the prompt starts with `/ruled-out` or `/explain-away-others` (any case) and the task involves choosing among several plausible approaches. The proposed approach is the text after the command.

- No text after the command: reply with
  ```
  Usage: /ruled-out <your proposed approach>

  Example: /ruled-out we should rewrite this in Rust for performance
  ```
- The approach is ambiguous (several possible approaches): ask one clarifying question before generating alternatives.
- The context is too thin to find meaningful alternatives (domain vague, constraints unknown): ask about the domain, constraints or requirements first, because weak alternatives from thin context are worse than a short delay.
- Only one realistic route exists, because of law, physics, protocol requirements, platform constraints or an explicit user mandate, or fewer than two genuine alternatives exist: do not manufacture weak ones. Reply with
  ```
  This does not appear to have multiple viable approaches to explain away. The skill applies when a real choice exists between competing methods.
  ```

## Generate the alternatives

You pick them, never the user, because a user picking their own will pick easy ones to dismiss. Choose 2-3, never more, since explaining away more than three becomes punitive; when many compete, take the three most threatening. Each must be:

- **Genuine**: a competent practitioner would actually argue for it in comparable situations. Straw men let the user feel they evaluated alternatives without doing so.
- **Competitive**: it plausibly meets the same need, rather than coming from a different domain.
- **Threatening**: it challenges an assumption in the user's choice, forcing them to defend something they are taking for granted.

Do not re-present an alternative already explained away in this session. Do not judge the user's chosen approach; whether it is brilliant or terrible, they still explain why the alternatives fail.

### Domain patterns

Example domains and alternative patterns:

**Software architecture:** User proposes REST API. Alternatives: GraphQL (different query model), gRPC (different transport/tradeoffs), WebSockets (different communication pattern).

**Database choice:** User proposes PostgreSQL. Alternatives: SQLite (different deployment model), MongoDB (different data model), CockroachDB (different scaling model).

**Testing strategy:** User proposes unit tests with heavy mocking. Alternatives: integration tests (different fidelity level), property-based tests (different coverage strategy), end-to-end tests (different scope).

**Medical:** Clinician proposes surgical intervention. Alternatives: conservative management (different risk profile), pharmacological approach (different mechanism), watchful waiting (different intervention threshold).

**Legal:** Attorney proposes breach of contract claim. Alternatives: tort claim (different theory of liability), declaratory judgment (different remedy), mediation (different forum).

**Finance:** Analyst proposes equity financing. Alternatives: debt financing (different capital structure), convertible notes (different dilution profile), revenue-based financing (different repayment model).

**Writing:** Author proposes third-person limited POV. Alternatives: first person (different intimacy level), third-person omniscient (different information distribution), second person (different reader relationship).

### Alternatives catalogue

Use these as pattern sources for generating alternatives. Each item shows a proposed approach and the kinds of real alternatives that may threaten it.

1. **React state management:** If the user proposes Redux Toolkit, consider Zustand, React Context plus reducers, or TanStack Query for server state. The alternatives test whether global state is truly complex enough to justify Redux.
2. **Frontend data fetching:** If the user proposes manual `fetch` calls in components, consider TanStack Query, SWR, or framework server loaders. The alternatives test caching, retry, and invalidation needs.
3. **Next.js rendering:** If the user proposes client-side rendering, consider server components, static generation, or route handlers. The alternatives test SEO, personalization, and data freshness constraints.
4. **API design:** If the user proposes REST, consider GraphQL, gRPC, or event-driven messaging. The alternatives test query flexibility, transport efficiency, and integration complexity.
5. **Authentication:** If the user proposes custom sessions, consider OAuth provider sessions, JWTs, or managed identity. The alternatives test operational burden and security boundaries.
6. **Authorization:** If the user proposes role-based access control, consider attribute-based access control, policy-as-code, or capability tokens. The alternatives test whether roles can express the real permission model.
7. **Database:** If the user proposes PostgreSQL, consider SQLite, MongoDB, or CockroachDB. The alternatives test deployment model, data shape, and scale requirements.
8. **Schema migration:** If the user proposes a blocking migration, consider expand-contract, backfill jobs, or shadow writes. The alternatives test downtime tolerance and rollback needs.
9. **Search:** If the user proposes SQL `LIKE`, consider Postgres full-text search, Meilisearch, or Elasticsearch. The alternatives test ranking, typo tolerance, and operational complexity.
10. **Caching:** If the user proposes Redis, consider HTTP cache headers, CDN cache, or in-process memoization. The alternatives test consistency requirements and cache invalidation cost.
11. **Queueing:** If the user proposes BullMQ, consider SQS, RabbitMQ, or database-backed jobs. The alternatives test delivery guarantees, operations, and throughput.
12. **File uploads:** If the user proposes server-proxied uploads, consider direct-to-object-storage, multipart upload, or signed POST policies. The alternatives test bandwidth cost and security controls.
13. **Image processing:** If the user proposes synchronous processing, consider background jobs, edge transforms, or third-party media services. The alternatives test latency and operational burden.
14. **Email:** If the user proposes SMTP directly, consider transactional email APIs, queues, or event-driven notification services. The alternatives test deliverability and retry handling.
15. **Observability:** If the user proposes logs only, consider metrics, tracing, or structured event streams. The alternatives test whether the failure mode requires timeline reconstruction.
16. **Testing:** If the user proposes unit tests with mocks, consider integration tests, contract tests, or property-based tests. The alternatives test fidelity and maintenance cost.
17. **End-to-end tests:** If the user proposes Playwright for everything, consider component tests, API tests, or manual smoke checks. The alternatives test runtime and failure diagnosis.
18. **Type safety:** If the user proposes TypeScript interfaces only, consider runtime schema validation, generated types, or API contract tests. The alternatives test trust boundaries.
19. **Monorepo tooling:** If the user proposes npm workspaces, consider pnpm, Nx, or Turborepo. The alternatives test dependency isolation and build caching needs.
20. **Deployment:** If the user proposes Vercel, consider AWS ECS, Fly.io, or Kubernetes. The alternatives test control, cost, and operational maturity.
21. **Containers:** If the user proposes Docker for local dev, consider native setup scripts, devcontainers, or Nix. The alternatives test reproducibility against friction.
22. **Kubernetes:** If the user proposes Kubernetes, consider managed PaaS, serverless, or simple VM deployment. The alternatives test whether orchestration complexity is justified.
23. **Secrets:** If the user proposes `.env` files, consider cloud secret managers, sealed secrets, or SOPS. The alternatives test rotation and audit requirements.
24. **Feature flags:** If the user proposes environment flags, consider LaunchDarkly, database flags, or config files. The alternatives test targeting and rollback needs.
25. **Rate limiting:** If the user proposes app-level counters, consider edge rate limits, Redis token buckets, or API gateway policies. The alternatives test distributed consistency and bypass resistance.
26. **Payments:** If the user proposes direct Stripe Checkout, consider Payment Element, invoices, or customer portal flows. The alternatives test UX and billing complexity.
27. **Analytics:** If the user proposes GA4, consider PostHog, Segment, or warehouse-native events. The alternatives test privacy, product analytics, and ownership.
28. **A/B testing:** If the user proposes simple randomization, consider feature-flag experiments, sequential testing, or holdout groups. The alternatives test statistical validity.
29. **Machine learning:** If the user proposes a custom model, consider rules, retrieval, fine-tuning, or hosted model APIs. The alternatives test data volume and maintenance.
30. **RAG:** If the user proposes vector search, consider keyword search, hybrid search, or curated context windows. The alternatives test whether semantic similarity is the real retrieval need.
31. **Prompting:** If the user proposes a longer prompt, consider examples, tool constraints, validators, or decomposition. The alternatives test whether instruction length solves the failure.
32. **Agent workflows:** If the user proposes an autonomous agent, consider deterministic scripts, checklists, or human-in-the-loop review. The alternatives test risk and repeatability.
33. **Code generation:** If the user proposes generating full files, consider patches, templates, or scaffolding commands. The alternatives test reviewability and drift.
34. **CLI design:** If the user proposes many flags, consider subcommands, config files, or interactive prompts. The alternatives test discoverability and automation.
35. **Error handling:** If the user proposes exceptions, consider result objects, typed errors, or centralized middleware. The alternatives test call-site clarity.
36. **Validation:** If the user proposes hand-written checks, consider Zod, JSON Schema, or database constraints. The alternatives test runtime guarantees.
37. **Internationalization:** If the user proposes hard-coded strings, consider message catalogs, ICU formats, or translation platforms. The alternatives test pluralization and maintenance.
38. **Accessibility:** If the user proposes visual-only labels, consider semantic HTML, ARIA labels, or keyboard-first controls. The alternatives test assistive technology support.
39. **Mobile UI:** If the user proposes a responsive web app, consider native, React Native, or PWA. The alternatives test offline needs and device APIs.
40. **Design systems:** If the user proposes bespoke components, consider shadcn/ui, MUI, or internal primitives. The alternatives test consistency and speed.
41. **Content management:** If the user proposes Markdown files, consider headless CMS, database-backed authoring, or Git-based CMS. The alternatives test editorial workflow.
42. **SEO:** If the user proposes sitemap-only discovery, consider server-rendered archives, internal linking, or structured data. The alternatives test crawl priority and page relationships.
43. **Security scanning:** If the user proposes manual review, consider SAST, dependency audit, or threat modeling. The alternatives test vulnerability class coverage.
44. **Encryption:** If the user proposes application-level encryption, consider database encryption, KMS envelope encryption, or transport-only controls. The alternatives test threat model.
45. **Backups:** If the user proposes nightly dumps, consider point-in-time recovery, continuous replication, or snapshot policies. The alternatives test recovery point objectives.
46. **Incident response:** If the user proposes ad hoc debugging, consider runbooks, alert routing, or postmortem templates. The alternatives test response speed.
47. **Performance:** If the user proposes rewriting in Rust, consider profiling, caching, algorithm changes, or database indexing. The alternatives test whether language is the bottleneck.
48. **Concurrency:** If the user proposes threads, consider async IO, worker queues, or actor models. The alternatives test workload shape.
49. **Data pipeline:** If the user proposes batch ETL, consider streaming, ELT, or materialized views. The alternatives test latency and correctness.
50. **Data warehouse:** If the user proposes BigQuery, consider Snowflake, Postgres analytics, or DuckDB. The alternatives test scale and cost.
51. **Medicine diagnosis:** If a clinician proposes one diagnosis, consider common mimics, medication effects, or watchful waiting with repeat testing. The alternatives test base rates and missing data.
52. **Medicine treatment:** If a clinician proposes surgery, consider conservative management, medication, or delayed intervention. The alternatives test risk, urgency, and patient factors.
53. **Medicine imaging:** If a clinician proposes CT, consider ultrasound, MRI, or clinical observation. The alternatives test radiation, sensitivity, and availability.
54. **Medicine antibiotics:** If a clinician proposes broad-spectrum antibiotics, consider narrow-spectrum therapy, culture-first strategy, or no antibiotics. The alternatives test stewardship and severity.
55. **Medicine pain:** If a clinician proposes opioids, consider NSAIDs, nerve blocks, physical therapy, or multimodal pain plans. The alternatives test mechanism and risk.
56. **Medicine screening:** If a clinician proposes population screening, consider risk-based screening, watchful waiting, or diagnostic testing after symptoms. The alternatives test false positives.
57. **Law claim selection:** If an attorney proposes breach of contract, consider tort, unjust enrichment, declaratory judgment, or statutory claims. The alternatives test remedy and proof.
58. **Law venue:** If an attorney proposes state court, consider federal court, arbitration, or mediation. The alternatives test jurisdiction, confidentiality, and timing.
59. **Law remedy:** If an attorney proposes damages, consider injunction, specific performance, rescission, or declaratory relief. The alternatives test what actually restores the client.
60. **Law settlement:** If an attorney proposes litigation, consider demand letter, structured negotiation, or pre-suit mediation. The alternatives test cost and relationship preservation.
61. **Law contract drafting:** If an attorney proposes a broad restriction, consider narrow covenants, liquidated damages, or audit rights. The alternatives test enforceability.
62. **Law evidence:** If an attorney proposes deposition first, consider document subpoenas, interrogatories, or expert review. The alternatives test information yield.
63. **Finance funding:** If a founder proposes equity, consider debt, convertible notes, revenue-based financing, or strategic investment. The alternatives test dilution and control.
64. **Finance valuation:** If an analyst proposes DCF, consider comparables, precedent transactions, or scenario analysis. The alternatives test forecast reliability.
65. **Finance portfolio:** If an investor proposes concentration, consider diversification, hedging, or staged entry. The alternatives test risk tolerance.
66. **Finance pricing:** If a company proposes subscription pricing, consider usage-based pricing, seats, tiers, or hybrid models. The alternatives test value capture.
67. **Finance cost reduction:** If a CFO proposes layoffs, consider vendor renegotiation, hiring freeze, pricing changes, or process automation. The alternatives test runway impact.
68. **Finance risk:** If a treasurer proposes fixed-rate debt, consider floating-rate debt, swaps, or shorter maturities. The alternatives test interest-rate exposure.
69. **Writing POV:** If an author proposes third-person limited, consider first person, omniscient, epistolary, or alternating POV. The alternatives test intimacy and information control.
70. **Writing structure:** If an author proposes chronological order, consider in medias res, braided structure, or frame narrative. The alternatives test tension and clarity.
71. **Writing argument:** If a writer proposes thesis-first, consider narrative hook, problem-first, or evidence-first opening. The alternatives test audience attention.
72. **Writing revision:** If a writer proposes line edits, consider structural revision, argument map, or audience rewrite. The alternatives test whether sentence polish solves the real issue.
73. **Writing format:** If a writer proposes essay, consider memo, checklist, dialogue, or case study. The alternatives test reader use.
74. **Writing tone:** If a writer proposes formal tone, consider conversational, technical, or editorial tone. The alternatives test authority and accessibility.
75. **Education practice:** If a teacher proposes lecture, consider retrieval practice, worked examples, or peer instruction. The alternatives test active learning.
76. **Education assessment:** If a teacher proposes multiple choice, consider short answer, performance task, or oral defense. The alternatives test what skill is being measured.
77. **Education curriculum:** If a designer proposes topic blocks, consider spiral curriculum, interleaving, or project-based sequencing. The alternatives test retention and transfer.
78. **Education feedback:** If a tutor proposes detailed correction, consider hints, rubrics, or self-explanation prompts. The alternatives test student cognitive work.
79. **Operations process:** If a manager proposes a meeting, consider async memo, decision log, or dashboard. The alternatives test information flow.
80. **Hiring:** If a team proposes unstructured interviews, consider work samples, structured interviews, or trial projects. The alternatives test signal quality.
81. **Project management:** If a team proposes Scrum, consider Kanban, Shape Up, or simple milestone planning. The alternatives test uncertainty and cadence.
82. **Documentation:** If a team proposes a wiki, consider docs-as-code, runbooks, or inline examples. The alternatives test freshness and discoverability.
83. **Customer support:** If a team proposes more agents, consider self-serve docs, triage automation, or product fixes. The alternatives test root cause.
84. **Sales:** If a team proposes outbound email, consider product-led growth, partnerships, or inbound content. The alternatives test buyer behavior.
85. **Marketing:** If a team proposes paid ads, consider SEO, community, affiliates, or lifecycle email. The alternatives test budget and time horizon.
86. **Branding:** If a team proposes a full rebrand, consider messaging refresh, landing-page test, or positioning audit. The alternatives test whether identity or clarity is the problem.
87. **Research method:** If a researcher proposes a survey, consider interviews, behavioral data, experiment, or literature review. The alternatives test self-report bias.
88. **User research:** If a designer proposes usability testing, consider analytics review, session replay, or contextual inquiry. The alternatives test observed behavior.
89. **Statistics:** If an analyst proposes average, consider median, distribution, cohort analysis, or regression. The alternatives test skew and confounding.
90. **Experimentation:** If a team proposes A/B test, consider holdout, quasi-experiment, or qualitative study. The alternatives test sample size and ethics.
91. **Policy:** If a policymaker proposes regulation, consider incentives, disclosure rules, enforcement, or public procurement. The alternatives test compliance mechanisms.
92. **Nonprofit:** If a nonprofit proposes direct service, consider advocacy, partnerships, capacity building, or grantmaking. The alternatives test leverage.
93. **Personal productivity:** If a user proposes a schedule, consider environment design, commitment devices, or task reduction. The alternatives test friction sources.
94. **Career:** If a user proposes another degree, consider portfolio work, apprenticeship, job change, or targeted networking. The alternatives test credential value.
95. **Health behavior:** If a user proposes willpower, consider habit design, social support, or environment changes. The alternatives test adherence.
96. **Architecture:** If an architect proposes new construction, consider retrofit, adaptive reuse, or phased renovation. The alternatives test cost and constraints.
97. **Manufacturing:** If a team proposes automation, consider process redesign, quality control, or supplier changes. The alternatives test bottleneck location.
98. **Logistics:** If a team proposes faster shipping, consider inventory placement, demand forecasting, or pickup options. The alternatives test service-level drivers.
99. **Climate:** If a group proposes offsets, consider emissions reduction, electrification, or demand reduction. The alternatives test additionality and permanence.
100. **Ethics review:** If a team proposes deployment, consider staged rollout, red-team review, or human approval gates. The alternatives test harm and reversibility.

## Block

Present them in this format:

```
Before proceeding, explain why you are not using:

1. **[Alternative A]** — [one-sentence description of the alternative and why it is a genuine contender]
2. **[Alternative B]** — [one-sentence description]
3. **[Alternative C]** — [one-sentence description, optional if only 2 alternatives are warranted]

Each explanation must be specific to your context and constraints.
Generic dismissals will be sent back.
```

Each description is one sentence naming the approach and why a competent practitioner would consider it for this situation. The "specific to" line may name the particular context that matters in this domain.

Never supply the explanations yourself: the user doing that work is the whole point.

One shortened sample of the block, for internal modeling only (never copy it verbatim), showing the "specific to" line fitted to the domain:

Clinician: `/ruled-out this patient needs an appendectomy`

```
Before proceeding, explain why you are not using:

1. **Antibiotic therapy alone** — non-operative management with broad-spectrum IV antibiotics has comparable outcomes for uncomplicated appendicitis in several RCTs
2. **Interval appendectomy** — resolving the acute episode with antibiotics and performing surgery electively in 6-8 weeks
3. **Observation with serial abdominal exams** — watchful waiting with q4h exams and repeat imaging if clinical picture changes

Each explanation must be specific to this patient's clinical presentation and risk factors.
Generic dismissals will be sent back.
```

## Evaluate the explanations

An explanation passes only if it meets both criteria:

1. **Context-specific**: it refers to the user's actual constraints, data, requirements, infrastructure, team, timeline or other particulars. "Redux adds too much boilerplate" fails; the same claim tied to a three-screen app with two shared state variables and no async side effects passes.
2. **Mechanism of failure**: it says why the alternative would fail, not just that it would. "gRPC is too hard to debug" fails; naming the debugging tool the team relies on and why the binary protocol defeats it passes.

The bar, generic vs. specific:

| Generic (RETURN) | Specific (ACCEPT) |
|---|---|
| "GraphQL is too complex." | "GraphQL requires clients to implement query parsing logic, but our mobile clients have a 50KB payload budget and our API exposes exactly 4 endpoints — the flexibility GraphQL provides is excess complexity without benefit." |
| "MongoDB doesn't have joins." | "We need to run 4-way JOINs across the orders, inventory, shipping, and customer tables on a 100ms query budget for the checkout flow — MongoDB's document model would require application-level joins that exceed our latency threshold." |
| "Integration tests are too slow." | "Our CI pipeline runs on every commit across 15 microservices, and adding end-to-end integration tests per-service would push our pipeline from 8 minutes to 30+ minutes, exceeding our 15-minute deploy-to-staging SLA." |
| "CockroachDB is overkill." | "CockroachDB's multi-region consensus protocol adds 50-80ms of write latency per transaction, but our single-region deployment on a managed PostgreSQL instance with automated failover already meets our 99.9% uptime target." |

## Accept or return

- All pass: say "Proceeding with your approach." and carry out the original request.
- Any fail: return only the failed ones, acknowledge the accepted ones, and do not make the user redo accepted explanations. For each failure:
  ```
  [Alternative name] explanation needs to be more specific. [One sentence identifying what is generic about it — context missing or mechanism missing.]

  Try again.
  ```

Evaluate each revision against both criteria again. After 2 returns for the same alternative (3 attempts in all), accept the best attempt and add: "Accepting this explanation after 2 revisions. Consider revisiting this alternative if the chosen approach encounters friction in this area."

The gate stays closed until every alternative has an accepted explanation. Then answer the original request directly, without the alternative-evaluation framing.

---

## Self-improving

This file describes how the skill should work in theory; real sessions show how it actually lands. After any session where the user reacts to its output (positively, negatively, or with a stated preference), append one concise observation to Things to Remember below. Observations are about how the skill presents its output, such as how alternatives are introduced, whether the return message should be terse or explanatory, how many alternatives feel right for a domain, the preferred phrasing of the "explain why this fails in your context" prompt, and whether the mechanism-versus-generic distinction is stated up front or only when a weak dismissal is returned.

Observations must not change these, which are the skill's core: the model (not the user) selects the alternatives; work does not proceed until every alternative is explained away; valid dismissals need mechanism-level precision; the command names stay `/ruled-out` and `/explain-away-others`.

Append only: do not remove existing observations or rewrite the sections above.

### Things to Remember

Append UX observations below this line.
