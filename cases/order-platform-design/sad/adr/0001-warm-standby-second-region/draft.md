---
title: "The Order Platform Recovers in the Second EU Region from a Warm Standby"
doc_type: "adr"
adr_id: 1
status: "accepted"
date: "2026-04-14"
decision_makers:
  - "Cloud and network architect, order platform"
  - "Design authority"
consulted:
  - "Data architect, order platform"
  - "Platform team lead"
  - "Head of digital commerce"
  - "Finance partner"
informed:
  - "Order platform service teams"
  - "Operational resilience lead"
tags:
  - "recovery"
  - "multi-region"
  - "order-platform"
language: "en"
diagram_style: classic
---

# Context and Problem Statement {#sec-context}

Online ordering is an important business service with an impact tolerance of 4 hours [@opd-handbook-1-6]. The order database must lose at most 5 minutes of data after a regional failure and come back within 1 hour after corruption or a failed database failover [@opd-handbook-16-1]. The infrastructure strategy gives the platform two EU regions of the primary provider [@opd-handbook-1-6].

The services run in three zones of the primary region, and the database has a standby in another zone, so a zone failure is covered [@opd-handbook-15-2]. What should the second region hold, so that the platform recovers from the loss of the primary region within its tolerance, at a cost the platform can carry all year?

<!-- standards -->

# Decision Drivers {#sec-drivers}

- Recovery within 4 hours of a regional failure, with at most 5 minutes of orders lost [@opd-handbook-16-1].
- A checkout below 800 ms at the 95th percentile: no step on the write path may wait for the second region [@opd-handbook-2-3].
- The cost of capacity that waits, paid every month, against the cost of an outage on a peak day [@opd-handbook-16-2].
- A topology the service teams can test twice a year without stopping releases [@opd-handbook-16-5].

# Considered Options {#sec-options}

- Backup and restore in the second region
- Warm standby: database replica and scaled-down services in the second region
- Active-active writes in both regions

# Decision Outcome {#sec-outcome}

Chosen option: "Warm standby: database replica and scaled-down services in the second region", because it is the cheapest topology that the spike showed can meet the 4-hour tolerance with room for the decision and the checks, and it keeps the write path in one region.

- **Database.** An asynchronous replica in the second region, fed over the peering between the transit hubs; the spike measured lag well below the 5-minute recovery point [@opd-handbook-10-2] [@opd-handbook-16-4].
- **Services.** The same manifests deployed to the production cluster of the second region. Warm standby allows that cluster to run at reduced size and scale up on failover [@opd-handbook-16-2]; in the first year it runs at full production size, until the first peak has shown what it needs [@opd-assumptions].
- **Static content and catalogue reads.** Served through the edge provider, which can use the second region as an origin [@opd-assumptions].
- **Traffic.** Public DNS records changed by the runbook to the second region's load balancer [@opd-handbook-12-6].

```diagram
type: deployment
id: fig-standby
title: "What the second region holds"
alt: "Customers reach the edge provider, which sends traffic to the order services in the primary region. The services write orders to the primary database, which replicates asynchronously to the replica in the second region. Standby services in the second region, at full size in the first year, wait for a failover and would use the promoted replica."
relation_labels: technology
elements:
  - {id: edge, kind: system, external: true, label: "Edge provider", description: "Delivery, web protection", at: [0, 0]}
  - {id: svc1, kind: container, label: "Order services", technology: "Three zones", description: "Full size", at: [0, 1]}
  - {id: db1, kind: database, label: "Order database", technology: "Managed PostgreSQL", description: "Standby in other zone", at: [0, 2]}
  - {id: svc2, kind: container, label: "Standby services", technology: "Same manifests", description: "Full size in year 1", at: [1, 1]}
  - {id: db2, kind: database, label: "Replica", technology: "Managed PostgreSQL", description: "Asynchronous", at: [1, 2]}
nodes:
  - {id: r1, label: "Primary EU region", technology: "Production account", contains: [svc1, db1]}
  - {id: r2, label: "Second EU region", technology: "Production account", contains: [svc2, db2]}
relations:
  - {from: edge, to: svc1, label: "Requests", technology: "HTTPS"}
  - {from: svc1, to: db1, label: "Writes", technology: "SQL"}
  - {from: db1, to: db2, label: "Replicates", technology: "Asynchronous"}
  - {from: svc2, to: db2, label: "After promotion", technology: "SQL"}
```

## Consequences {#sec-consequences}

- Good, because no order waits for the second region; the write path stays inside one region.
- Good, because the services and data are already in the second region, so recovery is promotion, scaling and traffic, not a restore [@opd-handbook-16-2].
- Bad, because the standby cluster and the replica cost money every month, and most while the standby runs at full size in the first year [@opd-assumptions].
- Bad, because up to the replication lag of orders can be lost, and they must be found again from the payment provider and the channels [@opd-handbook-16-4].
- Bad, because recovery depends on manual steps until the first full test shows which to automate [@opd-assumptions].
- Neutral, because the managed services must exist in both regions; the message service was changed for that reason [@opd-handbook-3-2].

## Confirmation {#sec-confirmation}

- Replication lag is monitored, with an alert above 1 minute.
- A full regional failover test runs twice a year in production, outside peak; the first is planned for February 2027.
- Monthly restore tests of the database run in staging, owned by the solution team [@opd-handbook-3-3].

# Pros and Cons of the Options {#sec-pros-cons}

## Backup and restore in the second region {#sec-option-backup}

- Good, because it is the cheapest: storage only.
- Bad, because restoring a database of this size, rebuilding the cluster and moving traffic would not fit in 4 hours with a decision at the front [@opd-assumptions].

## Warm standby {#sec-option-warm}

- Good, because it meets the tolerance at a fraction of the cost of a second active region.
- Bad, because the standby must be kept in step with the primary, release by release, and tested to stay real.

## Active-active writes in both regions {#sec-option-active}

- Good, because a regional failure would cost minutes, not hours.
- Bad, because orders would either wait for synchronous replication on every write or accept conflicts between regions, and both regions would run at full size all year [@opd-handbook-16-2].

# More Information {#sec-more}

Proposed on 9 April 2026 and accepted by the design authority on 14 April 2026. The recovery view of the architecture document shows the topology. The order database's own recovery design, its replica lag and the reconciliation of the last orders, belong to the data architecture of the order platform.
