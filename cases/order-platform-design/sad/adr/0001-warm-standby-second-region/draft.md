# The Order Platform Recovers in the Second EU Region from a Warm Standby

2026-04-14
<a id="sec-context"></a>

# Context and Problem Statement

Online ordering is an important business service with an impact tolerance of 4 hours [1]. The order database must lose at most 5 minutes of data after a regional failure and come back within 1 hour after corruption or a failed database failover [2]. The infrastructure strategy gives the platform two EU regions of the primary provider [1].

The services run in three zones of the primary region, and the database has a standby in another zone, so a zone failure is covered [3]. What should the second region hold, so that the platform recovers from the loss of the primary region within its tolerance, at a cost the platform can carry all year?

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-drivers"></a>

# Decision Drivers

- Recovery within 4 hours of a regional failure, with at most 5 minutes of orders lost [2].
- A checkout below 800 ms at the 95th percentile: no step on the write path may wait for the second region [4].
- The cost of capacity that waits, paid every month, against the cost of an outage on a peak day [5].
- A topology the service teams can test twice a year without stopping releases [6].

<a id="sec-options"></a>

# Considered Options

- Backup and restore in the second region
- Warm standby: database replica and scaled-down services in the second region
- Active-active writes in both regions

<a id="sec-outcome"></a>

# Decision Outcome

Chosen option: "Warm standby: database replica and scaled-down services in the second region", because it is the cheapest topology that the spike showed can meet the 4-hour tolerance with room for the decision and the checks, and it keeps the write path in one region.

- **Database.** An asynchronous replica in the second region, fed over the peering between the transit hubs; the spike measured lag well below the 5-minute recovery point [7] [8].
- **Services.** The same manifests deployed to the production cluster of the second region. Warm standby allows that cluster to run at reduced size and scale up on failover [5]; in the first year it runs at full production size, until the first peak has shown what it needs [9].
- **Static content and catalogue reads.** Served through the edge provider, which can use the second region as an origin [9].
- **Traffic.** Public DNS records changed by the runbook to the second region's load balancer [10].

<a id="fig-standby"></a>

![Customers reach the edge provider, which sends traffic to the order services in the primary region. The services write orders to the primary database, which replicates asynchronously to the replica in the second region. Standby services in the second region, at full size in the first year, wait for a failover and would use the promoted replica.](draft_files/diagram-1.svg)

Figure 1. Deployment diagram: What the second region holds

<a id="sec-consequences"></a>

## Consequences

- Good, because no order waits for the second region; the write path stays inside one region.
- Good, because the services and data are already in the second region, so recovery is promotion, scaling and traffic, not a restore [5].
- Bad, because the standby cluster and the replica cost money every month, and most while the standby runs at full size in the first year [9].
- Bad, because up to the replication lag of orders can be lost, and they must be found again from the payment provider and the channels [8].
- Bad, because recovery depends on manual steps until the first full test shows which to automate [9].
- Neutral, because the managed services must exist in both regions; the message service was changed for that reason [11].

<a id="sec-confirmation"></a>

## Confirmation

- Replication lag is monitored, with an alert above 1 minute.
- A full regional failover test runs twice a year in production, outside peak; the first is planned for February 2027.
- Monthly restore tests of the database run in staging, owned by the solution team [12].

<a id="sec-pros-cons"></a>

# Pros and Cons of the Options

<a id="sec-option-backup"></a>

## Backup and restore in the second region

- Good, because it is the cheapest: storage only.
- Bad, because restoring a database of this size, rebuilding the cluster and moving traffic would not fit in 4 hours with a decision at the front [9].

<a id="sec-option-warm"></a>

## Warm standby

- Good, because it meets the tolerance at a fraction of the cost of a second active region.
- Bad, because the standby must be kept in step with the primary, release by release, and tested to stay real.

<a id="sec-option-active"></a>

## Active-active writes in both regions

- Good, because a regional failure would cost minutes, not hours.
- Bad, because orders would either wait for synchronous replication on every write or accept conflicts between regions, and both regions would run at full size all year [5].

<a id="sec-more"></a>

# More Information

Proposed on 9 April 2026 and accepted by the design authority on 14 April 2026. The recovery view of the architecture document shows the topology. The order database's own recovery design, its replica lag and the reconciliation of the last orders, belong to the data architecture of the order platform.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 1.6: Worked Example — The Infrastructure Design of the New Order Platform*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch01-cloud-and-network-architecture-foundations.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 16.1: Recovery Objectives in Design*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch16-disaster-recovery-and-multi-region.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 15.2: Redundancy Patterns*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch15-availability-and-multi-zone.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 2.3: Latency Budgets*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch02-infrastructure-requirements.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 16.2: Recovery Topologies*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch16-disaster-recovery-and-multi-region.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 16.5: Testing Recovery*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch16-disaster-recovery-and-multi-region.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 10.2: Hub and Spoke and Shared Network Services*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch10-virtual-and-data-centre-network-design.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 16.4: Data Replication across Regions*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch16-disaster-recovery-and-multi-region.qmd
9. DocForge cloud and network architecture examples (2026). *The infrastructure design of the new order platform, and a sign-in that lived in one region: illustrative assumptions (cases/order-platform-design/assumptions.yaml)*.
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 12.6: Worked Example — Shifting Checkout Traffic between Regions*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch12-load-balancing.qmd
11. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 3.2: Regions, Zones and Edge Locations*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch03-cloud-service-models-and-building-blocks.qmd
12. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 3.3: Managed Services and Shared Responsibility*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch03-cloud-service-models-and-building-blocks.qmd
