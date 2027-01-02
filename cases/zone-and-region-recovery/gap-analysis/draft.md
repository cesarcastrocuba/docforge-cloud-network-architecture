# Gap Analysis: Rebuilding the Order Platform from the Vault

*What the first rebuild exercise needed against what the vault held*

2028-03-31
<a id="sec-purpose_scope"></a>

# Purpose and Scope

In year 3 the security team ran a rebuild exercise for the order platform. The scenario assumed that an attacker held administrator rights in the production organization, so replicas and production backups could not be trusted. The objective was a working order platform within 24 hours, built only from the vault [1]. The first exercise, on 7 and 8 March 2028, took **34 hours** [1] [2].

This analysis compares what the rebuild needed with what the vault held, names each gap and the work that closes it before the second exercise in September.

This document follows The TOGAF Standard, 10th Edition: ADM Techniques, Gap Analysis (The Open Group, 2022) and [TOGAF 9.2, chapter 23 Gap Analysis (The Open Group, 2018)](https://pubs.opengroup.org/architecture/togaf9-doc/arch/chap23.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="tbl-needs"></a>**Table 1.** What the rebuild needs and where it must come from [1]

| Need | Source in the exercise |
| :--- | :--- |
| Landing zone, networks, clusters | Infrastructure code copied to the vault |
| Container images | Vault registry with signed copies |
| Application data | Immutable database copies and image storage copies |
| Secrets and keys | Vault key store with separate administrators |
| Identity | Recovery identity tenant with break-glass accounts |
| Pipelines | Pipeline definitions from the vault, runners in the clean accounts |

<a id="sec-baseline"></a>

# Baseline Architecture

At the first exercise the vault held the infrastructure code, the immutable database and image storage copies, and its own key store [3] [1]. The infrastructure code was in the vault, but the cluster manifests pointed to the production container registry, which the scenario made unusable [1]. The team rebuilt 41 images from source in the clean environment, which took nine hours; two base images needed a build tool that was itself only in production [1].

<a id="tbl-phases"></a>**Table 2.** The 34 hours by phase [2]

| Phase | First exercise |
| :--- | :--- |
| Clean accounts, networks and identity | 6 hours, of which 2 lost to an expired break-glass hardware key |
| Clusters and pipelines | 7 hours, with runners waiting for a package mirror in production |
| Images | 13 hours: 9 to rebuild 41 images, 4 to find and copy the build tool |
| Data restore and checks | 6 hours |
| Traffic and acceptance | 2 hours |

<a id="sec-target"></a>

# Target Architecture

A rebuild that pulls nothing from production: every image, base image and build tool signed in the vault; manifests that take their registry from the environment; runners that use a package mirror in the vault; names restored before the clusters; break-glass accounts known to work. The objective stays 24 hours [4].

<a id="sec-gap_matrix"></a>

# Gap Matrices

<a id="tbl-gap-summary"></a>**Table 3.** Gap summary by architecture domain

| Architecture domain | Included | Eliminated | New | Gaps |
| :--- | ---: | ---: | ---: | ---: |
| Business | 1 | 0 | 0 | 0 |
| Data | 1 | 0 | 2 | 2 |
| Application | 0 | 1 | 0 | 1 |
| Technology | 2 | 1 | 3 | 4 |
| **Total** | **4** | **2** | **5** | **7** |

<a id="tbl-gap-matrix-business"></a>**Table 4.** Gap matrix: Business Architecture

| Baseline ↓ / Target → | Store and warehouse bridges during a rebuild | Eliminated |
| :--- | :--- | :--- |
| **Store and warehouse bridges during a rebuild** | Included |   |
| **New** |   |   |

<a id="tbl-gap-matrix-data"></a>**Table 5.** Gap matrix: Data Architecture

| Baseline ↓ / Target → | Immutable database and image storage copies in the vault | Private DNS zones exported daily to the vault | Rebuild runbook timed by phase | Eliminated |
| :--- | :--- | :--- | :--- | :--- |
| **Immutable database and image storage copies in the vault** | Included |   |   |   |
| **New** |   | Develop | Develop |   |

<a id="tbl-gap-matrix-application"></a>**Table 6.** Gap matrix: Application Architecture

| Baseline ↓ / Target → | Eliminated |
| :--- | :--- |
| **Cluster manifests that name the production container registry** | Correctly eliminated |
| **New** |   |

<a id="tbl-gap-matrix-technology"></a>**Table 7.** Gap matrix: Technology Architecture

| Baseline ↓ / Target → | Infrastructure code for landing zone; networks and clusters in the vault | Vault key store with separate administrators | Vault registry with signed copies of every released image | Signed copies of base images and build tools in the vault | Recovery identity tenant with tested break-glass accounts | Eliminated |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Infrastructure code for landing zone; networks and clusters in the vault** | Included |   |   |   |   |   |
| **Vault key store with separate administrators** |   | Included |   |   |   |   |
| **Pipeline runners that fetch packages from a mirror in production** |   |   |   |   |   | Correctly eliminated |
| **New** |   |   | Develop | Develop | Develop |   |

<a id="sec-consolidated"></a>

# Consolidated Gaps, Solutions and Dependencies

<a id="tbl-gap-consolidated"></a>**Table 8.** Consolidated gaps, solutions and dependencies

| No. | Architecture | Gap | Potential solutions | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Data | New: Private DNS zones exported daily to the vault (information) | Develop. Daily export of zones and records; rebuild imports them before the clusters (work package WP-02) | — |
| 2 | Data | New: Rebuild runbook timed by phase (measurement) | Develop. Runbook with the clock per phase and an owner per step; timings from each exercise (work package WP-03) | — |
| 3 | Application | Eliminated: Cluster manifests that name the production container registry (tools) | Correctly eliminated. Registry setting per environment in every manifest; the rebuild sets it to the vault registry (work package WP-01) | — |
| 4 | Technology | New: Vault registry with signed copies of every released image (tools) | Develop. Weekly signed copies of released images to the vault registry; admission of signed images only (work package WP-01) | Cluster manifests that name the production container registry |
| 5 | Technology | New: Signed copies of base images and build tools in the vault (tools) | Develop. Base images and the build tool they need copied weekly; a rebuild of every base image from the vault tested yearly (work package WP-01) | Vault registry with signed copies of every released image |
| 6 | Technology | Eliminated: Pipeline runners that fetch packages from a mirror in production (tools) | Correctly eliminated. Package mirror copy in the vault; runners in clean accounts configured to use it (work package WP-02) | — |
| 7 | Technology | New: Recovery identity tenant with tested break-glass accounts (process) | Develop. Quarterly test of every break-glass account and its hardware key (work package WP-03) | — |

<a id="tbl-work-packages"></a>**Table 9.** Work packages

| Work package | Content | Owner | Due |
| :--- | :--- | :--- | :--- |
| WP-01 Images from the vault | Registry setting per environment; weekly signed copies of released and base images and of the build tool | Platform team lead | 30 June 2028 |
| WP-02 Pipelines and names | Package mirror in the vault; daily DNS exports | Platform team lead | 31 July 2028 |
| WP-03 People and clock | Quarterly break-glass tests; rebuild runbook timed by phase | Security architecture | 30 June 2028 |

<a id="sec-impact"></a>

# Stakeholder Concerns and Impact

- **Security architecture.** Production clusters have admitted only signed images since year 2. Signed copies in the vault also let them admit images only from approved registries [5].
- **Service teams.** Manifests change once, for the registry setting; releases do not change.
- **Stores and warehouses.** The rebuild meets 24 hours, not the stores' two hours offline or online ordering's four; bridges cover the gap [1].

<a id="sec-next_steps"></a>

# Transition and Next Steps

The three work packages close before the second exercise, planned for 12 and 13 September 2028. Its result is recorded in the continuity plan.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 16.6: Worked Example — Rebuilding Accounts and Clusters after an Attack*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch16-disaster-recovery-and-multi-region.qmd
2. DocForge cloud and network architecture examples (2026). *Finding the single zone in a multi-zone design, and rebuilding the order platform from the vault: illustrative assumptions (cases/zone-and-region-recovery/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 16.3: Immutable Backups and Rebuilding after Ransomware*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch16-disaster-recovery-and-multi-region.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 16.1: Recovery Objectives in Design*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch16-disaster-recovery-and-multi-region.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 19.3: Private by Default*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch19-identity-access-and-security.qmd
