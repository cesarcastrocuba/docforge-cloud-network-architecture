---
title: "Continuity Plan: The Order Platform"
doc_type: bcdr
subtitle: "Zone, region, corruption and attack: objectives, topologies and what the tests showed"
organisation: "Quillmere Retail Group"
version: "1.2.0"
status: Approved
owner: "Cloud and network architect, order platform"
review_date: "2029-06-30"
language: en
date: "2028-10-10"
diagram_style: classic
data:
  services: "data/services.csv"
document_control:
  version: "1.2.0"
  status: "Approved"
  owner: "Cloud and network architect, order platform"
  reviewers:
    - "Platform team lead"
    - "Security architecture"
    - "Operational resilience lead"
    - "Payment team lead"
  approvers:
    - "Head of digital commerce"
  history:
    - version: "1.0.0"
      date: "2026-10-22"
      author: "Cloud and network architect, order platform"
      changes: "Before go-live: objectives per failure class, warm standby, monthly restore tests"
    - version: "1.1.0"
      date: "2027-07-30"
      author: "Cloud and network architect, order platform"
      changes: "After the zone incident of May 2027 and the first failover test: 22 traced dependencies, zone isolation game days, global entry, staged traffic shift"
    - version: "1.2.0"
      date: "2028-10-10"
      author: "Cloud and network architect, order platform"
      changes: "After the rebuild exercises of March and September 2028: the vault registry, the rebuild procedure, the tests of the year"
---

# Scope and Context {#sec-scope_and_context}

The order platform takes Quillmere Retail Group's online orders. Online ordering is an important business service with an impact tolerance of 4 hours; the platform is tier 1, with three zones in the primary EU region and recovery in the second EU region within four hours [@zrr-handbook-15-1]. This plan states what the platform must survive, how it is built to survive it and what the tests have shown. The enterprise's continuity plan for leaving the provider or losing its region sits above it; this plan is the order platform's part.

<!-- standards -->

| Failure class | Objective |
| :--- | :--- |
| Loss of a zone | No data loss and minutes of interruption |
| Database corruption or a failed database failover | RPO 5 minutes, RTO 1 hour |
| Loss of the primary region | RPO 5 minutes, RTO 4 hours |
| Destructive attack on the production organization | A working platform within 24 hours |

