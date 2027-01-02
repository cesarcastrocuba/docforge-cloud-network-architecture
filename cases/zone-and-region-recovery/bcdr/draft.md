# Continuity Plan: The Order Platform

*Zone, region, corruption and attack: objectives, topologies and what the tests showed*

2028-10-10
<a id="sec-scope_and_context"></a>

# Scope and Context

The order platform takes Quillmere Retail Group's online orders. Online ordering is an important business service with an impact tolerance of 4 hours; the platform is tier 1, with three zones in the primary EU region and recovery in the second EU region within four hours [1]. This plan states what the platform must survive, how it is built to survive it and what the tests have shown. The enterprise's continuity plan for leaving the provider or losing its region sits above it; this plan is the order platform's part.

This document follows [ISO 22301:2019](https://www.iso.org/standard/75106.html) and [ISO/TS 22317:2021](https://www.iso.org/standard/79073.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="tbl-objectives"></a>**Table 1.** Objectives per failure class [2]

| Failure class | Objective |
| :--- | :--- |
| Loss of a zone | No data loss and minutes of interruption |
| Database corruption or a failed database failover | RPO 5 minutes, RTO 1 hour |
| Loss of the primary region | RPO 5 minutes, RTO 4 hours |
| Destructive attack on the production organization | A working platform within 24 hours |

<a id="sec-business_impact_analysis"></a>

# Business Impact Analysis

The table gives each component's maximum tolerable period of disruption, its objectives, its strategy and its last test. Static content and catalogue reads can lose a day of data because they are rebuilt from the catalogue; checkout cannot lose more than the replication lag.

<a id="tbl-bcdr-bia"></a>**Table 2.** Business impact analysis

| Service | Tier | MTPD | RTO | RPO | Strategy |
| :--- | :--- | ---: | ---: | ---: | :--- |
| Customer identity service | 0 | 4h | 1h | 5m | Multi-site |
| Global entry and edge delivery | 0 | 4h | 15m | 0m | Multi-site |
| Checkout and account services | Tier 1 | 4h | 4h | 5m | Warm standby |
| Order database | Tier 1 | 4h | 4h | 5m | Warm standby |
| Order notifications | Tier 1 | 24h | 4h | 15m | Warm standby |
| Order platform rebuilt from the vault | Tier 1 | 24h | 24h | 24h | Backup and restore |
| Partner and mobile APIs | Tier 1 | 4h | 4h | 5m | Warm standby |
| Product search | Tier 1 | 8h | 4h | 24h | Pilot light |
| Static content and catalogue reads | Tier 1 | 4h | 15m | 24h | Multi-site |

<a id="sec-risk_assessment"></a>

# Risk Assessment

<a id="tbl-risks"></a>**Table 3.** Threats and treatments

| Threat | Likelihood | Main exposure | Treatment |
| :--- | :--- | :--- | :--- |
| Zone failure | Several times a year across the provider's regions | Resources that exist in one zone behind three-zone services | Dependency trace; one NAT gateway, cache replica and route per zone; game days [3] |
| Regional failure | Rare | Decision time; database promotion; standby capacity | Warm standby, global entry, staged shift [4] |
| Corruption by software or an operator | Yearly | Bad writes replicated to every copy | Point-in-time restore; monthly restore test |
| Destructive attack | Rare, severe | Replicas and backups in production can't be trusted | Vault in a separate organization; rebuild yearly [5] |

The checkout path's serial availability estimate was about 99.83 %, below its 99.9 % target. A second payment route and catalogue reads from cache raised the estimate above the target [6].

<a id="sec-continuity_strategies"></a>

# Continuity Strategies

**Zone.** Services run active-active in three zones, sized so two zones carry the December peak; the database runs active-standby across zones with failover in two to four minutes [7]. Since July 2027 each zone has its own NAT gateway and route, the session cache has replicas in all three zones, and the batch scheduler is a managed service [3].

**Region.** Checkout and its database use warm standby, with a standby cluster a third of the primary's size; static content and catalogue reads run active-active through the CDN and the global balancer [4]. The database replicates asynchronously to the second region with lag below 20 seconds; images replicate by storage rules; the search index is rebuilt from the catalogue in the recovery region [8].

**Attack.** The vault runs in a separate cloud organization with immutable copies kept for 35 days; production credentials have no rights in it [5]. It holds the infrastructure code, signed copies of every released image and base image, weekly, immutable database and image storage copies, a key store with separate administrators, a recovery identity tenant with break-glass accounts, and the pipeline definitions [9].

<a id="fig-topologies"></a>

![In the primary region the order services run in three zones with the database and its standby. The second EU region holds the standby cluster and the database replica, used after a regional failure. The vault, in a separate organization, holds code, signed images, immutable data copies, keys and the recovery identity, used to build clean accounts after an attack.](draft_files/diagram-1.svg)

Figure 1. Deployment diagram: Where the order platform recovers from each failure

<a id="sec-recovery_procedures"></a>

# Recovery Procedures

**Zone.** No procedure: the balancer's health checks and each zone's own routes keep the other zones working. The on-call engineer confirms that no zonal resource is left by checking the zone dashboard.

**Region.** The incident commander decides; the replica is promoted; the standby cluster is scaled to full size; checkout weights move at the global balancer in three steps, 10, 50 and 100 %, with checks between them; static pages and catalogue reads have already moved on their own [4]. The August 2027 test took 1 hour 50 minutes from the decision [10].

**Corruption.** The database is restored to a point before the corruption in a new instance, checked by the application, then promoted; at most 5 minutes of orders are found again from the payment provider and the channels.

**Attack.** Clean accounts, networks and clusters are built from the infrastructure code in the vault; images come only from the vault registry, by the per-environment registry setting; data from the immutable copies; secrets from the vault's key store; people sign in through the recovery identity tenant. Nothing is pulled from production. Store and warehouse bridges keep stores selling and warehouses shipping while the platform is rebuilt [9].

<a id="sec-roles_and_communication"></a>

# Roles and Communication

<a id="tbl-roles"></a>**Table 4.** Roles

| Role | During a regional failover or a rebuild |
| :--- | :--- |
| Incident commander | Decides the failover or the rebuild; owns the clock |
| Cloud and network architect | Runs the runbook; confirms each step |
| Platform team on call | Scales clusters; moves weights |
| Data architect on call | Promotes or restores the database; reconciles the last orders |
| Security architecture | Leads a rebuild; declares the clean environment |
| Head of digital commerce | Informs customers and the business |

<a id="sec-exercising_and_testing"></a>

# Exercising and Testing

Restores are tested monthly, failover twice a year and the rebuild yearly [9]. Zone isolation game days run each quarter in staging and twice a year in production, outside peak season [11].

<a id="tbl-tests"></a>**Table 5.** Tests and real events

| Test | Date | Result |
| :--- | :--- | :--- |
| First regional failover | February 2027 | 5 hours 40 minutes: three manual steps and an expired certificate [10] |
| Zone incident, not a test | May 2027 | Card payments failed for 38 minutes: NAT gateway in one zone [3] |
| Regional failover | August 2027 | 1 hour 50 minutes from the decision [10] |
| First zone isolation game day | October 2027 | Found one more zonal resource, a log forwarder [3] |
| Regional failover | March 2028 | Within tolerance; the standby scaled before traffic moved [12] |
| First rebuild from the vault | March 2028 | 34 hours [9] |
| Zone incident, not a test | June 2028 | No customer impact [3] [12] |
| Second rebuild from the vault | September 2028 | 22 hours [9] |
| Regional failover and production zone game day | 30 September 2028 | Within tolerance; no zonal resource found; the last test of every service in the table above [12] |

For checkout, the order database and the partner APIs the recovery objective equals the impact tolerance, 4 hours. It is therefore measured from the start of the disruption, decision included, not from the decision; the August 2027 test used 1 hour 50 minutes after the decision, which leaves the decision about two hours [2] [10].

<a id="tbl-bcdr-tests"></a>**Table 6.** Continuity exercise record

| Service | Last test | Result |
| :--- | :--- | :--- |
| Customer identity service | 2028-09-30 | Pass |
| Global entry and edge delivery | 2028-09-30 | Pass |
| Checkout and account services | 2028-09-30 | Pass |
| Order database | 2028-09-30 | Pass |
| Order notifications | 2028-09-30 | Pass |
| Order platform rebuilt from the vault | 2028-09-13 | Pass |
| Partner and mobile APIs | 2028-09-30 | Pass |
| Product search | 2028-09-30 | Pass |
| Static content and catalogue reads | 2028-09-30 | Pass |

The rebuild meets the 24-hour objective, not the stores' two hours offline or online ordering's four hours; the bridges cover the gap [9].

<a id="sec-maintenance_and_review"></a>

# Maintenance and Review

The plan is reviewed after every test and every incident, and each June before the peak season. The dependency trace from flows and configuration is repeated at each review; a dependency that is not in this plan is a finding [13].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 15.1: Failure Domains*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch15-availability-and-multi-zone.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 16.1: Recovery Objectives in Design*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch16-disaster-recovery-and-multi-region.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 15.6: Worked Example — Finding the Single Zone in a Multi-Zone Design*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch15-availability-and-multi-zone.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 16.2: Recovery Topologies*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch16-disaster-recovery-and-multi-region.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 16.3: Immutable Backups and Rebuilding after Ransomware*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch16-disaster-recovery-and-multi-region.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 15.5: Availability Calculations*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch15-availability-and-multi-zone.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 15.2: Redundancy Patterns*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch15-availability-and-multi-zone.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 16.4: Data Replication across Regions*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch16-disaster-recovery-and-multi-region.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 16.6: Worked Example — Rebuilding Accounts and Clusters after an Attack*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch16-disaster-recovery-and-multi-region.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 16.5: Testing Recovery*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch16-disaster-recovery-and-multi-region.qmd
11. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 15.4: Health Checks and Self-Healing*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch15-availability-and-multi-zone.qmd
12. DocForge cloud and network architecture examples (2026). *Finding the single zone in a multi-zone design, and rebuilding the order platform from the vault: illustrative assumptions (cases/zone-and-region-recovery/assumptions.yaml)*.
13. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 15.3: Hidden Dependencies*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch15-availability-and-multi-zone.qmd
