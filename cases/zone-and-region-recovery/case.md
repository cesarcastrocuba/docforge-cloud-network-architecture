---
title: Finding the single zone in a multi-zone design, and rebuilding the order platform from the vault
summary: The order platform runs in three zones and recovers in a second region, yet a two-hour power problem in one zone stops card payments for 38 minutes, because payment egress used one NAT gateway; a year later the first rebuild from the vault after an assumed attack takes 34 hours, because the manifests still pointed at the production registry, and the second takes 22.
source:
  title: Cloud and Network Architecture Handbook
  url: https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch15-availability-and-multi-zone.qmd
  section: "15.3, 15.4, 15.5, 15.6, 16.1, 16.2, 16.3, 16.6"
---
# Finding the single zone in a multi-zone design, and rebuilding the order platform from the vault

This is the brief the order platform's cloud and network architect and the security team work from.
Facts marked *(handbook 15.6)* or similar come from the section of the *Cloud and Network Architecture
Handbook* named in brackets; figures marked *(assumed)* are illustrative and listed in
`assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group's order platform is tier 1: three zones in the primary EU region and recovery
in the second EU region within four hours *(handbook 15.1)*. It took over online orders in September and October 2026 *(handbook 1.6)*. Its first
regional failover test, in February 2027, took 5 hours 40 minutes; the test of August 2027 took 1 hour
50 minutes from the decision *(handbook 16.5; dates assumed)*. The retailer's recovery vault runs in a
separate cloud organization, with immutable copies kept for 35 days, and production credentials have
no rights in it *(handbook 16.3)*.

## 2. Business context and drivers

- **Four failure classes.** A zone failure must cost no data and minutes of interruption; database
  corruption RPO 5 minutes and RTO 1 hour; a regional failure 5 minutes and 4 hours; a destructive
  attack 24 hours *(handbook 16.1)*.
- **Redundancy that is only partly real.** The checkout path's serial availability estimate was about
  99.83 %, below its 99.9 % target, before a second payment route and catalogue from cache *(handbook
  15.5)*.
- **An attack assumed, not imagined.** The security team asks the platform to prove it can be built
  from the vault alone, with production presumed lost *(handbook 16.6)*.

## 3. Current state

| Area | Early 2027 |
| --- | --- |
| Zones | Services active-active in three zones, sized so two carry the December peak; database standby in another zone, failover 2 to 4 minutes *(handbook 15.2)* |
| Second region | Warm standby: a standby cluster a third of the primary's size and an asynchronous replica *(handbook 16.2)* |
| Dependencies | 14 listed in the first design review *(handbook 15.3)* |
| Zone tests | Monthly in staging, removing nodes and endpoints *(assumed; from the order platform design case)* |
| Vault | Separate organization, 35-day immutable copies *(handbook 16.3)* |

## 4. The problem

*Does the order platform really survive the loss of a zone, of the region and of the production
organization itself, and how is that shown before an incident shows otherwise?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Survive a zone | Customer impact of a zone failure | None beyond minutes *(handbook 16.1)* |
| Survive the region | Ordering back in the second region | Within 4 hours *(handbook 16.1)* |
| Survive an attack | Working order platform built only from the vault | Within 24 hours *(handbook 16.1, 16.6)* |
| Know the dependencies | Dependencies traced from flows and configuration | All of them, reviewed yearly *(handbook 15.3)* |

## 6. Scope

**In scope:** the order platform's continuity across the four failure classes, its dependencies, its
zone tests, regional failovers and rebuild exercises.

**Out of scope:** the enterprise's continuity plan and exit plans (the enterprise cloud strategy
cases), the vault's own design (the security architecture cases), the stores' offline design.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Cloud and network architect, order platform | A continuity design that holds | Authors the plan and the gap analysis (R) |
| Platform team lead | Clusters, registries, NAT and routes | Consulted; owns many fixes (R) |
| Security architecture | The vault and the rebuild exercise | Runs the exercise (A for the exercise) |
| Operational resilience lead | Evidence within tolerance | Consulted (C) |
| Head of digital commerce | Online ordering | Owns the business service (A) |
| Payment team lead | Card payments | Consulted (C) |

## 8. Requirements

1. A continuity plan for the order platform covering zone, region, corruption and attack.
2. Learn from the zone incident.
3. A gap analysis between what the rebuild needed and what the vault held.

## 9. Constraints

- Nothing may be pulled from production during a rebuild *(handbook 16.6)*.
- Bridges keep stores and warehouses running while central systems are rebuilt *(handbook 16.6)*.
- Production failover tests run outside the peak season *(handbook 15.4)*.

## 10. Assumptions and open questions

The calendar, the hours of the zone incident, the session and order counts, and the list of rebuild
gaps beyond the handbook's are illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the architects

1. A **continuity plan** for the order platform.
2. A **postmortem** of the zone incident.
3. A **gap analysis** of the rebuild from the vault.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Continuity plan | Requirement 1 |
| Postmortem | Requirement 2 |
| Gap analysis | Requirement 3 |

## Trade-offs accepted

- Warm standby with a smaller standby cluster, scaled on failover, instead of a second active region
  *(handbook 16.2)*.
- Store and warehouse bridges instead of a rebuild faster than the stores' two hours offline
  *(handbook 16.6)*.
- Search index rebuilt from the catalogue in the recovery region instead of replicated *(handbook
  16.4)*.

## What happened

- **Thirty-eight minutes.** In May 2027 a zone of the primary region had a power problem for about two
  hours. The services in the other zones kept running, but all their payment calls went through a NAT
  gateway in the failed zone; card payments failed until operators changed the routes by hand. The
  session cache also failed over and logged out shoppers *(handbook 15.6; date assumed)*.
- **Twenty-two dependencies.** The trace found 22 dependencies where the design review had listed 14
  *(handbook 15.3)*.
- **Thirty-four hours, then twenty-two.** The first rebuild exercise, in March 2028, took 34 hours;
  the second, in September 2028, built a working order platform in 22 hours *(handbook 16.6; dates
  assumed)*.

## Provenance

The facts come from Sections 15.1 to 15.6 and 16.1 to 16.6 of the *Cloud and Network Architecture
Handbook*.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Security architecture cases*: [Cyber recovery vault for important business services](https://cesarcastrocuba.github.io/docforge-security-architecture/site/cyber-recovery-vault/index.html)
- *Detection and response cases*: [Restoring click and collect from the recovery vault](https://cesarcastrocuba.github.io/docforge-detection-response/site/click-and-collect-vault/index.html)
- *Detection and response cases*: [Seventy-two hours of a ransomware crisis](https://cesarcastrocuba.github.io/docforge-detection-response/site/ransomware-72-hours/index.html)
- *Enterprise cloud strategy cases*: [An exit plan the auditors accepted, and a region outage on a Saturday](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/exit-region-outage/index.html)
- *Infrastructure engineering cases*: [A GitOps agent in every cluster, a test environment rebuilt in two hours, and a cluster restored into the other region](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/rebuild-and-restore/index.html)
