# Technology Standards: Compute Platforms and the Decision Method

*Four questions in order, five platforms and a review trigger for every choice*

2027-07-13
<a id="sec-purpose_scope"></a>

# Purpose and Scope

Wave 3 of the data centre exit moved 46 applications, among them customer-facing services and the data platform, between September 2026 and June 2027 [1] [2]. Each needed a compute choice. These standards give every team the same four questions in the same order, a short list of platforms the retailer runs well, and a record that lets a later team revisit the choice [3].

They apply to every new workload and to every workload that moves. The design authority adopted them in year 1, and they set the enterprise's default: containers, on serverless containers or the shared Kubernetes platform, unless an earlier question says otherwise [3].

This document follows The TOGAF Standard, 10th Edition: Architecture Repository, Standards Information Base (The Open Group, 2022) and [TOGAF 9.1, chapter 41.4 Standards Information Base (The Open Group, 2011)](https://pubs.opengroup.org/architecture/togaf91-doc/m/chap41.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-lifecycle"></a>

# Standards Lifecycle

Entries are proposed by the platform team or a solution architect, tried on at least one workload and approved by the design authority. An entry replaced by another stays in the catalogue as obsolete, with the reason, so that the next reader knows what was tried.

<a id="tbl-standards-summary"></a>**Table 1.** Standards by domain and lifecycle stage

| Domain | Active | Obsolete |
| :--- | ---: | ---: |
| Technology | 10 | 2 |

<a id="sec-catalog"></a>

# Standards Catalogue

<a id="tbl-standards-technology"></a>**Table 2.** Technology standards

| Category | Standard | Class | Status | Next review |
| :--- | :--- | :--- | :--- | :--- |
| Governance | **Exceptions approved by the design authority with a review date** | Organizational | Standard (active) | 2028-07-31 |
| Method | **Each workload's answers and choice recorded with a review trigger** | Organizational | Standard (active) | 2028-07-31 |
| Method | **The compute decision questions in a fixed order** | Organizational | Standard (active) | 2028-07-31 |
| Platforms | **Functions for event-driven short work** | Organizational | Standard (active) | 2028-07-31 |
| Platforms | **One managed Kubernetes platform per region Kubernetes, provider's supported versions** | Industry | Standard (active) | 2028-07-31 |
| Platforms | **Sandboxed container runtime for untrusted code** | Organizational | Standard (active) | 2028-07-31 |
| Platforms | **Serverless containers for small services with variable load** | Organizational | Standard (active) | 2028-07-31 |
| Platforms | **Spot virtual machines for interruptible batch with checkpoints and an on-demand fallback** | Organizational | Standard (active) | 2028-07-31 |
| Platforms | **The store edge platform for work that must run in stores** | Organizational | Standard (active) | 2028-07-31 |
| Platforms | **Virtual machines for full operating systems and server licences** | Organizational | Standard (active) | 2028-07-31 |
| Platforms | **A team's own container service or cluster** | Organizational | Retired (obsolete) | — |
| Platforms | **Spot virtual machines for interruptible batch with checkpoints** | Organizational | Retired (obsolete) | — |

<a id="sec-questions"></a>

## The four questions

<a id="tbl-questions"></a>**Table 3.** The decision questions in order [3]

| Order | Question | If yes |
| :--- | :--- | :--- |
| 1 | Does the workload need a full operating system, server licences or special hardware? | Virtual machines, dedicated hosts or accelerators (CMP-03) |
| 2 | Does it run code the retailer did not write or review? | Sandboxed container runtime (CMP-07) |
| 3 | Is it triggered by events and short? | Functions (CMP-09) |
| 4 | Does it need Kubernetes features, such as operators or custom scheduling? | Shared Kubernetes platform (CMP-06) |
| — | None of these | Serverless containers (CMP-08) |

Most workloads answer no to the first three questions, and the method sends them to containers [3]. The record of each choice names the answers, the option and the **review trigger**: the load, cost or change at which another option would win [3].

<a id="sec-calibration"></a>

## Calibration on six workloads

Before wave 3, the architects ran six representative workloads through the method. Each owner answered the questions; the architects estimated costs at expected load and wrote the trigger [1].

<a id="tbl-calibration"></a>**Table 4.** The six calibration workloads [1]

| Workload | Key needs | Choice | Review trigger |
| :--- | :--- | :--- | :--- |
| Product catalogue API | Variable load, short requests | Serverless containers | Above 40 requests per second sustained |
| Order services | Steady load, Kubernetes operators for messaging | Managed Kubernetes platform | Platform change |
| Image resizing | Triggered by uploads, seconds per file | Functions | Above 2 million images a month |
| Merchandising database | Core-based licence | Dedicated hosts with own licences | Licence renewal |
| Nightly analytics jobs | Interruptible, heavy | Spot virtual machines with checkpoints | Spot interruptions above 10 % |
| Supplier portal plugin runner | Supplier-provided scripts | Sandboxed container runtime | Any change of supplier access |

The six choices used four of the five approved platforms, plus the sandboxed runtime class of the managed Kubernetes platform (CMP-07). Virtual machines came twice, once on dedicated hosts and once on spot capacity. The others were the managed Kubernetes platform, its sandboxed runtime, serverless containers and functions [1]. The supplier portal's plugin runner received the sandboxed runtime because suppliers upload their own scripts; it is the second question, not the first, that decided it [1].

<a id="sec-results"></a>

## Results of wave 3

<a id="tbl-results"></a>**Table 5.** Results of wave 3

| Result | Value |
| :--- | :--- |
| Time per workload once teams knew the method | About 30 minutes [1] |
| Applications that followed the default answer | 44 of 46; two exceptions approved with review dates [1] |
| Components on virtual machines for licence reasons | Three, the merchandising database cluster among them [4] |
| Components on the managed Kubernetes platform | 12 [5] |
| Small web services on serverless containers | 9, at about a third of the cost of cluster capacity at their load [5] |

In December 2026 spot capacity in the region became scarce. The nightly analytics jobs were interrupted again and again, and the replenishment reports arrived three hours late on two mornings [1]. The jobs had checkpoints, so no work was lost, but nothing started them elsewhere when the deadline came near. CMP-04 adds an on-demand fallback that starts when a job risks missing its 06:00 deadline [1].

<a id="sec-transitions"></a>

# Phase-Out and Replacement

<a id="tbl-standards-transitions"></a>**Table 6.** Standards being phased out or retired

| Standard | Status | Replaced by | Rationale |
| :--- | :--- | :--- | :--- |
| **Spot virtual machines for interruptible batch with checkpoints** | Retired (obsolete) | Spot virtual machines for interruptible batch with checkpoints and an on-demand fallback | Without a fallback, replenishment reports arrived three hours late on two December mornings |
| **A team's own container service or cluster** | Retired (obsolete) | One managed Kubernetes platform per region Kubernetes, provider's supported versions | Security controls, cost reports and on-call built again for each; not approved after July 2026 |

A team's own container service or cluster (CMP-11) is no longer approved: three container services would mean security controls, cost reports and on-call rotas built three times [3]. Teams that had started one in 2026 moved to the shared platform during wave 3 [2].

<a id="sec-exemptions"></a>

# Exemptions

An exemption is an exception approved by the design authority with a review date (CMP-12). Wave 3 had two. Each names the question it fails, the reason and the date on which the choice is revisited [1].

<a id="sec-governance"></a>

# Governance and Review

The design authority owns the method and the catalogue; the platform team owns the platforms and proposes changes. The catalogue is reviewed each July, before the next wave's planning. A platform that serves few workloads is a candidate for retirement at each review: five platforms run well, fifteen run badly [3].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 5.6: Worked Example — Choosing Compute for Six Workloads*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch05-choosing-compute.qmd
2. DocForge cloud and network architecture examples (2026). *Six clusters for 180 services, five compute platforms, and a report that evicted checkout: illustrative assumptions (cases/shared-clusters/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 5.5: A Compute Decision Method*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch05-choosing-compute.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 5.1: Virtual Machines and Bare Metal*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch05-choosing-compute.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 5.2: Containers and Managed Container Services*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch05-choosing-compute.qmd
