---
title: Six clusters for 180 services, five compute platforms, and a report that evicted checkout
summary: Before wave 3 the retailer sets a compute decision method and a short list of platforms, chooses shared Kubernetes clusters per environment and region over a cluster per team, and learns in its first spring that a job without resource requests can evict checkout pods on a shared node.
source:
  title: Cloud and Network Architecture Handbook
  url: https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch06-kubernetes-platform-architecture.qmd
  section: "5.5, 5.6, 6.1, 6.2, 6.3, 6.6"
---
# Six clusters for 180 services, five compute platforms, and a report that evicted checkout

This is the brief the platform team and the design authority work from. Facts marked *(handbook 6.6)*
or similar come from the section of the *Cloud and Network Architecture Handbook* named in brackets;
figures marked *(assumed)* are illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group is leaving its primary data centre by June 2028. Wave 3 of the exit, from
September 2026 to June 2027, moves 46 applications, including customer-facing services and the data
platform *(handbook 5.6; dates from the enterprise cloud strategy cases)*. In 2026 the retailer has 14
delivery teams that will deploy about 180 services, and a platform team of six engineers *(handbook
6.6)*. The order platform is being built on managed Kubernetes in three zones of the primary region,
with a warm standby in the second EU region *(handbook 1.6)*.

## 2. Business context and drivers

- **A wave that needs answers fast.** Each of the 46 applications needs a compute choice, and the
  architects cannot debate each one *(handbook 5.6)*.
- **Few platforms, run well.** Each platform needs patching, monitoring, security controls and on-call
  skills *(handbook 5.5)*.
- **A small platform team.** Six engineers must run Kubernetes for 14 teams in two regions *(handbook
  6.6)*.
- **A tolerance of 4 hours.** Online ordering runs on the same platform and has a 4-hour impact
  tolerance *(handbook 6.6)*.

## 3. Current state

| Area | Mid-2026 |
| --- | --- |
| Compute in the cloud | About 450 instances in 42 accounts, mostly virtual machines; the 31 oldest accounts were built by hand *(enterprise cloud strategy cases; assumed for this site)* |
| Kubernetes | The order platform's clusters being built in both EU regions; no shared platform *(handbook 1.6, 6.6)* |
| Approved platforms | None written down; teams choose case by case *(assumed)* |
| Licences | A merchandising database cluster on core-based licences *(handbook 5.1)* |
| Store kit | A store edge platform with lightweight Kubernetes on one node per store, two in the largest *(handbook 2.6)* |

## 4. The problem

*Which compute should each wave 3 application use, and how many Kubernetes clusters should six
engineers run for fourteen teams, so that teams move quickly, the platform stays small and one team's
workload cannot hurt another's?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Quick, consistent choices | Time to decide compute for a workload | About 30 minutes once teams know the method *(handbook 5.6)* |
| Few platforms | Approved compute platforms | Five, plus exceptions with review dates *(handbook 5.5)* |
| Defaults that fit | Wave 3 applications on the method's default | Most of the 46 *(handbook 5.6)* |
| Upgrade work a team of six can carry | Cluster upgrades a year | Below 20 *(handbook 6.6; target assumed)* |
| Isolation between teams | Incidents caused by another team's workload | None reaching customers *(assumed)* |

## 6. Scope

**In scope:** the compute decision method and the list of approved platforms; the topology, tenancy
and upgrades of the managed Kubernetes clusters in both EU regions.

**Out of scope:** the store edge clusters' design (the store edge case of the book), the AI platform's
sandboxes, the landing zone's accounts.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Platform team lead | A platform six engineers can run | Owns the clusters and their policies (A) |
| Design authority | Few platforms, consistent choices | Approves the method, the platforms and exceptions (A) |
| Cloud and network architects of the four solutions | Clusters that fit their designs | Consulted (C) |
| Delivery team leads | Namespaces, quotas and releases without waiting | Consulted; own their workloads (R) |
| Head of cloud platform | Accounts and networks for the clusters | Consulted (C) |
| Security architecture | Tenancy controls between teams | Approves policies (A) |
| Finance partner | Cost of idle capacity | Consulted (C) |

## 8. Requirements

1. A compute decision method and a list of approved platforms, with the rules for exceptions.
2. A decision on cluster topology and tenancy before wave 3.
3. Learn from the first incident caused by sharing.

## 9. Constraints

- The provider's managed Kubernetes service; no Kubernetes on premises, because the data centre is
  closing *(handbook 6.4)*.
- Two EU regions *(handbook 6.6)*.
- Licences priced per core stay on dedicated hosts with the retailer's own licences *(handbook 5.1)*.

## 10. Assumptions and open questions

The calendar, the platform entries' wording, the cost estimates beyond the handbook's, and the hours
and people of the incident are illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the architects

1. **Technology standards** for compute: the method and the approved platforms.
2. A **decision record** for the cluster topology.
3. A **postmortem** of the first incident caused by sharing.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Technology standards | Requirement 1 |
| Decision record 0001 | Requirement 2 |
| Postmortem | Requirement 3 |

## Trade-offs accepted

- Soft tenancy on shared clusters, with quotas, policies and roles, instead of hard isolation per
  team *(handbook 6.3, 6.6)*.
- Dedicated clusters only for the data and AI platforms, whose workloads differ most *(handbook 6.6)*.
- Spot capacity for interruptible jobs, with checkpoints, at the risk of December scarcity *(handbook
  5.6)*.

## What happened

- **Six workloads to calibrate.** The six representative workloads used five of the approved
  platforms; the method took about 30 minutes per workload *(handbook 5.6)*.
- **Spot in December.** Spot capacity ran short and replenishment reports arrived three hours late on
  two mornings; the jobs gained an on-demand fallback before their 06:00 deadline *(handbook 5.6)*.
- **An eviction.** In March 2027 a reporting job without resource requests consumed most of the memory
  on production nodes; order pods were evicted in the evening peak, and checkout errors rose for 25
  minutes *(handbook 6.6; date assumed)*.
- **The outcome.** Six clusters served about 180 services by the end of 2027, with 18 upgrades a year,
  about a tenth of the work of a cluster per team; 44 of the 46 wave 3 applications followed the
  method's default *(handbook 5.6, 6.6)*.

## Provenance

The facts come from Sections 5.1 to 5.6 and 6.1 to 6.6 of the *Cloud and Network Architecture
Handbook*, with the order platform from Section 1.6 and the store kit from Section 2.6.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise cloud strategy cases*: [Closing the primary data centre and leaving a virtualization contract](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/datacentre-exit/index.html)
- *Enterprise architecture cases*: [Retiring the ERP and leaving the data centre](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/erp-datacentre-exit/index.html)
- *Secure software delivery cases*: [The delivery platform as tier 0](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/site/platform-tier-zero/index.html)
- *Infrastructure engineering cases*: [A slow API server, an autoscaler that froze on sale day, and 228 clusters upgraded in ten weeks](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/cluster-operations/index.html)
