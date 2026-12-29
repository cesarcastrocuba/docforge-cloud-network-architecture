---
title: "Shared Kubernetes Clusters per Environment and Region, with Dedicated Clusters for Data and AI"
doc_type: "adr"
adr_id: 1
status: "accepted"
date: "2026-05-20"
decision_makers:
  - "Platform team lead"
  - "Design authority"
consulted:
  - "Cloud and network architects of the four solutions"
  - "Delivery team leads"
  - "Security architecture"
  - "Head of cloud platform"
informed:
  - "All delivery teams"
  - "Finance partner"
tags:
  - "kubernetes"
  - "tenancy"
  - "platform"
language: "en"
diagram_style: classic
---

# Context and Problem Statement {#sec-context}

The retailer's platform team is preparing Kubernetes for wave 3 of the data centre exit. Fourteen delivery teams will deploy about 180 services; online ordering, which runs on the platform, has an impact tolerance of 4 hours; the infrastructure strategy sets two EU regions [@sc-handbook-6-6]. The platform team has six engineers [@sc-handbook-6-6].

The order platform's clusters are being built now, one production and one non-production cluster in each region, and other teams are asking for clusters of their own [@sc-assumptions]. How many clusters should the platform run, and how should teams share them?

<!-- standards -->

# Decision Drivers {#sec-drivers}

- Upgrade work six engineers can carry: every cluster is upgraded several times a year [@sc-handbook-6-6].
- Capacity overhead: each cluster carries its own system pods, spare nodes and control plane [@sc-handbook-6-1].
- Isolation between teams, so that one team's workload or mistake does not reach another's customers [@sc-handbook-6-3].
- Workloads whose shape differs from the rest: the data platform's heavy batch and the AI platform's accelerators and sandboxes [@sc-handbook-6-6].

# Considered Options {#sec-options}

- A cluster per team, per environment and per region
- Shared clusters per environment and region
- Shared clusters per environment and region, plus dedicated clusters where needed

# Decision Outcome {#sec-outcome}

Chosen option: "Shared clusters per environment and region, plus dedicated clusters where needed", because it needs about a tenth of the upgrade work of a cluster per team and keeps the two platforms whose workloads differ most apart from the rest [@sc-handbook-6-6].

| Option | Clusters | Upgrade work per year | Capacity overhead | Isolation |
| :--- | :--- | :--- | :--- | :--- |
| Cluster per team, per environment, per region | 56 | About 170 cluster upgrades | High: many small clusters | Strong between teams |
| Shared per environment and region | 4 | About 12 cluster upgrades | Low | Soft tenancy with controls |
| Shared, plus dedicated where needed | 6 | About 18 cluster upgrades | Low | Soft tenancy; dedicated for data and AI |

