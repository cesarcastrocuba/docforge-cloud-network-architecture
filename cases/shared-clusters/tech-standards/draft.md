---
title: "Technology Standards: Compute Platforms and the Decision Method"
doc_type: "tech-standards"
subtitle: "Four questions in order, five platforms and a review trigger for every choice"
scope: "Compute for every workload of Quillmere Retail Group in its cloud accounts and its stores, from wave 3 of the data centre exit"
version: "1.2.0"
status: "Approved"
owner: "Design authority"
review_date: "2028-07-31"
language: "en"
date: "2027-07-13"
data:
  standards: "data/standards.yaml"
document_control:
  version: "1.2.0"
  status: "Approved"
  owner: "Design authority"
  reviewers:
    - "Platform team lead"
    - "Cloud and network architects of the four solutions"
    - "Store technology lead"
    - "Finance partner"
  approvers:
    - "Chief architect"
  history:
    - version: "1.0.0"
      date: "2026-07-07"
      author: "Platform team lead"
      changes: "The decision questions, the record of each choice and the approved platforms"
    - version: "1.1.0"
      date: "2026-08-25"
      author: "Platform team lead"
      changes: "Calibration on six representative workloads before wave 3"
    - version: "1.2.0"
      date: "2027-07-13"
      author: "Platform team lead"
      changes: "Results of wave 3; CMP-04 replaces CMP-05 after the December spot shortage; CMP-11 obsolete"
---

# Purpose and Scope {#sec-purpose_scope}

Wave 3 of the data centre exit moved 46 applications, among them customer-facing services and the data platform, between September 2026 and June 2027 [@sc-handbook-5-6] [@sc-assumptions]. Each needed a compute choice. These standards give every team the same four questions in the same order, a short list of platforms the retailer runs well, and a record that lets a later team revisit the choice [@sc-handbook-5-5].

They apply to every new workload and to every workload that moves. The design authority adopted them in year 1, and they set the enterprise's default: containers, on serverless containers or the shared Kubernetes platform, unless an earlier question says otherwise [@sc-handbook-5-5].

<!-- standards -->

# Standards Lifecycle {#sec-lifecycle}

Entries are proposed by the platform team or a solution architect, tried on at least one workload and approved by the design authority. An entry replaced by another stays in the catalogue as obsolete, with the reason, so that the next reader knows what was tried.

<!-- standards-summary -->

# Standards Catalogue {#sec-catalog}

<!-- standards-catalog -->

## The four questions {#sec-questions}

| Order | Question | If yes |
| :--- | :--- | :--- |
| 1 | Does the workload need a full operating system, server licences or special hardware? | Virtual machines, dedicated hosts or accelerators (CMP-03) |
| 2 | Does it run code the retailer did not write or review? | Sandboxed container runtime (CMP-07) |
| 3 | Is it triggered by events and short? | Functions (CMP-09) |
| 4 | Does it need Kubernetes features, such as operators or custom scheduling? | Shared Kubernetes platform (CMP-06) |
| — | None of these | Serverless containers (CMP-08) |

: The decision questions in order [@sc-handbook-5-5] {#tbl-questions}

Most workloads answer no to the first three questions, and the method sends them to containers [@sc-handbook-5-5]. The record of each choice names the answers, the option and the **review trigger**: the load, cost or change at which another option would win [@sc-handbook-5-5].

## Calibration on six workloads {#sec-calibration}

Before wave 3, the architects ran six representative workloads through the method. Each owner answered the questions; the architects estimated costs at expected load and wrote the trigger [@sc-handbook-5-6].

| Workload | Key needs | Choice | Review trigger |
| :--- | :--- | :--- | :--- |
| Product catalogue API | Variable load, short requests | Serverless containers | Above 40 requests per second sustained |
| Order services | Steady load, Kubernetes operators for messaging | Managed Kubernetes platform | Platform change |
| Image resizing | Triggered by uploads, seconds per file | Functions | Above 2 million images a month |
| Merchandising database | Core-based licence | Dedicated hosts with own licences | Licence renewal |
| Nightly analytics jobs | Interruptible, heavy | Spot virtual machines with checkpoints | Spot interruptions above 10 % |
| Supplier portal plugin runner | Supplier-provided scripts | Sandboxed container runtime | Any change of supplier access |

: The six calibration workloads [@sc-handbook-5-6] {#tbl-calibration}

The six choices used five of the approved platforms, counting the sandboxed runtime as its own catalogue entry (CMP-07) although it is a runtime class of the managed Kubernetes platform: virtual machines twice, once on dedicated hosts and once on spot capacity, the managed Kubernetes platform, its sandboxed runtime, serverless containers and functions [@sc-handbook-5-6]. The supplier portal's plugin runner received the sandboxed runtime because suppliers upload their own scripts; it is the second question, not the first, that decided it [@sc-handbook-5-6].

## Results of wave 3 {#sec-results}

| Result | Value |
| :--- | :--- |
| Time per workload once teams knew the method | About 30 minutes [@sc-handbook-5-6] |
| Applications that followed the default answer | 44 of 46; two exceptions approved with review dates [@sc-handbook-5-6] |
| Components on virtual machines for licence reasons | Three, the merchandising database cluster among them [@sc-handbook-5-1] |
| Components on the managed Kubernetes platform | 12 [@sc-handbook-5-2] |
| Small web services on serverless containers | 9, at about a third of the cost of cluster capacity at their load [@sc-handbook-5-2] |

: Results of wave 3 {#tbl-results}

In December 2026 spot capacity in the region became scarce. The nightly analytics jobs were interrupted again and again, and the replenishment reports arrived three hours late on two mornings [@sc-handbook-5-6]. The jobs had checkpoints, so no work was lost, but nothing started them elsewhere when the deadline came near. CMP-04 adds an on-demand fallback that starts when a job risks missing its 06:00 deadline [@sc-handbook-5-6].

# Phase-Out and Replacement {#sec-transitions}

<!-- standards-transitions -->

A team's own container service or cluster (CMP-11) is no longer approved: three container services would mean security controls, cost reports and on-call rotas built three times [@sc-handbook-5-5]. Teams that had started one in 2026 moved to the shared platform during wave 3 [@sc-assumptions].

# Exemptions {#sec-exemptions}

An exemption is an exception approved by the design authority with a review date (CMP-12). Wave 3 had two. Each names the question it fails, the reason and the date on which the choice is revisited [@sc-handbook-5-6].

# Governance and Review {#sec-governance}

The design authority owns the method and the catalogue; the platform team owns the platforms and proposes changes. The catalogue is reviewed each July, before the next wave's planning. A platform that serves few workloads is a candidate for retirement at each review: five platforms run well, fifteen run badly [@sc-handbook-5-5].
