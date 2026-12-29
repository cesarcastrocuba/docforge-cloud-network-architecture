---
title: A network for the order platform in two regions, private paths to models and an entry that moves checkout in steps
summary: The order platform's architect fits its network into a /20 per region and runs out of pod addresses at 75 % of the planned peak; a reference design for private connectivity and edge delivery follows, tested by a model DNS zone linked in one region and a cache key that let marketing emails empty the image cache; a global entry replaces the DNS change of the first failover, and the first drill moves all checkout traffic at once.
source:
  title: Cloud and Network Architecture Handbook
  url: https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch10-virtual-and-data-centre-network-design.qmd
  section: "10.6, 11.2, 11.6, 12.2, 12.6, 13.6"
---
# A network for the order platform in two regions, private paths to models and an entry that moves checkout in steps

This is the brief the order platform's cloud and network architect and the network team work from.
Facts marked *(handbook 10.6)* or similar come from the section of the *Cloud and Network
Architecture Handbook* named in brackets; figures marked *(assumed)* are illustrative and listed in
`assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group's order platform runs in two EU regions of its primary provider, active in the
first with a warm standby in the second. It takes over in September and October 2026, and the old
service is switched off on 3 November 2026 *(handbook 1.6; dates assumed)*. Each region has a
transit hub of the landing zone. In year 1 the data centre still holds the network hub, with a
single 1 Gbit/s interconnect. Two colocation hubs, each with two 10 Gbit/s interconnects to two
provider locations, replace it by month 24 *(handbook 10.6, 11.5)*. The web shop serves nine
countries from one domain *(handbook 13.6)*. In year 2 the AI platform's model gateway runs in both
regions, calling models in the provider's catalogue and one external developer's service. The
December quota event of year 2 adds a fallback route to the same model in the second region
*(handbook 11.6)*.

## 2. Business context and drivers

- **A peak four times the average.** The network must carry the December peak with room to spare
  *(handbook 10.6; A.4)*.
- **Private by default.** The landing zone turns off public access to data services; model traffic
  carries personal data from the contact centre assistant *(handbook 11.2, 11.6)*.
- **A slow failover.** The first regional failover test, in February 2027, took 5 hours 40 minutes;
  one of its manual steps was a DNS change *(handbook 12.6)*.
- **Images are the page weight.** About 1.2 million product images, around 9 TB, make up most of the
  bytes a page loads *(handbook 13.6)*.

## 3. Current state

| Area | 2026 |
| --- | --- |
| Landing zone network | A transit hub per region; three route tables; central firewalls to colocation and internet *(handbook 10.2, 11.1)* |
| Address allocation | A /20 per region for large production accounts, a /23 for small ones *(handbook 10.5)* |
| Colocation | The existing site, with a second added by month 24; each hub a fabric of two spines and four leaves with EVPN and VXLAN *(handbook 10.4, 10.6)* |
| Public entry | Edge provider with web firewall and DDoS protection; regional load balancers *(handbook 13.4, 12.1)* |
| Remote access | About 2,100 remote users moving to zero trust access; a VPN for 40 administrators *(handbook 11.4)* |

## 4. The problem

*How should the order platform's network be laid out in each region, how should every solution reach
private services and the internet's edge, and how should checkout traffic move between regions, so
that the platform takes its peak, keeps data private and recovers within its tolerance?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Room for the peak | Load test at planned Black Friday capacity | Passed with room for twice the peak *(handbook 10.6)* |
| Private paths | Data services and model endpoints with public access | None *(handbook 11.2, 11.6)* |
| Fast failover of models | Switch of model traffic to the second region | Under a minute *(handbook 11.6)* |
| Lean delivery | Image cache hit ratio | Above 90 % *(handbook 13.6; target assumed)* |
| Checkout between regions | Traffic shift without errors above normal | 15 minutes *(handbook 12.6)* |

## 6. Scope

**In scope:** the order platform's production spokes; the reference design for private connectivity,
DNS and edge delivery that every solution follows; the global entry and the traffic shift of
checkout.

**Out of scope:** the landing zone's hubs and the colocation fabrics as such (the network team's), the
store WAN (the enterprise cloud strategy cases), service-to-service traffic inside clusters (the mesh
case).

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Cloud and network architect, order platform | A network that fits the design | Authors the design and the decision record (R) |
| Network team lead | Hubs, ranges, DNS and the edge provider | Owns the reference architecture (A) |
| Head of cloud platform | Use of the landing zone as built | Consulted on exceptions (C) |
| Platform team lead | Clusters, gateways and node capacity | Consulted (C) |
| AI platform architect | Private and resilient model paths | Consulted (C) |
| Security architecture | Private access, web protection | Approves security controls (A) |
| Head of digital commerce | Page speed in nine countries, a quick failover | Consulted (C) |

## 8. Requirements

1. A low-level design of the order platform's production network in each region.
2. A reference architecture for private connectivity, DNS and edge delivery for all solutions.
3. A decision on how traffic enters the platform and moves between regions.

## 9. Constraints

- The /20 per region that the landing zone allocates *(handbook 10.3)*.
- Public access to data services is off by guardrail *(handbook 11.2)*.
- Checkout writes to one database: traffic can move only after the replica is promoted *(handbook
  12.6)*.

## 10. Assumptions and open questions

The calendar, the per-node address reservation, the node counts, the egress route design, and the
dates and versions of the documents are illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the architects

1. A **low-level design** of the production network.
2. A **reference architecture** for private connectivity and edge delivery.
3. A **decision record** for the global entry and the traffic shift.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Low-level design | Requirement 1 |
| Reference architecture | Requirement 2 |
| Decision record 0001 | Requirement 3 |

## Trade-offs accepted

- Non-routed pod ranges: pods cannot be reached directly from outside the cluster, only through load
  balancers *(handbook 10.6)*.
- Checkout and partner APIs fail over by operator command, not automatically, because traffic can move
  only after the database promotion *(handbook 12.6)*.
- One shield cache near the primary region, with the second region's replica as a second origin
  *(handbook 13.6)*.

## What happened

- **Out of pod addresses.** In the peak load test the cluster stopped adding pods at about 75 % of
  the planned Black Friday capacity; rebuilt with a non-routed /16, it passed with room for twice the
  peak *(handbook 10.6)*.
- **A DNS zone in one region.** The model gateway's first fallback test came early in year 3. The
  second region resolved the model service to its public address, where public access was off;
  every call failed *(handbook 11.6)*.
- **Tracking tags in the cache key.** At the first spring promotion the image hit ratio fell to 61 %
  and storage throttled; a lean cache key brought it to 96 % *(handbook 13.6)*.
- **All at once.** In the first drill with the global entry, all checkout traffic moved at once to a
  standby a third of the primary's size; errors reached about a fifth of customers for 12 minutes. The
  next drill moved checkout in 15 minutes without errors above normal *(handbook 12.6)*.

## Provenance

The facts come from Sections 3.6, 10.1 to 10.6, 11.1 to 11.6, 12.1 to 12.6 and 13.1 to 13.6 of the
*Cloud and Network Architecture Handbook*.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise cloud strategy cases*: [A new WAN for 220 stores, two colocation hubs and addresses that no longer overlap](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/store-network/index.html)
- *Enterprise cloud strategy cases*: [A landing zone that grows from 42 to 120 accounts, and a two-page answer on sovereignty](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/landing-zone-sovereignty/index.html)
- *Security architecture cases*: [Card data environment and payment page scripts](https://cesarcastrocuba.github.io/docforge-security-architecture/site/payment-page-cde/index.html)
- *Data architecture cases*: [Four stores and two regions for the order platform](https://cesarcastrocuba.github.io/docforge-data-architecture/site/order-platform-stores/index.html)
- *Infrastructure engineering cases*: [Packets too large for the 5G backup, four clusters on an eBPF plugin, and a camera that took the payments at noon](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/store-and-cluster-networks/index.html)
