---
title: "Incident Postmortem: A Reporting Job That Evicted Checkout"
subtitle: "Soft tenancy on a shared cluster, and the night its controls were missing"
doc_type: "postmortem"
incident_id: "PLT-2027-07"
service: "Checkout on the shared production cluster of the primary region"
severity: "sev2"
status: "final"
authors:
  - "Platform team lead"
  - "Checkout team lead"
date: "2027-04-02"
started: "2027-03-16T19:54:00+01:00"
detected: "2027-03-16T19:55:00+01:00"
mitigated: "2027-03-16T20:20:00+01:00"
resolved: "2027-03-24T18:00:00+01:00"
language: "en"
diagram_style: outline
data:
  timeline: "data/timeline.csv"
  actions: "data/actions.csv"
document_control:
  version: "1.0.0"
  status: "Final"
  owner: "Platform team lead"
  reviewers:
    - "Merchandising analytics team lead"
    - "Cloud and network architect, order platform"
    - "Head of digital commerce"
  approvers:
    - "Design authority"
---

# Summary {#sec-summary}

On the evening of Tuesday 16 March 2027, a new monthly sales report job was deployed to the shared production cluster of the primary region without resource requests or limits [@sc-handbook-6-6] [@sc-assumptions]. It consumed most of the memory on the nodes it landed on. The nodes evicted pods to recover memory, and order pods were among them, during the evening peak. Checkout errors rose for **25 minutes**, until the job was deleted [@sc-handbook-6-6].

The cluster was shared by design: decision record 0001 chose four shared clusters per environment and region over a cluster per team, and relied on quotas, requests and admission policies for isolation [@sc-handbook-6-6]. On 16 March those controls were incomplete. They were completed within eight days.

<!-- postmortem-metrics -->

Mitigation is recorded when checkout errors returned to normal; resolution when the admission policy and the quotas were enforced in every cluster.

<!-- standards -->

This review names roles and never people.

# Impact {#sec-impact}

| Measure | Value |
| :--- | :--- |
| Checkout error rate | Above 5 % from 19:55 to 20:20, peaking at about 30 % [@sc-assumptions] |
| Failed checkout attempts | About 2,100, of which about 1,500 succeeded on a retry within the hour [@sc-assumptions] |
| Other services | Basket and account pods evicted on the same nodes; the partner APIs were unaffected |
| Availability target | The month's 99.9 % held, using most of its error budget |

: Impact {#tbl-impact}

The report itself did not finish. It ran the next morning on the data platform's dedicated cluster, where it belonged.

# Contributing Factors {#sec-contributing_factors}

| Factor | What the decision assumed | What was true on 16 March |
| :--- | :--- | :--- |
| Requests | Every workload declares requests and limits | The admission policy that checked them had not been enforced; the report declared none [@sc-handbook-6-3] |
| Quotas | Every namespace has a quota | Quotas were set on namespaces created after onboarding started; 9 of 31 had one, not the analytics team's [@sc-assumptions] |
| Priority | Customer-facing pods are evicted last | No priority classes were in use; checkout pods and the report had the same priority [@sc-assumptions] |
| Checkout's requests | Requests close to use, so eviction picks pods above their requests | Checkout's requests were set from averages at go-live and sat below its evening use [@sc-assumptions] |
| Placement | Reports run on the data platform's cluster | Nothing told the analytics team; the shared cluster accepted the deployment |

: Factors and the information available {#tbl-factors}

```diagram
type: sequence
id: fig-eviction
title: "How a report without requests evicted checkout"
alt: "The report job is scheduled onto a general pool node without memory requests and grows until the node is under memory pressure. The node evicts the pods that use most above their requests, which include checkout pods. The autoscaler adds a node and checkout pods restart, but on the pressured nodes they are evicted again until the job is deleted."
participants:
  - id: report
    kind: container
    label: Report job
  - id: node
    kind: container
    label: General pool node
  - id: checkout
    kind: container
    label: Checkout pods
  - id: scaler
    kind: container
    label: Cluster autoscaler
messages:
  - from: report
    to: node
    label: Scheduled without requests
  - from: report
    to: node
    label: Memory grows to most of the node
  - from: node
    to: checkout
    label: Evicted under memory pressure
  - from: scaler
    to: node
    label: Adds nodes
  - from: checkout
    to: node
    label: Restart, evicted again
  - from: node
    to: checkout
    label: Stable after job deleted
    kind: reply
```

# Root Causes {#sec-root_causes}

**Soft tenancy without its controls.** Shared clusters isolate teams only through requests, limits, quotas and admission policies [@sc-handbook-6-3]. The decision record listed them as consequences to carry; the platform team had built them and enforced them for new namespaces, but not yet for the namespaces created before onboarding began, and the admission policy ran in audit mode.

**Eviction picks the pods above their requests.** Under memory pressure a node evicts first the pods that use most beyond what they asked for [@sc-assumptions]. The report asked for nothing. Checkout asked for less than it used in the evening. Both were candidates; the report kept growing, so the evictions continued until it was gone.

**Nothing said where a report runs.** The data platform's dedicated cluster existed for exactly this work. The analytics team had a namespace on the shared cluster from an earlier project and used it.

# Trigger {#sec-trigger}

The first run of a new monthly report, deployed at 19:40 during the evening peak, with no requests or limits [@sc-assumptions].

# Resolution {#sec-resolution}

The on-call engineers deleted the job at 20:18, with the analytics lead's agreement, and checkout recovered by 20:20. On 24 March the admission policy was enforced in every cluster, rejecting workloads without requests and limits, and every namespace received a quota [@sc-handbook-6-6].

# Detection {#sec-detection}

The checkout error alert paged the on-call platform engineer at 19:55, a minute after the first evictions. Finding the cause took 14 more minutes: there was no alert on memory use per namespace, and the engineers sorted namespaces by hand [@sc-assumptions].

# Action Items {#sec-action_items}

<!-- postmortem-actions -->

# Lessons Learned {#sec-lessons_learned}

## What went well {#sec-went_well}

- The checkout alert fired within a minute of the first evictions.
- The analytics lead agreed to stop the job at once, and the report ran safely the next morning.
- The controls the decision record named were already designed; enforcing them took eight days.

## What went wrong {#sec-went_wrong}

- Controls were enforced for new namespaces only; the oldest namespaces, created before the policies, carried the risk.
- The autoscaler added nodes, and the scheduler put checkout pods back on the pressured nodes.
- Checkout's requests were averages from go-live, not its evening use.

## Where we got lucky {#sec-got_lucky}

- It was a Tuesday in March, not a Saturday in December.
- The report failed instead of finishing and running again the next month.

# Timeline {#sec-timeline}

<!-- postmortem-timeline -->

# Supporting Information {#sec-supporting_information}

- *Decision record 0001*: shared clusters per environment and region, with the note appended after this incident.
- *Technology Standards: Compute Platforms and the Decision Method*: where each kind of workload runs.
- The cluster events and the memory metrics of the six affected nodes are kept with the incident record.
