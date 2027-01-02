# The infrastructure design of the new order platform, and a sign-in that lived in one region

This is the brief the order platform's cloud and network architect works from. Facts marked
*(handbook 1.6)* or similar come from the section of the *Cloud and Network Architecture Handbook*
named in brackets; figures marked *(assumed)* are illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group sells in nine countries through about 180 own stores, the 40 stores of the
acquired Vantmoor chain, a web shop, a mobile app and marketplaces. Online orders average about
38,000 a day and reach about 190,000 on Black Friday; the peak hour in December is about four times
the yearly average, and the Black Friday peak hour about 12 times *(handbook 17.1, 4.6; A.4)*.

In year 1, 2026, the retailer named cloud and network architects for its four largest solutions: the
order platform, the store edge platform, the data platform and the integration platform *(handbook
1.6, A.1)*. The order platform replaces the online order service, which has run on virtual machines in
the primary cloud since wave 1 of the data centre exit *(handbook 1.6; wave from the enterprise
architecture cases)*. The order data and order orchestration move off the ERP in the first slice of
the ERP programme, at the cutover of 26 and 27 September 2026, as the enterprise and data architecture
cases tell *(assumed)*. This case covers the infrastructure under them: compute, network, traffic
entry, recovery, identity and cost.

## 2. Business context and drivers

- **An important business service.** Online ordering has an impact tolerance of 4 hours *(handbook
  1.6)*. The order database must recover with at most 5 minutes of lost data and within 1 hour after
  corruption or a failed database failover *(handbook 2.1; A.4)*.
- **Peaks up to 12 times the average.** The December peak hour is about four times the yearly
  average and the Black Friday peak hour about 12 times *(handbook A.4)*. Each order costs about
  nine service calls and four database writes *(handbook 2.2; A.4)*.
- **An enterprise that already decided.** The infrastructure strategy set two EU regions of the
  primary provider, a landing zone with guardrails and an enterprise network with hubs in two
  colocation sites *(handbook 1.6)*.
- **A model for the others.** The order platform is the first of four solution designs; its views and
  records are meant to be copied *(handbook 1.6)*.

## 3. Current state

| Area | Early 2026 |
| --- | --- |
| Online order service | Virtual machines in the primary region; one region; recovery by rebuild from images *(handbook 1.6; recovery assumed)* |
| Order data | In the ERP and the order management system until the September cutover *(assumed)* |
| Landing zone | Accounts by environment, guardrails as code, transit hub per region *(handbook 1.3, 10.6)* |
| Enterprise network | The data centre holds the network hub, with a single 1 Gbit/s interconnect; two colocation hubs, each with two 10 Gbit/s interconnects to two provider locations, replace it by month 24 *(handbook 10.6, 11.5; A.4)* |
| Customer identity | Customer identity service run by the digital team in the primary region *(handbook 1.6)* |
| Architecture practice | No owner of infrastructure design per solution before year 1 *(handbook 1.1)* |

## 4. The problem

*What infrastructure lets the order platform take a Black Friday peak hour 12 times the average, recover
from a database failure within an hour and from the loss of a region within its 4-hour tolerance,
and stay cheap enough outside peak?* The design must apply the enterprise's choices, not repeat them,
and it must name the single points that redundancy hides.

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Available | Successful checkouts, measured from the customer's side | 99.9 % a month *(handbook 2.1)* |
| Fast | Checkout at the 95th percentile | Below 800 ms *(handbook 2.1, 2.3)* |
| Recoverable | Regional failure; database corruption | RPO 5 min and RTO 4 h; RPO 5 min and RTO 1 h *(handbook 2.1; A.4)* |
| Designed in time | Design duration | Six weeks *(handbook 1.6)* |
| Checked | Decisions that can be tested | Automated checks in the pipeline *(handbook 1.6)* |
| Affordable | Cost per order | Reported monthly from go-live *(handbook 2.1)* |

## 6. Scope

**In scope:** the infrastructure of the order platform in both EU regions: compute, storage
placement, network, traffic entry, recovery, identity and keys, observability and cost.

**Out of scope:** the order services' own design (the software architecture cases), the data stores'
choice (the data architecture cases), the landing zone and the enterprise network (the enterprise
cloud strategy cases), the payment provider's hosted page.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Cloud and network architect, order platform | One consistent infrastructure design | Authors the documents (R) |
| Head of digital commerce | A platform live before the peak | Sponsor (A) |
| Design authority | Conformance with the strategy and the landing zone | Approves the design (A) |
| Head of cloud platform | Landing zone, transit hubs, shared services | Consulted on exceptions (C) |
| Platform team | Clusters the order teams can run on | Builds and runs the clusters (R) |
| Order platform service teams | A platform they can release to weekly | Consulted (C) |
| Data architect, order platform | Database placement and recovery | Consulted (C) |
| Security architecture | Identity, keys, private access | Approves security controls (A) |

