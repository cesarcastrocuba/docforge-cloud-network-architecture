---
title: Halving the transfer bill and getting through Black Friday, where the network hides its costs and limits
summary: Transfer charges of EUR 41,000 a month fall to about 19,000 once the flows are drawn with their charges, at the price of one zone overloaded for 20 minutes; a year later the peak week plan passes its load test at 1.5 times the peak, and payments fail for 25 minutes on Black Friday at the NAT the test never reached.
source:
  title: Cloud and Network Architecture Handbook
  url: https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch18-cost-aware-infrastructure.qmd
  section: "17.1, 17.3, 17.4, 17.6, 18.1, 18.2, 18.3, 18.5, 18.6"
---
# Halving the transfer bill and getting through Black Friday, where the network hides its costs and limits

This is the brief the order platform's cloud and network architect works from with finance and the
platform team. Facts marked *(handbook 18.6)* or similar come from the section of the *Cloud and
Network Architecture Handbook* named in brackets; figures marked *(assumed)* are illustrative and
listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group's order platform takes about 38,000 orders on a normal day; Black Friday
planning in year 2 assumed 190,000 *(handbook 17.1)*. Its unit cost is cost per order; tagging and
account rules allocate about 95 % of its costs, and shared hub costs are split by traffic *(handbook
18.2)*. Its top three cost drivers in year 2 are cluster nodes, the managed database and data
transfer *(handbook 18.1)*.

## 2. Business context and drivers

- **A cost nobody can explain.** In year 2 the order platform and the data platform pay about EUR
  41,000 a month in transfer and processing charges, the third-largest cost of the order platform,
  and nobody can say which flows cause it *(handbook 18.6)*.
- **A peak that grows.** For year 3 marketing expects 10 % more orders than the year before, about
  210,000 on Black Friday, with a peak hour about 12 times the yearly average hour *(handbook 17.6)*.
- **A latency promise.** Checkout must stay below 800 ms at the 95th percentile through the peak
  *(handbook 17.6)*.
- **A December that went wrong.** The year 2 December exposed a database query regression
  *(handbook 17.6)*.

## 3. Current state

| Area | Year 2 |
| --- | --- |
| Transfer and processing | About EUR 41,000 a month for the order and data platforms *(handbook 18.6)* |
| Cost estimates | Shown in infrastructure pull requests; more than EUR 2,000 a month needs the solution architect's approval *(handbook 18.5)* |
| Scaling | Pods on requests per second, workers on queue depth; nodes in about 7 minutes *(handbook 17.2)* |
| Alerts | Quotas, connections and NAT ports at 70 % and 85 % *(handbook 17.4)* |
| Egress | NAT gateways per zone for outbound calls, among them the payment provider *(handbook 17.3; the zone recovery case)* |

## 4. The problem

*Where do the network's charges and limits hide in the order platform, and how are they found before
the bill or the peak finds them?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Explain and cut transfer charges | Monthly transfer and processing charges | About half, without weakening recovery *(handbook 18.6)* |
| Keep the saving | Fitness function on new storage traffic through NAT | Warns in every pull request *(handbook 18.6)* |
| Meet the peak | Checkout p95 through the peak week | Below 800 ms *(handbook 17.6)* |
| Lose no sales to capacity | Failed payment attempts caused by the platform | None *(assumed)* |

## 6. Scope

**In scope:** the order platform's data flows and their charges, its capacity and limits for the
year 3 peak week, and the egress path to the payment provider.

**Out of scope:** the provider commitment and its discounts (the enterprise cloud strategy cases),
the regional outage of the day after Black Friday (the enterprise cloud strategy cases), the data
platform's own costs.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Cloud and network architect, order platform | Flows, charges and limits | Authors the business case and the readiness review (R) |
| Finance partner | Transfer charges and cost per order | Consulted; checks the savings (C) |
| Platform team lead | Routing, NAT and capacity | Implements (R) |
| Data platform lead | Archive reads, event consumers | Consulted (C) |
| Payment team lead | The payment adapter and provider | Consulted (C) |
| Head of digital commerce | Black Friday sales | Approves the peak plan (A) |
| Design authority | Changes that reach every team | Approves the business case (A) |

## 8. Requirements

1. A business case for the changes that cut transfer charges.
2. A readiness review of the order platform for the year 3 peak week.
3. Learn from the payment failures of Black Friday.

## 9. Constraints

- Replication to the second region stays as recovery needs it *(handbook 18.6)*.
- Capacity for the peak goes up in advance, the evening before *(handbook 17.6)*.
- The payment provider is stubbed in load tests at the volumes of the peak *(handbook 17.6)*.

## 10. Assumptions and open questions

The calendar, the charges after each change, the costs of the changes, the hours and counts of both
incidents and the readiness items beyond the handbook's plan are illustrative; `assumptions.yaml`
lists them.

## 11. What is asked of the architects

1. A **business case** for halving transfer charges.
2. A **readiness review** for the peak week.
3. A **postmortem** of the Black Friday payment failures.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Business case | Requirement 1 |
| Readiness review | Requirement 2 |
| Postmortem | Requirement 3 |

## Trade-offs accepted

- The three largest flows changed first; recovery replication kept, apart from compression
  *(handbook 18.6)*.
- Topology-aware routing with a fallback to all zones, accepting some cross-zone traffic for
  resilience *(handbook 18.6)*.
- Capacity scaled six hours before the start to plan plus 50 % headroom, paid for one week, instead
  of trusting autoscaling for the first hours *(handbook 17.6)*.

## What happened

- **Three seconds, twenty minutes.** Two weeks after topology-aware routing was enabled, one zone
  had fewer inventory pods after a node replacement, and inventory latency in that zone rose to
  three seconds for 20 minutes *(handbook 18.6)*.
- **About EUR 19,000.** Transfer and processing charges fell to about EUR 19,000 a month *(handbook
  18.6)*.
- **Twenty-five minutes.** At 09:40 on Black Friday 2028 the NAT port alert fired at 85 %, and about
  2 % of payment attempts failed for 25 minutes: the payment adapter opened a new connection for each
  call, and the load test had stubbed the provider *(handbook 17.6; date assumed)*.
- **620 ms.** Checkout stayed at 620 ms at the 95th percentile on Black Friday *(handbook 17.6)*. The
  next day a regional outage moved checkout to the second region (the enterprise cloud strategy
  cases).

## Provenance

The facts come from Sections 17.1 to 17.6 and 18.1 to 18.6 of the *Cloud and Network Architecture
Handbook*.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise cloud strategy cases*: [Choosing the primary provider again and a three-year commitment without lock-in](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/provider-commitment/index.html)
- *Enterprise cloud strategy cases*: [An exit plan the auditors accepted, and a region outage on a Saturday](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/exit-region-outage/index.html)
- *Detection and response cases*: [Halving SIEM ingest without losing coverage](https://cesarcastrocuba.github.io/docforge-detection-response/site/telemetry-half-cost/index.html)
- *Infrastructure engineering cases*: [A slow API server, an autoscaler that froze on sale day, and 228 clusters upgraded in ten weeks](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/cluster-operations/index.html)