: The options compared [@sc-handbook-6-6] {#tbl-options}

- **Clusters.** Four shared clusters, production and non-production in each EU region, and two dedicated clusters for the data and AI platforms [@sc-handbook-6-6]. The order platform's clusters, being built, become the shared production and non-production clusters; its teams are their first tenants [@sc-assumptions].
- **Inside each cluster.** A regional control plane, three node pools, general, memory and spot, with nodes in three zones; platform services deployed from one set of code [@sc-handbook-6-1].
- **Tenancy.** Each team receives namespaces with quotas, network policies and roles scoped to them [@sc-handbook-6-3].
- **Upgrades.** Three times a year, in rings: non-production first, then production one region at a time [@sc-handbook-6-6].
- **Fleet.** All clusters take their configuration from one fleet repository; the store edge clusters are expected to follow [@sc-handbook-6-2].

```diagram
type: deployment
id: fig-clusters
title: "Six clusters in two EU regions"
alt: "In each EU region the platform runs a shared production cluster and a shared non-production cluster, each with general, memory and spot node pools in three zones. The data platform and the AI platform each have a dedicated cluster in the primary region. One fleet repository configures all six; three of its links are drawn."
relation_labels: technology
elements:
  - {id: fleet, kind: container, label: "Fleet repository", technology: "Git", description: "Configuration of all clusters", at: [2, 1]}
  - {id: prod1, kind: container, label: "Shared production", technology: "Managed Kubernetes", description: "Three node pools", at: [0, 0]}
  - {id: np1, kind: container, label: "Shared non-production", technology: "Managed Kubernetes", description: "Three node pools", at: [1, 0]}
  - {id: data, kind: container, label: "Data platform", technology: "Dedicated cluster", description: "Batch and analytics", at: [0, 1]}
  - {id: ai, kind: container, label: "AI platform", technology: "Dedicated cluster", description: "Accelerators, sandboxes", at: [1, 1]}
  - {id: prod2, kind: container, label: "Shared production", technology: "Managed Kubernetes", description: "Three node pools", at: [0, 2]}
  - {id: np2, kind: container, label: "Shared non-production", technology: "Managed Kubernetes", description: "Three node pools", at: [1, 2]}
nodes:
  - {id: r1, label: "Primary EU region", technology: "Platform accounts", contains: [prod1, np1, data, ai]}
  - {id: r2, label: "Second EU region", technology: "Platform accounts", contains: [prod2, np2]}
relations:
  - {from: fleet, to: np1, label: "Configures", technology: "GitOps"}
  - {from: fleet, to: ai, label: "Configures", technology: "GitOps"}
  - {from: fleet, to: np2, label: "Configures", technology: "GitOps"}
```

## Consequences {#sec-consequences}

- Good, because about 18 upgrades a year fit a team of six; 56 clusters would have needed about 170 [@sc-handbook-6-6].
- Good, because spare capacity is shared, so fewer nodes wait idle.
- Good, because every team gets the same platform services, policies and telemetry.
- Bad, because tenancy is soft: a workload that ignores its limits can take resources from another team's pods on the same nodes. Quotas, requests and admission policies must carry the isolation that separate clusters would give [@sc-handbook-6-3].
- Bad, because an upgrade or a misconfiguration of a shared cluster reaches every team in it; the rings limit the reach to one environment or one region at a time.
- Neutral, because the order platform's teams join first, and they may arrive before every tenancy policy is in place.

## Confirmation {#sec-confirmation}

- Upgrades are counted each year; more than 24 reopens the decision.
- Every namespace has a quota, network policies and scoped roles before its first deployment.
- Incidents caused by another team's workload are reviewed at the design authority.

# Pros and Cons of the Options {#sec-pros-cons}

## A cluster per team, per environment and per region {#sec-option-per-team}

- Good, because isolation between teams is strong: a team's mistake stays in its clusters.
- Bad, because 56 clusters need about 170 upgrades a year, and many small clusters carry high capacity overhead [@sc-handbook-6-6].

## Shared per environment and region {#sec-option-shared}

- Good, because only four clusters need upgrading.
- Bad, because the data platform's heavy batch and the AI platform's accelerators would share nodes and policies with customer-facing services.

## Shared, plus dedicated where needed {#sec-option-shared-dedicated}

- Good, because the two most different workloads have their own clusters at the cost of six more upgrades a year.
- Bad, because soft tenancy remains for the 14 delivery teams.

# More Information {#sec-more}

Appended on 2 April 2027: on 16 March 2027 a reporting job deployed without resource requests consumed most of the memory on production nodes in the primary region and evicted order pods during the evening peak; checkout errors rose for 25 minutes [@sc-handbook-6-6] [@sc-assumptions]. Quotas had been set on new namespaces only. Admission policies now reject workloads without requests and limits or from unapproved registries, and every namespace has a quota [@sc-handbook-6-3] [@sc-handbook-6-6]. The postmortem of this case records the incident. The decision stands: the incident was a gap in tenancy controls, not a reason for a cluster per team.
