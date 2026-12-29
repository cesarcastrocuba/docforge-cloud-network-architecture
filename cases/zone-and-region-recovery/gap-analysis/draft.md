---
title: "Gap Analysis: Rebuilding the Order Platform from the Vault"
doc_type: "gap-analysis"
subtitle: "What the first rebuild exercise needed against what the vault held"
scope: "Everything the order platform needs to be built in clean accounts from the recovery vault alone: code, images, data, secrets, identity, pipelines and names"
baseline_date: "2028-03-08"
target_date: "2028-09-13"
version: "1.0.0"
status: "Approved"
owner: "Cloud and network architect, order platform"
language: "en"
date: "2028-03-31"
data:
  blocks: "data/blocks.csv"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Cloud and network architect, order platform"
  reviewers:
    - "Security architecture"
    - "Platform team lead"
    - "Data architect, order platform"
  approvers:
    - "Deputy chief information security officer"
---

# Purpose and Scope {#sec-purpose_scope}

In year 3 the security team ran a rebuild exercise for the order platform. The scenario assumed that an attacker held administrator rights in the production organization, so replicas and production backups could not be trusted. The objective was a working order platform within 24 hours, built only from the vault [@zrr-handbook-16-6]. The first exercise, on 7 and 8 March 2028, took **34 hours** [@zrr-handbook-16-6] [@zrr-assumptions].

This analysis compares what the rebuild needed with what the vault held, names each gap and the work that closes it before the second exercise in September.

<!-- standards -->

| Need | Source in the exercise |
| :--- | :--- |
| Landing zone, networks, clusters | Infrastructure code copied to the vault |
| Container images | Vault registry with signed copies |
| Application data | Immutable database copies and image storage copies |
| Secrets and keys | Vault key store with separate administrators |
| Identity | Recovery identity tenant with break-glass accounts |
| Pipelines | Pipeline definitions from the vault, runners in the clean accounts |

: What the rebuild needs and where it must come from [@zrr-handbook-16-6] {#tbl-needs}

# Baseline Architecture {#sec-baseline}

At the first exercise the vault held the infrastructure code, the immutable database and image storage copies, and its own key store [@zrr-handbook-16-3] [@zrr-handbook-16-6]. The infrastructure code was in the vault, but the cluster manifests pointed to the production container registry, which the scenario made unusable [@zrr-handbook-16-6]. The team rebuilt 41 images from source in the clean environment, which took nine hours; two base images needed a build tool that was itself only in production [@zrr-handbook-16-6].

| Phase | First exercise |
| :--- | :--- |
| Clean accounts, networks and identity | 6 hours, of which 2 lost to an expired break-glass hardware key |
| Clusters and pipelines | 7 hours, with runners waiting for a package mirror in production |
| Images | 13 hours: 9 to rebuild 41 images, 4 to find and copy the build tool |
| Data restore and checks | 6 hours |
| Traffic and acceptance | 2 hours |

: The 34 hours by phase [@zrr-assumptions] {#tbl-phases}

# Target Architecture {#sec-target}

A rebuild that pulls nothing from production: every image, base image and build tool signed in the vault; manifests that take their registry from the environment; runners that use a package mirror in the vault; names restored before the clusters; break-glass accounts known to work. The objective stays 24 hours [@zrr-handbook-16-1].

# Gap Matrices {#sec-gap_matrix}

<!-- gap-summary -->

<!-- gap-matrix -->

# Consolidated Gaps, Solutions and Dependencies {#sec-consolidated}

<!-- gap-consolidated -->

| Work package | Content | Owner | Due |
| :--- | :--- | :--- | :--- |
| WP-01 Images from the vault | Registry setting per environment; weekly signed copies of released and base images and of the build tool | Platform team lead | 30 June 2028 |
| WP-02 Pipelines and names | Package mirror in the vault; daily DNS exports | Platform team lead | 31 July 2028 |
| WP-03 People and clock | Quarterly break-glass tests; rebuild runbook timed by phase | Security architecture | 30 June 2028 |

: Work packages {#tbl-work-packages}

# Stakeholder Concerns and Impact {#sec-impact}

- **Security architecture.** Production clusters have admitted only signed images since year 2. Signed copies in the vault also let them admit images only from approved registries [@zrr-handbook-19-3].
- **Service teams.** Manifests change once, for the registry setting; releases do not change.
- **Stores and warehouses.** The rebuild meets 24 hours, not the stores' two hours offline or online ordering's four; bridges cover the gap [@zrr-handbook-16-6].

# Transition and Next Steps {#sec-next_steps}

The three work packages close before the second exercise, planned for 12 and 13 September 2028. Its result is recorded in the continuity plan.
