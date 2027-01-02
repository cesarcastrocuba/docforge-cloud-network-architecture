# Incident Postmortem: A Reporting Job That Evicted Checkout

*Soft tenancy on a shared cluster, and the night its controls were missing*

2027-04-02
<a id="sec-summary"></a>

# Summary

On the evening of Tuesday 16 March 2027, a new monthly sales report job was deployed to the shared production cluster of the primary region without resource requests or limits [1] [2]. It consumed most of the memory on the nodes it landed on. The nodes evicted pods to recover memory, and order pods were among them, during the evening peak. Checkout errors rose for **25 minutes**, until the job was deleted [1].

The cluster was shared by design: decision record 0001 chose four shared clusters per environment and region over a cluster per team, and relied on quotas, requests and admission policies for isolation [1]. On 16 March those controls were incomplete. They were completed within eight days.

<a id="tbl-postmortem-metrics"></a>**Table 1.** Incident metrics

| Metric | Interval | Duration |
| :--- | :--- | ---: |
| Time to detect | Started → Detected | 1m |
| Time to mitigate | Detected → Mitigated | 25m |
| Time to resolve | Mitigated → Resolved | 7d 21h 40m |
| Total duration | Started → Resolved | 7d 22h 6m |
| Impact duration | Started → Mitigated | 26m |

Mitigation is recorded when checkout errors returned to normal; resolution when the admission policy and the quotas were enforced in every cluster.

