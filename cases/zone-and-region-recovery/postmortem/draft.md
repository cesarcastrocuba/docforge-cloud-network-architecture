# Incident Postmortem: Card Payments in a Zone Failure

*Three zones for the services, one zone for the way out*

2027-08-06
<a id="sec-summary"></a>

# Summary

On Tuesday 18 May 2027 a zone of the primary region suffered a power problem for about two hours [1] [2]. The order platform runs in three zones and was expected to carry on without impact. The services in zones B and C kept running, and the database failed over to its standby as designed. But all their calls to the payment provider went through a NAT gateway in zone A, which was down. **Card payments failed for 38 minutes**, until operators changed the routes by hand [1]. The session cache, a single node in zone A, failed over empty and logged out customers who were shopping.

<a id="tbl-postmortem-metrics"></a>**Table 1.** Incident metrics

| Metric | Interval | Duration |
| :--- | :--- | ---: |
| Time to detect | Started → Detected | 0m |
| Time to mitigate | Detected → Mitigated | 38m |
| Time to resolve | Mitigated → Resolved | 73d 3h 15m |
| Total duration | Started → Resolved | 73d 3h 53m |
| Impact duration | Started → Mitigated | 38m |

Mitigation is recorded when card payments recovered; resolution when every zonal dependency found by the trace was fixed.