## 8. Requirements

1. Describe the infrastructure in views that share one list of components, with the decisions that
   matter recorded.
2. Write the quality targets so that each has a number, a source and a test.
3. Review the platform eight months after go-live against the provider's framework and the enterprise's
   questions, and turn the findings into work.

## 9. Constraints

- Two EU regions of the primary provider; no other provider for the order path *(handbook 1.6)*.
- The landing zone's guardrails apply: no public databases or storage, private endpoints *(handbook
  1.3, 19.3)*.
- The design has six weeks *(handbook 1.6)*.

## 10. Assumptions and open questions

The calendar, the dates on which the conditions were met, the scenario details beyond the handbook's targets, the
review's owners and dates are illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the architect

1. A **software architecture document** for the order platform's infrastructure, in arc42 form, with
   the decision records the design authority asked to see.
2. **Quality scenarios** for the infrastructure targets.
3. An **architecture review** of checkout eight months after go-live.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Architecture document and decision records 0001 and 0002 | Requirement 1 |
| Quality scenarios | Requirement 2 |
| Architecture review | Requirement 3 |

## Trade-offs accepted

- One active region with a warm standby in the second, instead of active-active writes: the order
  database would otherwise wait for the second region on every order *(handbook 1.6, 16.2)*.
- Managed services first: a managed relational database and a managed Kubernetes service, at the cost
  of the provider's limits and quotas *(handbook 3.3, 3.4)*.
- A smaller standby, scaled on failover, after the first-year review: cheaper, but recovery depends on
  scaling *(handbook 4.6)*.

## What happened

- **Sign-in in one region.** The resilience view showed customer sign-in depended on an identity
  service in the primary region only; the design authority made a second-region deployment a
  condition of go-live *(handbook 1.6)*.
- **Live in months 9 to 11.** Order data moved on 26 and 27 September 2026, and the web shop,
  checkout and APIs during October. The old service was switched off on 3 November 2026. The first
  regional failover test, in February 2027, took 5 hours 40 minutes against the 4-hour tolerance
  *(handbook 1.6; dates assumed)*.
- **A single zone behind three.** In May 2027 card payments failed for 38 minutes: the one NAT
  gateway, in zone A, carried payment egress for all three zones, and the cache had one node
  *(handbook 15.6)*.
- **A medium finding.** The July 2027 review rated a growth in database queries per checkout, from 6
  to 11, as medium. In December 2027 the database step took 380 ms against its 150 ms budget, and
  checkout rose to 1.4 seconds *(handbook 4.6)*.

## Provenance

The facts come from Sections 1.1, 1.3, 1.6, 2.1 to 2.6, 3.1 to 3.4, 3.6, 4.6, 10.6, 15.6, 16.2,
19.3 and 23.6 and Appendix A of the *Cloud and Network Architecture Handbook*, with figures from
Chapters 2, 3, 12 and 16 of its reference scenario.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Data architecture cases*: [Four stores and two regions for the order platform](https://cesarcastrocuba.github.io/docforge-data-architecture/site/order-platform-stores/index.html)
- *Enterprise architecture cases*: [Keeping important business services within tolerance](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/operational-resilience/index.html)
- *Enterprise cloud strategy cases*: [An infrastructure strategy on four pages and a place for 150 applications](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/infrastructure-strategy/index.html)
- *Enterprise cloud strategy cases*: [An exit plan the auditors accepted, and a region outage on a Saturday](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/exit-region-outage/index.html)
- *Infrastructure engineering cases*: [A slow API server, an autoscaler that froze on sale day, and 228 clusters upgraded in ten weeks](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/cluster-operations/index.html)

## Documents

- [Architecture Review: Checkout on the Order Platform](arch-review/draft.md)
- [Quality Scenarios: Order Platform Infrastructure](quality-scenarios/draft.md)
- [The Order Platform Recovers in the Second EU Region from a Warm Standby](sad/adr/0001-warm-standby-second-region/draft.md)
- [Customer Sign-in Runs in Both EU Regions before the Order Platform Goes Live](sad/adr/0002-sign-in-from-both-regions/draft.md)
- [Order Platform Infrastructure Architecture Document](sad/draft.md)

Source: [Cloud and Network Architecture Handbook](https://cesarcastrocuba.github.io/handbook-cloud-network-architecture/manuscript/chapters/ch01-cloud-and-network-architecture-foundations.html), section 1.6, 2.1, 2.3, 2.5, 3.1, 3.4, 4.6.