This document follows [Google SRE book, chapter 15 and appendix D](https://sre.google/sre-book/postmortem-culture/) and [The Site Reliability Workbook, chapter 10](https://sre.google/workbook/postmortem-culture/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

This review names roles and never people.

<a id="sec-impact"></a>

# Impact

<a id="tbl-impact"></a>**Table 2.** Impact

| Measure | Value |
| :--- | :--- |
| Checkout error rate | Above 5 % from 19:55 to 20:20, peaking at about 30 % [2] |
| Failed checkout attempts | About 2,100, of which about 1,500 succeeded on a retry within the hour [2] |
| Other services | Basket and account pods evicted on the same nodes; the partner APIs were unaffected |
| Availability target | The month's 99.9 % held, using most of its error budget |

The report itself did not finish. It ran the next morning on the data platform's dedicated cluster, where it belonged.

<a id="sec-contributing_factors"></a>

# Contributing Factors

<a id="tbl-factors"></a>**Table 3.** Factors and the information available

| Factor | What the decision assumed | What was true on 16 March |
| :--- | :--- | :--- |
| Requests | Every workload declares requests and limits | The admission policy that checked them had not been enforced; the report declared none [3] |
| Quotas | Every namespace has a quota | Quotas were set on namespaces created after onboarding started; 9 of 31 had one, not the analytics team's [2] |
| Priority | Customer-facing pods are evicted last | No priority classes were in use; checkout pods and the report had the same priority [2] |
| Checkout's requests | Requests close to use, so eviction picks pods above their requests | Checkout's requests were set from averages at go-live and sat below its evening use [2] |
| Placement | Reports run on the data platform's cluster | Nothing told the analytics team; the shared cluster accepted the deployment |

<a id="fig-eviction"></a>

![The report job is scheduled onto a general pool node without memory requests and grows until the node is under memory pressure. The node evicts the pods that use most above their requests, which include checkout pods. The autoscaler adds a node and checkout pods restart, but on the pressured nodes they are evicted again until the job is deleted.](draft_files/diagram-1.svg)

Figure 1. Sequence diagram: How a report without requests evicted checkout

<a id="sec-root_causes"></a>

# Root Causes

**Soft tenancy without its controls.** Shared clusters isolate teams only through requests, limits, quotas and admission policies [3]. The decision record listed them as consequences to carry; the platform team had built them and enforced them for new namespaces, but not yet for the namespaces created before onboarding began, and the admission policy ran in audit mode.

**Eviction picks the pods above their requests.** Under memory pressure a node evicts first the pods that use most beyond what they asked for [2]. The report asked for nothing. Checkout asked for less than it used in the evening. Both were candidates; the report kept growing, so the evictions continued until it was gone.

**Nothing said where a report runs.** The data platform's dedicated cluster existed for exactly this work. The analytics team had a namespace on the shared cluster from an earlier project and used it.

<a id="sec-trigger"></a>

# Trigger

The first run of a new monthly report, deployed at 19:40 during the evening peak, with no requests or limits [2].

<a id="sec-resolution"></a>

# Resolution

The on-call engineers deleted the job at 20:18, with the analytics lead's agreement, and checkout recovered by 20:20. On 24 March the admission policy was enforced in every cluster, rejecting workloads without requests and limits, and every namespace received a quota [1].

<a id="sec-detection"></a>

# Detection

The checkout error alert paged the on-call platform engineer at 19:55, a minute after the first evictions. Finding the cause took 14 more minutes: there was no alert on memory use per namespace, and the engineers sorted namespaces by hand [2].

<a id="sec-action_items"></a>

# Action Items

<a id="tbl-postmortem-actions"></a>**Table 4.** Action items

| ID and action | Priority and type |
| :--- | :--- |
| EV-01 · Admission policy rejects workloads without CPU and memory requests and limits, or from unapproved registries, in every cluster; verified by a test deployment in each cluster | P0 · Prevent |
| EV-02 · Every namespace has a resource quota; quotas set from the last 30 days of use plus headroom; verified by a pipeline check on namespace creation | P0 · Prevent |
| EV-03 · Priority classes: customer-facing tier 1 services above batch and reports; verified in the next zone test by evicting a batch pod first | P1 · Mitigate |
| EV-04 · Checkout and basket requests set from measured use at the December peak instead of the averages used at go-live | P1 · Mitigate |
| EV-05 · Monthly and yearly reports belong on the data platform's cluster; the onboarding guide says where each kind of workload runs | P1 · Process |
| EV-06 · Alert on memory pressure per node pool and on memory use per namespace above its quota's 85 % | P2 · Detect |

<a id="tbl-postmortem-action-owners"></a>**Table 5.** Action ownership

| ID | Owner | Due | Status | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| EV-01 | Platform team lead | 2027-03-24 | Done | PLT-412 |
| EV-02 | Platform team lead | 2027-03-24 | Done | PLT-413 |
| EV-03 | Platform team lead | 2027-04-30 | Open | PLT-418 |
| EV-04 | Checkout team lead | 2027-04-30 | Open | CHK-207 |
| EV-05 | Platform team lead | 2027-04-16 | Open | PLT-420 |
| EV-06 | Platform team lead | 2027-05-31 | Open | PLT-425 |

<a id="sec-lessons_learned"></a>

# Lessons Learned

<a id="sec-went_well"></a>

## What went well

- The checkout alert fired within a minute of the first evictions.
- The analytics lead agreed to stop the job at once, and the report ran safely the next morning.
- The controls the decision record named were already designed; enforcing them took eight days.

<a id="sec-went_wrong"></a>

## What went wrong

- Controls were enforced for new namespaces only; the oldest namespaces, created before the policies, carried the risk.
- The autoscaler added nodes, and the scheduler put checkout pods back on the pressured nodes.
- Checkout's requests were averages from go-live, not its evening use.

<a id="sec-got_lucky"></a>

## Where we got lucky

- It was a Tuesday in March, not a Saturday in December.
- The report failed instead of finishing and running again the next month.

<a id="sec-timeline"></a>

# Timeline

<a id="tbl-postmortem-timeline"></a>**Table 6.** Incident timeline

| Offset and time | Event | Source |
| :--- | :--- | :--- |
| -0:14 19:40+01:00 | The merchandising analytics team's new monthly sales report job starts on the shared production cluster of the primary region; its manifest has no memory requests or limits | Deployment log |
| -0:02 19:52+01:00 | Six general pool nodes report memory pressure; the report's pods hold most of their memory | Cluster metrics |
| +0:00 19:54+01:00 | The nodes evict pods to recover memory; checkout and basket pods use more memory than their requests and are among the first evicted | Cluster events |
| +0:01 19:55+01:00 | Checkout error rate passes 5 %; the on-call platform engineer is paged | Alerting |
| +0:09 20:03+01:00 | The cluster autoscaler adds nodes; new checkout pods start and are evicted again on the pressured nodes | Cluster events |
| +0:15 20:09+01:00 | The checkout team's on-call joins; the engineers find the report job by memory use per namespace | Incident channel |
| +0:24 20:18+01:00 | The report job is deleted with the agreement of the merchandising analytics team's lead | Incident channel |
| +0:26 20:20+01:00 | Checkout error rate back below 0.5 %; evicted pods rescheduled | Alerting |
| +1:36 21:30+01:00 | Incident closed; the report runs the next morning on the data platform's cluster | Incident record |
| +190:06 2027-03-24 18:00+01:00 | Admission policy rejecting workloads without requests and limits enforced in every cluster; quotas on every namespace | Change record |

<a id="sec-supporting_information"></a>

# Supporting Information

- *Decision record 0001*: shared clusters per environment and region, with the note appended after this incident.
- *Technology Standards: Compute Platforms and the Decision Method*: where each kind of workload runs.
- The cluster events and the memory metrics of the six affected nodes are kept with the incident record.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 6.6: Worked Example — One Cluster per Team or One per Environment*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch06-kubernetes-platform-architecture.qmd
2. DocForge cloud and network architecture examples (2026). *Six clusters for 180 services, five compute platforms, and a report that evicted checkout: illustrative assumptions (cases/shared-clusters/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 6.3: Tenancy on Kubernetes*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch06-kubernetes-platform-architecture.qmd
