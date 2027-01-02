# A Global Anycast Entry in Front of Both Regions, and Checkout Moved in Steps after the Database

2027-03-09
<a id="sec-context"></a>

# Context and Problem Statement

The order platform's first regional failover test, on 13 February 2027, took 5 hours 40 minutes against a 4-hour tolerance [1] [2]. Three manual steps and an expired certificate caused the delay [3]. One of the manual steps was a change of the public DNS records for the web shop and the APIs, which then waited for resolvers and clients to forget the old answer.

The standby cluster in the second region runs at full production size today, and the platform team means to shrink it to save cost; checkout writes to the database, so checkout traffic can move only after the replica in the second region is promoted [1]. How should traffic enter the platform, and how should each kind of traffic move between regions?

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-drivers"></a>

# Decision Drivers

- The 4-hour tolerance, which must hold the decision, the database promotion and the move of traffic [1].
- No dependence on DNS caches during a failover.
- Checkout writes must not reach the second region before its database accepts writes [1].
- Static pages and catalogue reads do not depend on the database's primary and can move at once.

<a id="sec-options"></a>

# Considered Options

- Keep the DNS change, with shorter record lifetimes
- A global anycast balancer in front of both regional balancers, with every path failing over automatically on regional health
- A global anycast balancer, with automatic failover for reads and operator-moved weights for writes

<a id="sec-outcome"></a>

# Decision Outcome

Chosen option: "A global anycast balancer, with automatic failover for reads and operator-moved weights for writes", because it removes the DNS step from every path, moves what can move at once without a person, and keeps writes behind the database promotion [4].

<a id="tbl-paths"></a>**Table 1.** Traffic paths and their failover [1]

| Traffic | Failover | Steps |
| :--- | :--- | :--- |
| Static pages and images | Automatic at the CDN | Immediate |
| Catalogue reads | Automatic at the global balancer on regional health | Immediate |
| Checkout and account writes | Operator command after database promotion | 10 %, 50 %, 100 %, with checks between steps |
| Partner and mobile APIs | Operator command, same as checkout | Same steps |
| Store systems | Follow the order platform's address | Through the global address |

- **Entry.** One global anycast address in front of the two regional layer 7 balancers; the edge provider forwards to it [4].
- **Command.** One runbook command moves checkout weights [1].
- **Partner and mobile APIs.** The managed API gateway runs in both EU regions and follows the same command [5].

<a id="fig-shift"></a>

![The operator promotes the database replica in the second region. When promotion is confirmed, the operator sets checkout weights at the global balancer to 10 % for the second region, checks errors and latency, then 50 %, checks again, then 100 %, and the standby cluster serves checkout.](draft_files/diagram-1.svg)

Figure 1. Sequence diagram: Moving checkout to the second region

<a id="sec-consequences"></a>

## Consequences

- Good, because no failover waits for DNS caches.
- Good, because static pages, images and catalogue reads move without a person, so customers can browse while the database is promoted.
- Bad, because checkout and the APIs still need an operator and a database promotion; the decision and the promotion stay on the critical path [1].
- Bad, because a smaller standby, once the platform team shrinks it, must be large enough for each step before traffic reaches it [1].
- Neutral, because the global balancer is one more service of the primary provider in the entry path, present in both regions by design.

<a id="sec-confirmation"></a>

## Confirmation

- A drill twice a year moves checkout to the second region and back, outside peak.
- The time from decision to 100 % is measured in every drill and incident.
- Error rate and latency between steps must stay within normal before the next step.

<a id="sec-pros-cons"></a>

# Pros and Cons of the Options

<a id="sec-option-dns"></a>

## Keep the DNS change with shorter lifetimes

- Good, because nothing new is built.
- Bad, because some resolvers and clients keep answers beyond their lifetime, and a person must still make the change.

<a id="sec-option-auto"></a>

## Global balancer, everything automatic

- Good, because the fastest possible move.
- Bad, because a health check could send checkout writes to a region whose database has not been promoted, or move them on a short blip.

<a id="sec-option-steps"></a>

## Global balancer, reads automatic and writes in steps

- Good, because what is safe moves at once and writes move only when the database is ready.
- Bad, because writes still depend on people following the runbook.

<a id="sec-more"></a>

# More Information

Appended on 24 September 2027: in the first drill with the global entry, on 21 August 2027, operators moved 100 % of checkout traffic at once. The standby cluster had a third of the primary's nodes, autoscaling added nodes over 12 minutes, and checkout returned errors to about a fifth of customers during that time [1] [2]. The runbook gained a step that scales the standby cluster to full size before traffic moves, and the command now refuses to skip a step. The next drill, on 18 September 2027, moved checkout in 15 minutes with no errors above normal [1] [2].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 12.6: Worked Example — Shifting Checkout Traffic between Regions*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch12-load-balancing.qmd
2. DocForge cloud and network architecture examples (2026). *A network for the order platform in two regions, private paths to models and an entry that moves checkout in steps: illustrative assumptions (cases/two-region-network/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 1.6: Worked Example — The Infrastructure Design of the New Order Platform*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch01-cloud-and-network-architecture-foundations.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 12.2: Global Load Balancing and Failover*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch12-load-balancing.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 12.4: API Gateways in the Traffic Path*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch12-load-balancing.qmd