: Objectives per failure class [@zrr-handbook-16-1] {#tbl-objectives}

# Business Impact Analysis {#sec-business_impact_analysis}

The table gives each component's maximum tolerable period of disruption, its objectives, its strategy and its last test. Static content and catalogue reads can lose a day of data because they are rebuilt from the catalogue; checkout cannot lose more than the replication lag.

<!-- bcdr-bia -->

# Risk Assessment {#sec-risk_assessment}

| Threat | Likelihood | Main exposure | Treatment |
| :--- | :--- | :--- | :--- |
| Zone failure | Several times a year across the provider's regions | Resources that exist in one zone behind three-zone services | Dependency trace; one NAT gateway, cache replica and route per zone; game days [@zrr-handbook-15-6] |
| Regional failure | Rare | Decision time; database promotion; standby capacity | Warm standby, global entry, staged shift [@zrr-handbook-16-2] |
| Corruption by software or an operator | Yearly | Bad writes replicated to every copy | Point-in-time restore; monthly restore test |
| Destructive attack | Rare, severe | Replicas and backups in production can't be trusted | Vault in a separate organization; rebuild yearly [@zrr-handbook-16-3] |

: Threats and treatments {#tbl-risks}

The checkout path's serial availability estimate was about 99.83 %, below its 99.9 % target. A second payment route and catalogue reads from cache raised the estimate above the target [@zrr-handbook-15-5].

# Continuity Strategies {#sec-continuity_strategies}

**Zone.** Services run active-active in three zones, sized so two zones carry the December peak; the database runs active-standby across zones with failover in two to four minutes [@zrr-handbook-15-2]. Since July 2027 each zone has its own NAT gateway and route, the session cache has replicas in all three zones, and the batch scheduler is a managed service [@zrr-handbook-15-6].

**Region.** Checkout and its database use warm standby, with a standby cluster a third of the primary's size; static content and catalogue reads run active-active through the CDN and the global balancer [@zrr-handbook-16-2]. The database replicates asynchronously to the second region with lag below 20 seconds; images replicate by storage rules; the search index is rebuilt from the catalogue in the recovery region [@zrr-handbook-16-4].

**Attack.** The vault runs in a separate cloud organization with immutable copies kept for 35 days; production credentials have no rights in it [@zrr-handbook-16-3]. It holds the infrastructure code, signed copies of every released image and base image, weekly, immutable database and image storage copies, a key store with separate administrators, a recovery identity tenant with break-glass accounts, and the pipeline definitions [@zrr-handbook-16-6].

```diagram
type: deployment
id: fig-topologies
title: "Where the order platform recovers from each failure"
alt: "In the primary region the order services run in three zones with the database and its standby. The second EU region holds the standby cluster and the database replica, used after a regional failure. The vault, in a separate organization, holds code, signed images, immutable data copies, keys and the recovery identity, used to build clean accounts after an attack."
relation_labels: technology
elements:
  - {id: svc, kind: container, label: "Order services", technology: "Three zones", description: "Two zones carry the peak", at: [0, 0]}
  - {id: db, kind: database, label: "Order database", technology: "Standby in other zone", description: "Failover 2 to 4 min", at: [1, 0]}
  - {id: standby, kind: container, label: "Standby cluster", technology: "A third of primary", description: "Scaled before traffic", at: [0, 1]}
  - {id: replica, kind: database, label: "Replica", technology: "Asynchronous", description: "Lag below 20 s", at: [1, 1]}
  - {id: copies, kind: database, label: "Vault copies", technology: "Immutable, 35 days", description: "Code, images, data, keys", at: [0, 2]}
  - {id: clean, kind: container, label: "Clean accounts", technology: "Built from the vault", description: "Rebuild after attack", at: [1, 2]}
nodes:
  - {id: r1, label: "Primary EU region", technology: "Production organization", contains: [svc, db]}
  - {id: r2, label: "Second EU region", technology: "Production organization", contains: [standby, replica]}
  - {id: vault, label: "Recovery vault", technology: "Separate organization", contains: [copies, clean]}
relations:
  - {from: db, to: replica, label: "Replicates", technology: "Asynchronous"}
  - {from: svc, to: copies, label: "Signed images", technology: "Weekly copy"}
  - {from: copies, to: clean, label: "Rebuild", technology: "Pipelines"}
```

# Recovery Procedures {#sec-recovery_procedures}

**Zone.** No procedure: the balancer's health checks and each zone's own routes keep the other zones working. The on-call engineer confirms that no zonal resource is left by checking the zone dashboard.

**Region.** The incident commander decides; the replica is promoted; the standby cluster is scaled to full size; checkout weights move at the global balancer in three steps, 10, 50 and 100 %, with checks between them; static pages and catalogue reads have already moved on their own [@zrr-handbook-16-2]. The August 2027 test took 1 hour 50 minutes from the decision [@zrr-handbook-16-5].

**Corruption.** The database is restored to a point before the corruption in a new instance, checked by the application, then promoted; at most 5 minutes of orders are found again from the payment provider and the channels.

**Attack.** Clean accounts, networks and clusters are built from the infrastructure code in the vault; images come only from the vault registry, by the per-environment registry setting; data from the immutable copies; secrets from the vault's key store; people sign in through the recovery identity tenant. Nothing is pulled from production. Store and warehouse bridges keep stores selling and warehouses shipping while the platform is rebuilt [@zrr-handbook-16-6].

# Roles and Communication {#sec-roles_and_communication}

| Role | During a regional failover or a rebuild |
| :--- | :--- |
| Incident commander | Decides the failover or the rebuild; owns the clock |
| Cloud and network architect | Runs the runbook; confirms each step |
| Platform team on call | Scales clusters; moves weights |
| Data architect on call | Promotes or restores the database; reconciles the last orders |
| Security architecture | Leads a rebuild; declares the clean environment |
| Head of digital commerce | Informs customers and the business |

: Roles {#tbl-roles}

# Exercising and Testing {#sec-exercising_and_testing}

Restores are tested monthly, failover twice a year and the rebuild yearly [@zrr-handbook-16-6]. Zone isolation game days run each quarter in staging and twice a year in production, outside peak season [@zrr-handbook-15-4].

| Test | Date | Result |
| :--- | :--- | :--- |
| First regional failover | February 2027 | 5 hours 40 minutes: three manual steps and an expired certificate [@zrr-handbook-16-5] |
| Zone incident, not a test | May 2027 | Card payments failed for 38 minutes: NAT gateway in one zone [@zrr-handbook-15-6] |
| Regional failover | August 2027 | 1 hour 50 minutes from the decision [@zrr-handbook-16-5] |
| First zone isolation game day | October 2027 | Found one more zonal resource, a log forwarder [@zrr-handbook-15-6] |
| Regional failover | March 2028 | Within tolerance; the standby scaled before traffic moved [@zrr-assumptions] |
| First rebuild from the vault | March 2028 | 34 hours [@zrr-handbook-16-6] |
| Zone incident, not a test | June 2028 | No customer impact [@zrr-handbook-15-6] [@zrr-assumptions] |
| Second rebuild from the vault | September 2028 | 22 hours [@zrr-handbook-16-6] |
| Regional failover and production zone game day | 30 September 2028 | Within tolerance; no zonal resource found; the last test of every service in the table above [@zrr-assumptions] |

: Tests and real events {#tbl-tests}

For checkout, the order database and the partner APIs the recovery objective equals the impact tolerance, 4 hours. It is therefore measured from the start of the disruption, decision included, not from the decision; the August 2027 test used 1 hour 50 minutes after the decision, which leaves the decision about two hours [@zrr-handbook-16-1] [@zrr-handbook-16-5].

<!-- bcdr-tests -->

The rebuild meets the 24-hour objective, not the stores' two hours offline or online ordering's four hours; the bridges cover the gap [@zrr-handbook-16-6].

# Maintenance and Review {#sec-maintenance_and_review}

The plan is reviewed after every test and every incident, and each June before the peak season. The dependency trace from flows and configuration is repeated at each review; a dependency that is not in this plan is a finding [@zrr-handbook-15-3].