This document follows [Google SRE book, chapter 15 and appendix D](https://sre.google/sre-book/postmortem-culture/) and [The Site Reliability Workbook, chapter 10](https://sre.google/workbook/postmortem-culture/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

This review names roles and never people.

<a id="sec-impact"></a>

# Impact

<a id="tbl-impact"></a>**Table 2.** Impact

| Measure | Value |
| :--- | :--- |
| Card payments | Failed from 14:07 to 14:45; about 4,600 attempts, about 3,100 retried successfully the same day [2] |
| Sessions | About 9,000 shoppers logged out; baskets saved at checkout kept, live baskets lost [2] |
| Orders | No committed order lost; the database failover took about 3 minutes [2] |
| Impact tolerance | Online ordering stayed within its 4 hours; the availability target used most of the month's budget |

<a id="sec-contributing_factors"></a>

# Contributing Factors

<a id="tbl-trace"></a>**Table 3.** The dependency trace of the checkout path [1]

| Dependency | Placement found | Finding |
| :--- | :--- | :--- |
| Payment provider egress | NAT gateway in zone A only | Single zone |
| Session cache | Managed cache, one node in zone A | Single zone |
| Batch scheduler | One virtual machine in zone B | Single zone, not in checkout path |
| Database | Standby in another zone | Redundant |
| Container registry | Regional service | Redundant |
| DNS resolvers | Resolvers in every zone | Redundant |

The network design and the hand-drawn network diagram showed one NAT gateway per zone; the solution architecture document drew a single NAT gateway without zones, which nobody read as a single zone. The infrastructure code created one, in zone A, and pointed the route tables of all three zones at it [2]. The first design review had listed 14 dependencies of the platform; the trace after the incident, from flows and configuration, found 22, including the NAT gateways and the registry [3].

<a id="fig-egress"></a>

![Checkout services run in zones A, B and C of the primary region. The route tables of all three zones send payment calls to a single NAT gateway in zone A, which goes down with the zone, so the services in zones B and C cannot reach the payment provider.](draft_files/diagram-1.svg)

Figure 1. Deployment diagram: Payment egress on 18 May 2027

<a id="sec-root_causes"></a>

# Root Causes

**A single zone behind redundancy.** The services were spread over three zones; the path they all used to leave the network was not. Redundancy of the compute hid a single point in the network [3].

**The documents described the intent, not the build.** The network design showed a NAT gateway per zone, and no document showed one zone. Nothing compared them with what the code created, and the zone test in staging removed nodes and endpoints, not gateways [2].

**A dependency list from memory.** The design review listed what the architects knew. A trace of flows and configuration is what found the eight others [3].

<a id="sec-trigger"></a>

# Trigger

The provider's power problem in zone A at 14:05 [2].

<a id="sec-resolution"></a>

# Resolution

Operators created a NAT gateway in zone B and changed the routes of zones B and C by hand at 14:45 [1] [2]. By 30 July each zone had its own NAT gateway and route, the cache had replicas in all three zones and the batch scheduler had moved to a managed service [1].

<a id="sec-detection"></a>

# Detection

The payment error alert fired at 14:07. Finding the cause took 24 minutes: the payment provider reported no fault, and the flow logs had to be read to see that every call left through one gateway [2].

<a id="sec-action_items"></a>

# Action Items

<a id="tbl-postmortem-actions"></a>**Table 4.** Action items

| ID and action | Priority and type |
| :--- | :--- |
| ZN-01 · One NAT gateway and one route table per zone, each zone routing to its own; verified by removing one zone's gateway in staging | P0 · Prevent |
| ZN-02 · Session cache with replicas in all three zones; verified by stopping the primary node in staging with live sessions | P0 · Prevent |
| ZN-03 · Batch scheduler moved from one virtual machine in zone B to the managed scheduling service | P1 · Prevent |
| ZN-04 · Dependency trace of the checkout path from flow logs and configuration, kept with the design and repeated yearly; 22 dependencies at the first trace | P1 · Process |
| ZN-05 · Zone isolation game day each quarter in staging that removes network paths and managed service nodes, and twice a year in production outside peak | P1 · Detect |
| ZN-06 · Fitness function: every NAT gateway, cache, endpoint backend and scheduler of a tier 1 service spread over three zones | P1 · Prevent |

<a id="tbl-postmortem-action-owners"></a>**Table 5.** Action ownership

| ID | Owner | Due | Status | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| ZN-01 | Platform team lead | 2027-07-30 | Done | PLT-488 |
| ZN-02 | Checkout team lead | 2027-07-30 | Done | CHK-231 |
| ZN-03 | Order team | 2027-07-30 | Done | ORD-302 |
| ZN-04 | Cloud and network architect | 2027-06-30 | Done | ARC-117 |
| ZN-05 | Cloud and network architect | 2027-10-15 | Open | ARC-121 |
| ZN-06 | Platform team lead | 2027-09-30 | Open | PLT-496 |

<a id="sec-lessons_learned"></a>

# Lessons Learned

<a id="sec-went_well"></a>

## What went well

- The balancer removed zone A in a minute, and the services in B and C carried the traffic.
- The database failed over in about 3 minutes and lost no committed order.
- Flow logs answered the question once someone read them.

<a id="sec-went_wrong"></a>

## What went wrong

- Payment egress and the session cache sat in one zone, against the network design.
- The zone test did not remove the resources that failed.
- Routes were changed by hand under pressure.

<a id="sec-got_lucky"></a>

## Where we got lucky

- It was a Tuesday afternoon in May, not the December peak.
- The batch scheduler's only virtual machine ran in zone B, not zone A; nightly replenishment would otherwise have stopped too.

<a id="sec-timeline"></a>

# Timeline

<a id="tbl-postmortem-timeline"></a>**Table 6.** Incident timeline

| Offset and time | Event | Source |
| :--- | :--- | :--- |
| -0:02 14:05+02:00 | Power problem in zone A of the primary region; nodes and managed service nodes in zone A stop answering | Provider status page |
| -0:01 14:06+02:00 | The regional balancer removes zone A's backends; services in zones B and C take the traffic | Balancer metrics |
| +0:00 14:07+02:00 | Payment calls from zones B and C start timing out; card payment errors pass 50 % | Alerting |
| +0:01 14:08+02:00 | The session cache's single node in zone A is lost; the cache fails over empty and shoppers are logged out | Cache events |
| +0:01 14:08+02:00 | The order database fails over from zone A to its standby in zone B in about 3 minutes as designed | Database events |
| +0:05 14:12+02:00 | On-call platform engineer and checkout on-call join; the payment provider reports no fault on its side | Incident channel |
| +0:24 14:31+02:00 | Flow logs show every payment call leaving through the NAT gateway in zone A; all three route tables point to it | Incident channel |
| +0:38 14:45+02:00 | Operators create a NAT gateway in zone B and change the routes by hand; card payments recover | Change record |
| +1:58 16:05+02:00 | Zone A recovers; nodes rejoin; routes left on the zone B gateway | Provider status page |
| +1755:53 2027-07-30 18:00+02:00 | A NAT gateway and route per zone; cache replicas in three zones; batch scheduler on the managed service | Change record |

<a id="sec-supporting_information"></a>

# Supporting Information

- *Continuity Plan: The Order Platform*, version 1.1 written after this incident.
- *Low-Level Design: The Order Platform Network in Two EU Regions* (network case): the NAT gateway per zone that the design intended.
- The dependency trace of 22 items is kept with the design.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 15.6: Worked Example — Finding the Single Zone in a Multi-Zone Design*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch15-availability-and-multi-zone.qmd
2. DocForge cloud and network architecture examples (2026). *Finding the single zone in a multi-zone design, and rebuilding the order platform from the vault: illustrative assumptions (cases/zone-and-region-recovery/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 15.3: Hidden Dependencies*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch15-availability-and-multi-zone.qmd
