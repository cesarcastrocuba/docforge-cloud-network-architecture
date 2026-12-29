---
title: "Migration Plan: Strict Mutual TLS for the Order Platform's 38 Services"
subtitle: "From a flat cluster to a sidecarless mesh in four stages, namespace by namespace, without a release freeze"
doc_type: "migration-plan"
program: "Order platform service mesh 2027"
version: "1.2.0"
status: "Approved"
owner: "Platform team lead"
start: "2027-03-01"
end: "2027-09-30"
language: "en"
date: "2028-07-07"
diagram_style: classic
data:
  workloads: "data/workloads.csv"
document_control:
  version: "1.2.0"
  status: "Approved"
  owner: "Platform team lead"
  reviewers:
    - "Cloud and network architect, order platform"
    - "Security architecture"
    - "Delivery team leads of the order platform"
    - "Data platform lead"
  approvers:
    - "Design authority"
  history:
    - version: "1.0.0"
      date: "2027-02-26"
      author: "Platform team lead"
      changes: "Four stages, eight namespaces in three strict-mode waves, a one-week flow check before strict mode"
    - version: "1.1.0"
      date: "2027-07-09"
      author: "Platform team lead"
      changes: "After the export failure of 1 July: flow check window of 35 days, scheduler inventory for quarterly jobs, gateway or dated exception for callers outside the mesh"
    - version: "1.2.0"
      date: "2028-07-07"
      author: "Platform team lead"
      changes: "Closing version: all 38 services strict on 14 September 2027, the two exceptions closed in March and June 2028, measured cost of the mesh"
---

# Context and Scope {#sec-context_and_scope}

Quillmere Retail Group's order platform runs 38 services from eight teams on the shared production clusters, and the teams release several times a week [@mag-handbook-14-6]. In its first year every pod in the cluster could reach every other pod [@mag-handbook-14-1]. The security strategy now requires mutual TLS between services that handle customer data by the end of year 3, and the order platform chose a sidecarless mesh, adopting encryption first [@mag-handbook-14-2].

The plan has one hard condition: no release freeze. Peak season starts in month 22, October 2027, so the work must be done by the end of September, and the teams keep releasing during every stage [@mag-handbook-14-6] [@mag-assumptions].

In scope are the order platform's eight namespaces in the shared production and non-production clusters of both EU regions, and the callers that reach them from outside the mesh. Layer 7 routing beyond the services that need canary releases, the data platform's own cluster and the store systems are out of scope.

<!-- standards -->

# Baseline {#sec-baseline}

| Item | March 2027 |
| :--- | :--- |
| Services | 38 from eight teams, in eight namespaces [@mag-handbook-14-6] [@mag-assumptions] |
| East-west traffic | Allowed between every pod; about nine service calls and four database writes per order [@mag-handbook-14-1] |
| Network policies | Default deny in the reference designs of year 2 for new namespaces; the order platform's namespaces, created in year 1, still allowed all traffic [@mag-handbook-14-5] [@mag-assumptions] |
| Encryption between services | TLS in two services written by the payment team; plain text elsewhere [@mag-assumptions] |
| Flow data | eBPF network plugin with flow logs in the shared clusters [@mag-handbook-14-3] |
| Discovery | Cluster DNS; the data platform consumes order events through the shared integration platform [@mag-handbook-14-4] |

