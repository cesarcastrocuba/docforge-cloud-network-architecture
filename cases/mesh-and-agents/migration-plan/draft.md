# Migration Plan: Strict Mutual TLS for the Order Platform's 38 Services

*From a flat cluster to a sidecarless mesh in four stages, namespace by namespace, without a release freeze*

2028-07-07
<a id="sec-context_and_scope"></a>

# Context and Scope

Quillmere Retail Group's order platform runs 38 services from eight teams on the shared production clusters, and the teams release several times a week [1]. In its first year every pod in the cluster could reach every other pod [2]. The security strategy now requires mutual TLS between services that handle customer data by the end of year 3, and the order platform chose a sidecarless mesh, adopting encryption first [3].

The plan has one hard condition: no release freeze. Peak season starts in month 22, October 2027, so the work must be done by the end of September, and the teams keep releasing during every stage [1] [4].

In scope are the order platform's eight namespaces in the shared production and non-production clusters of both EU regions, and the callers that reach them from outside the mesh. Layer 7 routing beyond the services that need canary releases, the data platform's own cluster and the store systems are out of scope.

This document follows [AWS 7 Rs migration strategies](https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html) and [TOGAF Standard, 10th Edition, ADM phase F](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline"></a>

# Baseline

<a id="tbl-baseline"></a>**Table 1.** Baseline

| Item | March 2027 |
| :--- | :--- |
| Services | 38 from eight teams, in eight namespaces [1] [4] |
| East-west traffic | Allowed between every pod; about nine service calls and four database writes per order [2] |
| Network policies | Default deny in the reference designs of year 2 for new namespaces; the order platform's namespaces, created in year 1, still allowed all traffic [5] [4] |
| Encryption between services | TLS in two services written by the payment team; plain text elsewhere [4] |
| Flow data | eBPF network plugin with flow logs in the shared clusters [6] |
| Discovery | Cluster DNS; the data platform consumes order events through the shared integration platform [7] |

The flat cluster was a known risk. A code execution flaw in one service, such as a recommendation service, would have reached every database client in the cluster [2].

<a id="sec-target"></a>

# Target

- Every namespace denies traffic by default and allows each call path, DNS and telemetry explicitly [5].
- Every call between the 38 services uses mutual TLS with a workload identity tied to the service's account, issued and rotated by the mesh [3].
- Authorization policies allow calls by identity, so they survive pods moving between nodes and zones [3].
- Callers outside the mesh come in through a mesh gateway with their own identity, or under an exception with an owner and an end date [1].
- Layer 7 routing only for services that need canary releases [1].

<a id="sec-strategy_by_workload"></a>

# Strategy by Workload

The units of this plan are namespaces, not applications. A namespace moves to the mesh without code changes, which is why the table classes it as *replatform*; a caller that stays outside the mesh for a while under an exception is classed as *retain* [4]. The service counts per namespace are illustrative; the total of 38 follows the handbook [1].

<a id="tbl-migration-inventory"></a>**Table 2.** Workload inventory

| ID | Workload | Strategy | Wave | Complexity | Owner | Target | Depends on |
| :--- | :--- | :--- | ---: | :--- | :--- | :--- | :--- |
| N-01 | Catalogue namespace | Replatform | 1 | Low | Catalogue team lead | 6 services in strict mutual TLS; read-only callers from search and basket | — |
| N-02 | Search namespace | Replatform | 1 | Low | Search team lead | 4 services in strict mutual TLS | N-01 |
| N-03 | Notifications and promotions namespace | Replatform | 1 | Low | Notifications team lead | 4 services in strict mutual TLS; order events come through the integration platform | — |
| N-04 | Customer accounts namespace | Replatform | 2 | Medium | Customer accounts team lead | 5 services in strict mutual TLS; sign-in through the identity service in both regions | — |
| N-05 | Orders and fulfilment namespace | Replatform | 2 | High | Orders team lead | 6 services in strict mutual TLS; workers on queues keep their cloud workload identities | — |
| N-06 | Inventory namespace | Replatform | 2 | Medium | Inventory team lead | 4 services in strict mutual TLS after the export job has a mesh identity | X-01 |
| X-01 | Stock reconciliation export from the data platform's cluster | Replatform | 2 | Medium | Data platform lead | Calls through the mesh gateway with its own mesh identity | — |
| N-07 | Basket and checkout namespace | Replatform | 3 | High | Checkout team lead | 6 services in strict mutual TLS; layer 7 routing for canary releases | N-04 |
| N-08 | Payment namespace | Replatform | 3 | High | Payment team lead | 3 services in strict mutual TLS; egress to the payment provider unchanged | N-07 |
| X-02 | Finance reconciliation job on virtual machines | Retain | 3 | Medium | Finance systems lead | Exception with an end date; closed when the job read order events through the integration platform | — |
| X-03 | Warehouse system callback from colocation | Retain | 3 | Medium | Supply chain architect | Exception with an end date; closed when the callback came through the hub's egress gateway | — |

<a id="tbl-migration-strategies"></a>**Table 3.** Workloads per migration strategy

| Strategy | Workloads | Share |
| :--- | ---: | ---: |
| Retire | 0 | 0.0% |
| Retain | 2 | 18.2% |
| Rehost | 0 | 0.0% |
| Relocate | 0 | 0.0% |
| Repurchase | 0 | 0.0% |
| Replatform | 9 | 81.8% |
| Refactor | 0 | 0.0% |
| **Total** | **11** | **100.0%** |

The order of the waves follows risk and dependency. Wave 1 takes namespaces with few callers and no payment path. Wave 2 takes the namespaces with the most callers from outside. Wave 3 takes basket, checkout and payment, which carry revenue and need canary routing [4].

<a id="sec-waves_and_schedule"></a>

# Waves and Schedule

The rollout has four stages for the whole platform and a fifth that never ends. Strict mode, stage 4, runs namespace by namespace in three waves [1].

<a id="tbl-stages"></a>**Table 4.** Stages [1] [4]

| Stage | Change | Duration | Planned dates |
| :--- | :--- | :--- | :--- |
| 1 | eBPF plugin flow logs on for every order platform namespace; observed call graph compared with the design | 3 weeks | 1 to 21 March 2027 |
| 2 | Default deny network policies generated from observed flows, reviewed by each team and deployed with its services | 4 weeks | 22 March to 18 April |
| 3 | Sidecarless mesh installed; mutual TLS permissive per namespace | 6 weeks | 19 April to 30 May |
| 4 | Mutual TLS strict per namespace, after a flow check | 8 weeks | 31 May to 25 July |
| 5 | Layer 7 routing only for services that need canary releases | Ongoing | From August |

<a id="tbl-migration-waves"></a>**Table 5.** Migration waves

| Wave | Workloads | Count |
| ---: | :--- | ---: |
| 1 | N-01 — Catalogue namespace; N-02 — Search namespace; N-03 — Notifications and promotions namespace | 3 |
| 2 | N-04 — Customer accounts namespace; N-05 — Orders and fulfilment namespace; N-06 — Inventory namespace; X-01 — Stock reconciliation export from the data platform's cluster | 4 |
| 3 | N-07 — Basket and checkout namespace; N-08 — Payment namespace; X-02 — Finance reconciliation job on virtual machines; X-03 — Warehouse system callback from colocation | 4 |

Stage 1 found what flow data always finds: calls the design did not show. The architect compared the observed graph with the container view of the order platform and listed 23 call paths missing from the design and 4 paths in the design that nobody used [4]. Stage 2 turned the observed paths into policies. Each team reviewed its namespace's generated policy in a pull request and deployed it with its services, so that a policy and the service it protects change together [5]. Every policy allowed DNS and telemetry first; the reference design's warning about the forgotten DNS rule was taken literally [5].

<a id="fig-gate"></a>

![The mesh telemetry produces a report of calls without a mesh identity into the namespace over the flow check window. The platform team checks the report and the scheduler inventory, and the namespace owner confirms that no plain-text caller remains or that each has a gateway or a dated exception. The platform team then sets strict mode through the pipeline and watches refused connections for 24 hours, ready to return the namespace to permissive mode.](draft_files/diagram-1.svg)

Figure 1. Sequence diagram: The gate before strict mode on one namespace

The gate was the plan's main control. In version 1.0 its window was one week [1]. The figure shows the gate as it ran from version 1.1, with a window of 35 days.

<a id="sec-dependencies"></a>

# Dependencies

Three callers reached order platform services from outside the mesh. None of them could receive a mesh identity by being moved into a namespace [1] [4].

<a id="tbl-outside"></a>**Table 6.** Callers outside the mesh [1] [4]

| Caller | Calls | Plan |
| :--- | :--- | :--- |
| Stock reconciliation export, data platform's cluster | Inventory services, once a month | Mesh gateway at the cluster edge; the job calls the gateway with its own identity |
| Finance reconciliation job on virtual machines | Orders services, nightly | Exception with an end date; closes when the job reads order events through the integration platform |
| Warehouse system callback from colocation | Orders and fulfilment services, continuously | Exception with an end date; closes when the callback comes through the hub's egress gateway |

Only the first was known in version 1.0. The other two appeared in the flow checks of stage 4, which is what the checks are for [4].

<a id="fig-outside"></a>

![The shared production cluster of the primary region holds the order platform's namespaces in the mesh and a mesh gateway. The stock reconciliation export in the data platform's cluster calls the inventory namespace through the gateway with its own identity. The finance reconciliation job on virtual machines and the warehouse system in colocation call the orders namespace under exceptions with end dates.](draft_files/diagram-2.svg)

Figure 2. Deployment diagram: Callers outside the mesh and how they reach it

The mesh had a dependency of its own. As shared infrastructure in every call, it needed the platform team to run its control plane and certificate authority, upgrade it with the clusters and debug traffic through its proxies [3]. The platform team added one engineer for the year of the rollout, and mesh upgrades joined the cluster upgrade rings [4].

<a id="sec-data_migration"></a>

# Data Migration

No data moved. The plan changed how services call each other, not where data lives. Database connections stayed on the TLS the managed database service provides and were not routed through the mesh [4].

<a id="sec-cutover"></a>

# Cutover

A namespace's cutover to strict mode is one pipeline change, made on a working day between 10:00 and 15:00, never on a Friday, with the namespace owner and a platform engineer watching refused connections [4]. Teams kept releasing on the same days: a release and a mode change in the same namespace were never made in the same hour, so that a failure pointed to one of them [1] [4].

Mesh features were adopted one at a time, and the platform team documented in which layer each function lived: retries stayed in the client libraries, timeouts at the gateway and in the clients, encryption and identity in the mesh [3]. A timeout set in two layers is the classic mesh that nobody can debug [3].

<a id="sec-rollback"></a>

# Rollback

Every namespace could return from strict to permissive mode with one pipeline change, rehearsed in non-production for each namespace before its production cutover [4]. Rollback was used once in production, on 1 July 2027.

<a id="fig-export"></a>

![On the first day of the month the stock reconciliation export in the data platform's cluster calls the inventory services in plain text. The mesh in strict mode refuses the connections and the export fails. The replenishment team's alert reaches operators, who return the inventory namespace to permissive mode; the export is rerun and completes.](draft_files/diagram-3.svg)

Figure 3. Sequence diagram: The monthly export that a one-week check did not see

On 22 June the inventory namespace moved to strict mode after a flow check from 15 to 21 June. The stock reconciliation export ran on 1 July, from the data platform's cluster, outside the mesh, and sent plain-text calls. The mesh refused them. The export failed for 40 minutes before operators returned the namespace to permissive mode [1] [4]. Replenishment's monthly reconciliation started about 90 minutes late; no store order was affected [4].

<a id="sec-validation_and_acceptance"></a>

# Validation and Acceptance

A namespace counts as done when it has been strict for 14 days with no refused connection from a legitimate caller, its policies are in its own repository and deployed with its services, and the mesh telemetry shows every inbound call with a workload identity [4]. The rollout counts as done when all 38 services are strict and every exception has an owner and an end date [1].

<a id="tbl-acceptance"></a>**Table 7.** Acceptance record [1] [4]

| Milestone | Planned | Actual |
| :--- | :--- | :--- |
| Flow logs on, call graph compared | 21 March 2027 | 19 March |
| Default deny in all eight namespaces | 18 April | 26 April; checkout's policy needed a second review |
| Mesh installed, permissive everywhere | 30 May | 30 May |
| Wave 1 strict, 14 services | 13 June | 11 June |
| Wave 2 strict, 15 services | 4 July | 7 September; inventory reverted on 1 July and moved again after the gateway |
| Wave 3 strict, 9 services | 25 July | 14 September |
| All 38 services strict | Month 19, July 2027 | Month 21, 14 September 2027 |
| Exceptions closed | Year 3 | 28 March and 27 June 2028 |

<a id="sec-decommissioning"></a>

# Decommissioning

The rollout retired three things. The allow-all policies of year 1 were deleted namespace by namespace as default deny went in. The payment team's own TLS code was removed from its two services in wave 3, after the mesh carried their identity. And the two exceptions were deleted on the day their callers changed, by the pipeline change that closed them, so that no excepted path outlived its reason [4].

<a id="sec-v11"></a>

## A window that missed the month

Version 1.1 changed the gate after the export failure. The flow check window became 35 days, so that every monthly job runs at least once inside it [1]. Quarterly jobs cannot be seen in 35 days of flows, so they were listed from the scheduler inventory instead; four called order platform services, all from inside the mesh [4]. Callers outside the mesh received mesh identities through a gateway or an exception with an end date [1].

The longer window moved the plan by seven weeks. Wave 1's namespaces were checked again against their logs since stage 3, which already covered more than 35 days, and stayed strict. Inventory returned to strict mode on 7 September, after the export had run once through the gateway; checkout on 31 August; payment, the last namespace, on 14 September 2027, month 21, a fortnight before the peak season's change window closed [1] [4]. No release was frozen at any point [1].

<a id="sec-v12"></a>

## What the mesh cost

Version 1.2 closes the plan. Permissive mode added about 1 ms at the median per call and about 3 % CPU on the general pool nodes; strict mode added nothing measurable beyond that [4]. With nine calls per order, the mesh used about 9 ms of a checkout whose budget had room for it [2] [4]. The two exceptions closed in year 3: the finance reconciliation job moved to order events through the integration platform on 28 March 2028 and the warehouse callback moved to the hub's egress gateway on 27 June 2028 [1] [4]. Layer 7 routing serves the checkout and payment services' canary releases and nothing else [1].

<a id="sec-risks"></a>

# Risks

<a id="tbl-risks"></a>**Table 8.** Risks [3] [5] [1]

| Risk | Treatment | Outcome |
| :--- | :--- | :--- |
| A plain-text caller missed by the flow check | Flow check before strict mode; one-step rollback | Happened on 1 July: the window was one week; became 35 days and a scheduler inventory |
| A forgotten DNS or telemetry rule in default deny | DNS and telemetry allowances first in every generated policy | Held |
| Timeouts or retries in two layers | One layer per function, documented | Held |
| A mesh upgrade breaks every service | Mesh upgrades in the cluster rings, non-production first | Held; two upgrades in the period |
| The rollout slips into the peak season | Strict mode finished before the change window closes at the end of September | Held, with a fortnight to spare |
| Exceptions become permanent | Owner and end date on each; reviewed monthly | Held; both closed in year 3 |

<a id="sec-communication"></a>

# Communication

The platform team published the wave calendar to the eight team leads a month ahead and the flow check report of each namespace a week before its cutover, with every caller that lacked a mesh identity named [4]. Cutovers were announced in the operations channel the day before. After 1 July the data platform and supply chain teams joined the review of every flow check report that showed a caller from their systems [4]. The closing report recommended a 35-day window and a scheduler inventory for any future strict mode, and the platform's review checklist now asks for both [1].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 14.6: Worked Example — Introducing a Mesh without Stopping Delivery*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch14-service-to-service-networking.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 14.1: East-West Traffic*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch14-service-to-service-networking.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 14.2: Service Mesh*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch14-service-to-service-networking.qmd
4. DocForge cloud and network architecture examples (2026). *Mutual TLS for 38 services without a release freeze, and a night-time agent that may only do six things: illustrative assumptions (cases/mesh-and-agents/assumptions.yaml)*.
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 14.5: Network Policies*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch14-service-to-service-networking.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 14.3: eBPF-Based Networking*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch14-service-to-service-networking.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 14.4: Service Discovery*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch14-service-to-service-networking.qmd
