# Shared Kubernetes Clusters per Environment and Region, with Dedicated Clusters for Data and AI

2026-05-20
<a id="sec-context"></a>

# Context and Problem Statement

The retailer's platform team is preparing Kubernetes for wave 3 of the data centre exit. Fourteen delivery teams will deploy about 180 services; online ordering, which runs on the platform, has an impact tolerance of 4 hours; the infrastructure strategy sets two EU regions [1]. The platform team has six engineers [1].

The order platform's clusters are being built now, one production and one non-production cluster in each region, and other teams are asking for clusters of their own [2]. How many clusters should the platform run, and how should teams share them?

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-drivers"></a>

# Decision Drivers

- Upgrade work six engineers can carry: every cluster is upgraded several times a year [1].
- Capacity overhead: each cluster carries its own system pods, spare nodes and control plane [3].
- Isolation between teams, so that one team's workload or mistake does not reach another's customers [4].
- Workloads whose shape differs from the rest: the data platform's heavy batch and the AI platform's accelerators and sandboxes [1].

<a id="sec-options"></a>

# Considered Options

- A cluster per team, per environment and per region
- Shared clusters per environment and region
- Shared clusters per environment and region, plus dedicated clusters where needed

<a id="sec-outcome"></a>

# Decision Outcome

Chosen option: "Shared clusters per environment and region, plus dedicated clusters where needed", because it needs about a tenth of the upgrade work of a cluster per team and keeps the two platforms whose workloads differ most apart from the rest [1].

<a id="tbl-options"></a>**Table 1.** The options compared [1]

| Option | Clusters | Upgrade work per year | Capacity overhead | Isolation |
| :--- | :--- | :--- | :--- | :--- |
| Cluster per team, per environment, per region | 56 | About 170 cluster upgrades | High: many small clusters | Strong between teams |
| Shared per environment and region | 4 | About 12 cluster upgrades | Low | Soft tenancy with controls |
| Shared, plus dedicated where needed | 6 | About 18 cluster upgrades | Low | Soft tenancy; dedicated for data and AI |

- **Clusters.** Four shared clusters, production and non-production in each EU region, and two dedicated clusters for the data and AI platforms [1]. The order platform's clusters, being built, become the shared production and non-production clusters; its teams are their first tenants [2].
- **Inside each cluster.** A regional control plane, three node pools, general, memory and spot, with nodes in three zones; platform services deployed from one set of code [3].
- **Tenancy.** Each team receives namespaces with quotas, network policies and roles scoped to them [4].
- **Upgrades.** Three times a year, in rings: non-production first, then production one region at a time [1].
- **Fleet.** All clusters take their configuration from one fleet repository; the store edge clusters are expected to follow [5].

<a id="fig-clusters"></a>

![In each EU region the platform runs a shared production cluster and a shared non-production cluster, each with general, memory and spot node pools in three zones. The data platform and the AI platform each have a dedicated cluster in the primary region. One fleet repository configures all six; three of its links are drawn.](draft_files/diagram-1.svg)

Figure 1. Deployment diagram: Six clusters in two EU regions

<a id="sec-consequences"></a>

## Consequences

- Good, because about 18 upgrades a year fit a team of six; 56 clusters would have needed about 170 [1].
- Good, because spare capacity is shared, so fewer nodes wait idle.
- Good, because every team gets the same platform services, policies and telemetry.
- Bad, because tenancy is soft: a workload that ignores its limits can take resources from another team's pods on the same nodes. Quotas, requests and admission policies must carry the isolation that separate clusters would give [4].
- Bad, because an upgrade or a misconfiguration of a shared cluster reaches every team in it; the rings limit the reach to one environment or one region at a time.
- Neutral, because the order platform's teams join first, and they may arrive before every tenancy policy is in place.

<a id="sec-confirmation"></a>

## Confirmation

- Upgrades are counted each year; more than 24 reopens the decision.
- Every namespace has a quota, network policies and scoped roles before its first deployment.
- Incidents caused by another team's workload are reviewed at the design authority.

<a id="sec-pros-cons"></a>

# Pros and Cons of the Options

<a id="sec-option-per-team"></a>

## A cluster per team, per environment and per region

- Good, because isolation between teams is strong: a team's mistake stays in its clusters.
- Bad, because 56 clusters need about 170 upgrades a year, and many small clusters carry high capacity overhead [1].

<a id="sec-option-shared"></a>

## Shared per environment and region

- Good, because only four clusters need upgrading.
- Bad, because the data platform's heavy batch and the AI platform's accelerators would share nodes and policies with customer-facing services.

<a id="sec-option-shared-dedicated"></a>

## Shared, plus dedicated where needed

- Good, because the two most different workloads have their own clusters at the cost of six more upgrades a year.
- Bad, because soft tenancy remains for the 14 delivery teams.

<a id="sec-more"></a>

# More Information

Appended on 2 April 2027: on 16 March 2027 a reporting job deployed without resource requests consumed most of the memory on production nodes in the primary region and evicted order pods during the evening peak; checkout errors rose for 25 minutes [1] [2]. Quotas had been set on new namespaces only. Admission policies now reject workloads without requests and limits or from unapproved registries, and every namespace has a quota [4] [1]. The postmortem of this case records the incident. The decision stands: the incident was a gap in tenancy controls, not a reason for a cluster per team.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 6.6: Worked Example — One Cluster per Team or One per Environment*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch06-kubernetes-platform-architecture.qmd
2. DocForge cloud and network architecture examples (2026). *Six clusters for 180 services, five compute platforms, and a report that evicted checkout: illustrative assumptions (cases/shared-clusters/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 6.1: Cluster Design*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch06-kubernetes-platform-architecture.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 6.3: Tenancy on Kubernetes*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch06-kubernetes-platform-architecture.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 6.2: Multi-Cluster and Fleet Management*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch06-kubernetes-platform-architecture.qmd