: Baseline {#tbl-baseline}

The flat cluster was a known risk. A code execution flaw in one service, such as a recommendation service, would have reached every database client in the cluster [@mag-handbook-14-1].

# Target {#sec-target}

- Every namespace denies traffic by default and allows each call path, DNS and telemetry explicitly [@mag-handbook-14-5].
- Every call between the 38 services uses mutual TLS with a workload identity tied to the service's account, issued and rotated by the mesh [@mag-handbook-14-2].
- Authorization policies allow calls by identity, so they survive pods moving between nodes and zones [@mag-handbook-14-2].
- Callers outside the mesh come in through a mesh gateway with their own identity, or under an exception with an owner and an end date [@mag-handbook-14-6].
- Layer 7 routing only for services that need canary releases [@mag-handbook-14-6].

# Strategy by Workload {#sec-strategy_by_workload}

The units of this plan are namespaces, not applications. A namespace moves to the mesh without code changes, which is why the table classes it as *replatform*; a caller that stays outside the mesh for a while under an exception is classed as *retain* [@mag-assumptions]. The service counts per namespace are illustrative; the total of 38 follows the handbook [@mag-handbook-14-6].

<!-- migration-inventory -->

<!-- migration-strategy-summary -->

The order of the waves follows risk and dependency. Wave 1 takes namespaces with few callers and no payment path. Wave 2 takes the namespaces with the most callers from outside. Wave 3 takes basket, checkout and payment, which carry revenue and need canary routing [@mag-assumptions].

# Waves and Schedule {#sec-waves_and_schedule}

The rollout has four stages for the whole platform and a fifth that never ends. Strict mode, stage 4, runs namespace by namespace in three waves [@mag-handbook-14-6].

| Stage | Change | Duration | Planned dates |
| :--- | :--- | :--- | :--- |
| 1 | eBPF plugin flow logs on for every order platform namespace; observed call graph compared with the design | 3 weeks | 1 to 21 March 2027 |
| 2 | Default deny network policies generated from observed flows, reviewed by each team and deployed with its services | 4 weeks | 22 March to 18 April |
| 3 | Sidecarless mesh installed; mutual TLS permissive per namespace | 6 weeks | 19 April to 30 May |
| 4 | Mutual TLS strict per namespace, after a flow check | 8 weeks | 31 May to 25 July |
| 5 | Layer 7 routing only for services that need canary releases | Ongoing | From August |

: Stages [@mag-handbook-14-6] [@mag-assumptions] {#tbl-stages}

<!-- migration-waves -->

Stage 1 found what flow data always finds: calls the design did not show. The architect compared the observed graph with the container view of the order platform and listed 23 call paths missing from the design and 4 paths in the design that nobody used [@mag-assumptions]. Stage 2 turned the observed paths into policies. Each team reviewed its namespace's generated policy in a pull request and deployed it with its services, so that a policy and the service it protects change together [@mag-handbook-14-5]. Every policy allowed DNS and telemetry first; the reference design's warning about the forgotten DNS rule was taken literally [@mag-handbook-14-5].

```diagram
type: sequence
id: fig-gate
title: "The gate before strict mode on one namespace"
alt: "The mesh telemetry produces a report of calls without a mesh identity into the namespace over the flow check window. The platform team checks the report and the scheduler inventory, and the namespace owner confirms that no plain-text caller remains or that each has a gateway or a dated exception. The platform team then sets strict mode through the pipeline and watches refused connections for 24 hours, ready to return the namespace to permissive mode."
participants:
  - id: tel
    kind: container
    label: Mesh telemetry
  - id: plat
    kind: person
    label: Platform team
  - id: owner
    kind: person
    label: Namespace owner
  - id: mesh
    kind: container
    label: Mesh control plane
messages:
  - from: tel
    to: plat
    label: Callers without identity, 35 days
  - from: plat
    to: owner
    label: Report and scheduler inventory
  - from: owner
    to: plat
    label: No plain-text caller left
    kind: reply
  - from: plat
    to: mesh
    label: Strict mode through the pipeline
  - from: mesh
    to: plat
    label: Refused connections, 24 hours
    kind: reply
```

The gate was the plan's main control. In version 1.0 its window was one week [@mag-handbook-14-6]. The figure shows the gate as it ran from version 1.1, with a window of 35 days.

# Dependencies {#sec-dependencies}

Three callers reached order platform services from outside the mesh. None of them could receive a mesh identity by being moved into a namespace [@mag-handbook-14-6] [@mag-assumptions].

| Caller | Calls | Plan |
| :--- | :--- | :--- |
| Stock reconciliation export, data platform's cluster | Inventory services, once a month | Mesh gateway at the cluster edge; the job calls the gateway with its own identity |
| Finance reconciliation job on virtual machines | Orders services, nightly | Exception with an end date; closes when the job reads order events through the integration platform |
| Warehouse system callback from colocation | Orders and fulfilment services, continuously | Exception with an end date; closes when the callback comes through the hub's egress gateway |

: Callers outside the mesh [@mag-handbook-14-6] [@mag-assumptions] {#tbl-outside}

Only the first was known in version 1.0. The other two appeared in the flow checks of stage 4, which is what the checks are for [@mag-assumptions].

```diagram
type: deployment
id: fig-outside
title: "Callers outside the mesh and how they reach it"
alt: "The shared production cluster of the primary region holds the order platform's namespaces in the mesh and a mesh gateway. The stock reconciliation export in the data platform's cluster calls the inventory namespace through the gateway with its own identity. The finance reconciliation job on virtual machines and the warehouse system in colocation call the orders namespace under exceptions with end dates."
relation_labels: technology
elements:
  - {id: gw, kind: container, label: "Mesh gateway", technology: "Mesh", description: "Identity for outside callers", at: [0, 1]}
  - {id: inv, kind: container, label: "Inventory", technology: "Namespace", description: "4 services, strict", at: [0, 2]}
  - {id: ord, kind: container, label: "Orders and fulfilment", technology: "Namespace", description: "6 services, strict", at: [1, 2]}
  - {id: exp, kind: container, label: "Stock export job", technology: "Data platform cluster", description: "Monthly", at: [0, 0]}
  - {id: rep, kind: container, label: "Finance reconciliation", technology: "Virtual machines", description: "Exception to March 2028", at: [1, 0]}
  - {id: wh, kind: container, label: "Warehouse system", technology: "Colocation", description: "Exception to June 2028", at: [1, 3]}
nodes:
  - {id: prod, label: "Shared production cluster", technology: "Primary EU region", contains: [gw, inv, ord]}
relations:
  - {from: exp, to: gw, label: "Export calls", technology: "Mutual TLS"}
  - {from: gw, to: inv, label: "Stock queries", technology: "Mutual TLS"}
  - {from: rep, to: ord, label: "Nightly reads", technology: "Plain text, excepted"}
  - {from: wh, to: ord, label: "Callbacks", technology: "Plain text, excepted"}
```

The mesh had a dependency of its own. As shared infrastructure in every call, it needed the platform team to run its control plane and certificate authority, upgrade it with the clusters and debug traffic through its proxies [@mag-handbook-14-2]. The platform team added one engineer for the year of the rollout, and mesh upgrades joined the cluster upgrade rings [@mag-assumptions].

# Data Migration {#sec-data_migration}

No data moved. The plan changed how services call each other, not where data lives. Database connections stayed on the TLS the managed database service provides and were not routed through the mesh [@mag-assumptions].

# Cutover {#sec-cutover}

A namespace's cutover to strict mode is one pipeline change, made on a working day between 10:00 and 15:00, never on a Friday, with the namespace owner and a platform engineer watching refused connections [@mag-assumptions]. Teams kept releasing on the same days: a release and a mode change in the same namespace were never made in the same hour, so that a failure pointed to one of them [@mag-handbook-14-6] [@mag-assumptions].

Mesh features were adopted one at a time, and the platform team documented in which layer each function lived: retries stayed in the client libraries, timeouts at the gateway and in the clients, encryption and identity in the mesh [@mag-handbook-14-2]. A timeout set in two layers is the classic mesh that nobody can debug [@mag-handbook-14-2].

# Rollback {#sec-rollback}

Every namespace could return from strict to permissive mode with one pipeline change, rehearsed in non-production for each namespace before its production cutover [@mag-assumptions]. Rollback was used once in production, on 1 July 2027.

```diagram
type: sequence
id: fig-export
title: "The monthly export that a one-week check did not see"
alt: "On the first day of the month the stock reconciliation export in the data platform's cluster calls the inventory services in plain text. The mesh in strict mode refuses the connections and the export fails. The replenishment team's alert reaches operators, who return the inventory namespace to permissive mode; the export is rerun and completes."
participants:
  - id: job
    kind: container
    label: Stock export job
  - id: mesh
    kind: container
    label: Mesh, inventory namespace
  - id: inv
    kind: container
    label: Inventory services
  - id: ops
    kind: person
    label: Operators
messages:
  - from: job
    to: mesh
    label: Plain-text calls, 06:00
  - from: mesh
    to: job
    label: Connection refused, strict
    kind: reply
  - from: job
    to: ops
    label: Export failed, 06:14
  - from: ops
    to: mesh
    label: Back to permissive, 06:40
  - from: job
    to: inv
    label: Rerun completes, 07:30
```

On 22 June the inventory namespace moved to strict mode after a flow check from 15 to 21 June. The stock reconciliation export ran on 1 July, from the data platform's cluster, outside the mesh, and sent plain-text calls. The mesh refused them. The export failed for 40 minutes before operators returned the namespace to permissive mode [@mag-handbook-14-6] [@mag-assumptions]. Replenishment's monthly reconciliation started about 90 minutes late; no store order was affected [@mag-assumptions].

# Validation and Acceptance {#sec-validation_and_acceptance}

A namespace counts as done when it has been strict for 14 days with no refused connection from a legitimate caller, its policies are in its own repository and deployed with its services, and the mesh telemetry shows every inbound call with a workload identity [@mag-assumptions]. The rollout counts as done when all 38 services are strict and every exception has an owner and an end date [@mag-handbook-14-6].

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

: Acceptance record [@mag-handbook-14-6] [@mag-assumptions] {#tbl-acceptance}

# Decommissioning {#sec-decommissioning}

The rollout retired three things. The allow-all policies of year 1 were deleted namespace by namespace as default deny went in. The payment team's own TLS code was removed from its two services in wave 3, after the mesh carried their identity. And the two exceptions were deleted on the day their callers changed, by the pipeline change that closed them, so that no excepted path outlived its reason [@mag-assumptions].

## A window that missed the month {#sec-v11}

Version 1.1 changed the gate after the export failure. The flow check window became 35 days, so that every monthly job runs at least once inside it [@mag-handbook-14-6]. Quarterly jobs cannot be seen in 35 days of flows, so they were listed from the scheduler inventory instead; four called order platform services, all from inside the mesh [@mag-assumptions]. Callers outside the mesh received mesh identities through a gateway or an exception with an end date [@mag-handbook-14-6].

The longer window moved the plan by seven weeks. Wave 1's namespaces were checked again against their logs since stage 3, which already covered more than 35 days, and stayed strict. Inventory returned to strict mode on 7 September, after the export had run once through the gateway; checkout on 31 August; payment, the last namespace, on 14 September 2027, month 21, a fortnight before the peak season's change window closed [@mag-handbook-14-6] [@mag-assumptions]. No release was frozen at any point [@mag-handbook-14-6].

## What the mesh cost {#sec-v12}

Version 1.2 closes the plan. Permissive mode added about 1 ms at the median per call and about 3 % CPU on the general pool nodes; strict mode added nothing measurable beyond that [@mag-assumptions]. With nine calls per order, the mesh used about 9 ms of a checkout whose budget had room for it [@mag-handbook-14-1] [@mag-assumptions]. The two exceptions closed in year 3: the finance reconciliation job moved to order events through the integration platform on 28 March 2028 and the warehouse callback moved to the hub's egress gateway on 27 June 2028 [@mag-handbook-14-6] [@mag-assumptions]. Layer 7 routing serves the checkout and payment services' canary releases and nothing else [@mag-handbook-14-6].

# Risks {#sec-risks}

| Risk | Treatment | Outcome |
| :--- | :--- | :--- |
| A plain-text caller missed by the flow check | Flow check before strict mode; one-step rollback | Happened on 1 July: the window was one week; became 35 days and a scheduler inventory |
| A forgotten DNS or telemetry rule in default deny | DNS and telemetry allowances first in every generated policy | Held |
| Timeouts or retries in two layers | One layer per function, documented | Held |
| A mesh upgrade breaks every service | Mesh upgrades in the cluster rings, non-production first | Held; two upgrades in the period |
| The rollout slips into the peak season | Strict mode finished before the change window closes at the end of September | Held, with a fortnight to spare |
| Exceptions become permanent | Owner and end date on each; reviewed monthly | Held; both closed in year 3 |

: Risks [@mag-handbook-14-2] [@mag-handbook-14-5] [@mag-handbook-14-6] {#tbl-risks}

# Communication {#sec-communication}

The platform team published the wave calendar to the eight team leads a month ahead and the flow check report of each namespace a week before its cutover, with every caller that lacked a mesh identity named [@mag-assumptions]. Cutovers were announced in the operations channel the day before. After 1 July the data platform and supply chain teams joined the review of every flow check report that showed a caller from their systems [@mag-assumptions]. The closing report recommended a 35-day window and a scheduler inventory for any future strict mode, and the platform's review checklist now asks for both [@mag-handbook-14-6].
