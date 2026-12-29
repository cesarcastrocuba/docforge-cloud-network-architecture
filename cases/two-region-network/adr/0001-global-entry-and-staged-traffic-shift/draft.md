---
title: "A Global Anycast Entry in Front of Both Regions, and Checkout Moved in Steps after the Database"
doc_type: "adr"
adr_id: 1
status: "accepted"
date: "2027-03-09"
decision_makers:
  - "Cloud and network architect, order platform"
  - "Network team lead"
consulted:
  - "Platform team lead"
  - "Data architect, order platform"
  - "Checkout team lead"
  - "Partner integration lead"
informed:
  - "Design authority"
  - "Operational resilience lead"
tags:
  - "traffic"
  - "failover"
  - "load-balancing"
language: "en"
diagram_style: classic
---

# Context and Problem Statement {#sec-context}

The order platform's first regional failover test, on 13 February 2027, took 5 hours 40 minutes against a 4-hour tolerance [@trn-handbook-12-6] [@trn-assumptions]. Three manual steps and an expired certificate caused the delay [@trn-handbook-1-6]. One of the manual steps was a change of the public DNS records for the web shop and the APIs, which then waited for resolvers and clients to forget the old answer.

The standby cluster in the second region runs at full production size today, and the platform team means to shrink it to save cost; checkout writes to the database, so checkout traffic can move only after the replica in the second region is promoted [@trn-handbook-12-6]. How should traffic enter the platform, and how should each kind of traffic move between regions?

<!-- standards -->

# Decision Drivers {#sec-drivers}

- The 4-hour tolerance, which must hold the decision, the database promotion and the move of traffic [@trn-handbook-12-6].
- No dependence on DNS caches during a failover.
- Checkout writes must not reach the second region before its database accepts writes [@trn-handbook-12-6].
- Static pages and catalogue reads do not depend on the database's primary and can move at once.

# Considered Options {#sec-options}

- Keep the DNS change, with shorter record lifetimes
- A global anycast balancer in front of both regional balancers, with every path failing over automatically on regional health
- A global anycast balancer, with automatic failover for reads and operator-moved weights for writes

# Decision Outcome {#sec-outcome}

Chosen option: "A global anycast balancer, with automatic failover for reads and operator-moved weights for writes", because it removes the DNS step from every path, moves what can move at once without a person, and keeps writes behind the database promotion [@trn-handbook-12-2].

| Traffic | Failover | Steps |
| :--- | :--- | :--- |
| Static pages and images | Automatic at the CDN | Immediate |
| Catalogue reads | Automatic at the global balancer on regional health | Immediate |
| Checkout and account writes | Operator command after database promotion | 10 %, 50 %, 100 %, with checks between steps |
| Partner and mobile APIs | Operator command, same as checkout | Same steps |
| Store systems | Follow the order platform's address | Through the global address |

: Traffic paths and their failover [@trn-handbook-12-6] {#tbl-paths}

- **Entry.** One global anycast address in front of the two regional layer 7 balancers; the edge provider forwards to it [@trn-handbook-12-2].
- **Command.** One runbook command moves checkout weights [@trn-handbook-12-6].
- **Partner and mobile APIs.** The managed API gateway runs in both EU regions and follows the same command [@trn-handbook-12-4].

```diagram
type: sequence
id: fig-shift
title: "Moving checkout to the second region"
alt: "The operator promotes the database replica in the second region. When promotion is confirmed, the operator sets checkout weights at the global balancer to 10 % for the second region, checks errors and latency, then 50 %, checks again, then 100 %, and the standby cluster serves checkout."
participants:
  - id: op
    kind: person
    label: Operator
  - id: db
    kind: database
    label: Replica, second region
  - id: standby
    kind: container
    label: Standby cluster
  - id: glb
    kind: container
    label: Global balancer
messages:
  - from: op
    to: db
    label: Promote
  - from: db
    to: op
    label: Accepting writes
    kind: reply
  - from: op
    to: glb
    label: Checkout weight 10 %
  - from: op
    to: glb
    label: 50 % after checks
  - from: op
    to: glb
    label: 100 % after checks
  - from: glb
    to: standby
    label: Checkout traffic
```

## Consequences {#sec-consequences}

- Good, because no failover waits for DNS caches.
- Good, because static pages, images and catalogue reads move without a person, so customers can browse while the database is promoted.
- Bad, because checkout and the APIs still need an operator and a database promotion; the decision and the promotion stay on the critical path [@trn-handbook-12-6].
- Bad, because a smaller standby, once the platform team shrinks it, must be large enough for each step before traffic reaches it [@trn-handbook-12-6].
- Neutral, because the global balancer is one more service of the primary provider in the entry path, present in both regions by design.

## Confirmation {#sec-confirmation}

- A drill twice a year moves checkout to the second region and back, outside peak.
- The time from decision to 100 % is measured in every drill and incident.
- Error rate and latency between steps must stay within normal before the next step.

# Pros and Cons of the Options {#sec-pros-cons}

## Keep the DNS change with shorter lifetimes {#sec-option-dns}

- Good, because nothing new is built.
- Bad, because some resolvers and clients keep answers beyond their lifetime, and a person must still make the change.

## Global balancer, everything automatic {#sec-option-auto}

- Good, because the fastest possible move.
- Bad, because a health check could send checkout writes to a region whose database has not been promoted, or move them on a short blip.

## Global balancer, reads automatic and writes in steps {#sec-option-steps}

- Good, because what is safe moves at once and writes move only when the database is ready.
- Bad, because writes still depend on people following the runbook.

# More Information {#sec-more}

Appended on 24 September 2027: in the first drill with the global entry, on 21 August 2027, operators moved 100 % of checkout traffic at once. The standby cluster had a third of the primary's nodes, autoscaling added nodes over 12 minutes, and checkout returned errors to about a fifth of customers during that time [@trn-handbook-12-6] [@trn-assumptions]. The runbook gained a step that scales the standby cluster to full size before traffic moves, and the command now refuses to skip a step. The next drill, on 18 September 2027, moved checkout in 15 minutes with no errors above normal [@trn-handbook-12-6] [@trn-assumptions].
