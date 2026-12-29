---
title: "Incident Postmortem: Card Payments in a Zone Failure"
subtitle: "Three zones for the services, one zone for the way out"
doc_type: "postmortem"
incident_id: "ORD-2027-19"
service: "Card payments on the order platform"
severity: "sev1"
status: "final"
authors:
  - "Cloud and network architect, order platform"
  - "Platform team lead"
  - "Checkout team lead"
date: "2027-08-06"
started: "2027-05-18T14:07:00+02:00"
detected: "2027-05-18T14:07:00+02:00"
mitigated: "2027-05-18T14:45:00+02:00"
resolved: "2027-07-30T18:00:00+02:00"
language: "en"
diagram_style: classic
data:
  timeline: "data/timeline.csv"
  actions: "data/actions.csv"
document_control:
  version: "1.0.0"
  status: "Final"
  owner: "Cloud and network architect, order platform"
  reviewers:
    - "Payment team lead"
    - "Operational resilience lead"
    - "Head of cloud platform"
  approvers:
    - "Head of digital commerce"
---

# Summary {#sec-summary}

On Tuesday 18 May 2027 a zone of the primary region suffered a power problem for about two hours [@zrr-handbook-15-6] [@zrr-assumptions]. The order platform runs in three zones and was expected to carry on without impact. The services in zones B and C kept running, and the database failed over to its standby as designed. But all their calls to the payment provider went through a NAT gateway in zone A, which was down. **Card payments failed for 38 minutes**, until operators changed the routes by hand [@zrr-handbook-15-6]. The session cache, a single node in zone A, failed over empty and logged out customers who were shopping.

<!-- postmortem-metrics -->

Mitigation is recorded when card payments recovered; resolution when every zonal dependency found by the trace was fixed.

<!-- standards -->

This review names roles and never people.

# Impact {#sec-impact}

| Measure | Value |
| :--- | :--- |
| Card payments | Failed from 14:07 to 14:45; about 4,600 attempts, about 3,100 retried successfully the same day [@zrr-assumptions] |
| Sessions | About 9,000 shoppers logged out; baskets saved at checkout kept, live baskets lost [@zrr-assumptions] |
| Orders | No committed order lost; the database failover took about 3 minutes [@zrr-assumptions] |
| Impact tolerance | Online ordering stayed within its 4 hours; the availability target used most of the month's budget |

: Impact {#tbl-impact}

# Contributing Factors {#sec-contributing_factors}

| Dependency | Placement found | Finding |
| :--- | :--- | :--- |
| Payment provider egress | NAT gateway in zone A only | Single zone |
| Session cache | Managed cache, one node in zone A | Single zone |
| Batch scheduler | One virtual machine in zone B | Single zone, not in checkout path |
| Database | Standby in another zone | Redundant |
| Container registry | Regional service | Redundant |
| DNS resolvers | Resolvers in every zone | Redundant |

: The dependency trace of the checkout path [@zrr-handbook-15-6] {#tbl-trace}

The network design and the hand-drawn network diagram showed one NAT gateway per zone; the solution architecture document drew a single NAT gateway without zones, which nobody read as a single zone. The infrastructure code created one, in zone A, and pointed the route tables of all three zones at it [@zrr-assumptions]. The first design review had listed 14 dependencies of the platform; the trace after the incident, from flows and configuration, found 22, including the NAT gateways and the registry [@zrr-handbook-15-3].

```diagram
type: deployment
id: fig-egress
title: "Payment egress on 18 May 2027"
orientation: landscape
alt: "Checkout services run in zones A, B and C of the primary region. The route tables of all three zones send payment calls to a single NAT gateway in zone A, which goes down with the zone, so the services in zones B and C cannot reach the payment provider."
relation_labels: technology
elements:
  - {id: a, kind: container, label: "Checkout, zone A", technology: "Down", description: "Zone lost", at: [0, 0]}
  - {id: b, kind: container, label: "Checkout, zone B", technology: "Running", description: "Takes traffic", at: [0, 1]}
  - {id: c, kind: container, label: "Checkout, zone C", technology: "Running", description: "Takes traffic", at: [0, 2]}
  - {id: nat, kind: container, label: "NAT gateway", technology: "Zone A only", description: "Down", at: [1, 0]}
  - {id: pay, kind: system, external: true, label: "Payment provider", description: "Internet", at: [1, 3]}
nodes:
  - {id: region, label: "Primary EU region", technology: "Production spoke", contains: [a, b, c, nat]}
relations:
  - {from: b, to: nat, label: "Payment calls", technology: "Route table B"}
  - {from: c, to: nat, label: "Payment calls", technology: "Route table C"}
  - {from: nat, to: pay, label: "Egress", technology: "Internet"}
```

# Root Causes {#sec-root_causes}

**A single zone behind redundancy.** The services were spread over three zones; the path they all used to leave the network was not. Redundancy of the compute hid a single point in the network [@zrr-handbook-15-3].

**The documents described the intent, not the build.** The network design showed a NAT gateway per zone, and no document showed one zone. Nothing compared them with what the code created, and the zone test in staging removed nodes and endpoints, not gateways [@zrr-assumptions].

**A dependency list from memory.** The design review listed what the architects knew. A trace of flows and configuration is what found the eight others [@zrr-handbook-15-3].

# Trigger {#sec-trigger}

The provider's power problem in zone A at 14:05 [@zrr-assumptions].

# Resolution {#sec-resolution}

Operators created a NAT gateway in zone B and changed the routes of zones B and C by hand at 14:45 [@zrr-handbook-15-6] [@zrr-assumptions]. By 30 July each zone had its own NAT gateway and route, the cache had replicas in all three zones and the batch scheduler had moved to a managed service [@zrr-handbook-15-6].

# Detection {#sec-detection}

The payment error alert fired at 14:07. Finding the cause took 24 minutes: the payment provider reported no fault, and the flow logs had to be read to see that every call left through one gateway [@zrr-assumptions].

# Action Items {#sec-action_items}

<!-- postmortem-actions -->

# Lessons Learned {#sec-lessons_learned}

## What went well {#sec-went_well}

- The balancer removed zone A in a minute, and the services in B and C carried the traffic.
- The database failed over in about 3 minutes and lost no committed order.
- Flow logs answered the question once someone read them.

## What went wrong {#sec-went_wrong}

- Payment egress and the session cache sat in one zone, against the network design.
- The zone test did not remove the resources that failed.
- Routes were changed by hand under pressure.

## Where we got lucky {#sec-got_lucky}

- It was a Tuesday afternoon in May, not the December peak.
- The batch scheduler's only virtual machine ran in zone B, not zone A; nightly replenishment would otherwise have stopped too.

# Timeline {#sec-timeline}

<!-- postmortem-timeline -->

# Supporting Information {#sec-supporting_information}

- *Continuity Plan: The Order Platform*, version 1.1 written after this incident.
- *Low-Level Design: The Order Platform Network in Two EU Regions* (network case): the NAT gateway per zone that the design intended.
- The dependency trace of 22 items is kept with the design.
