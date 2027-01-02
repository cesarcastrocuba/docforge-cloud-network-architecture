# Production Readiness Review: The Order Platform for the Peak Week of 2028

*Black Friday at about 210,000 orders, checked against the load model, the load test and the limits of the platform*

2028-11-14
<a id="sec-summary_and_decision"></a>

# Summary and Decision

The panel recommends **go with conditions**. Marketing expects 10 % more orders than last year, about 210,000 on Black Friday, with a peak hour about 12 times the yearly average hour; checkout must stay below 800 ms at the 95th percentile [1]. The load test of 31 October passed at 1.5 times the planned peak with one zone removed [1] [2]. Capacity goes up in advance, six hours before the start, to plan plus 50 % headroom [1].

Two conditions remain: the Saturday night database engineer on the rota and the pre-scaling of the second region's standby cluster. Both have owners and dates before the start. The statuses of the items beyond the handbook's plan are illustrative [2].

This document follows [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/) and [Google SRE production readiness review](https://sre.google/sre-book/evolving-sre-engagement-model/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-go_no_go"></a>

# Go/No-Go Rule

- **Go** if every `high` and `medium` item is `met`.
- **Go with conditions** if every open `high` or `medium` item has an owner and a date before 23 November, the day capacity goes up. On that day each condition needs its evidence attached.
- **No-go** otherwise. The head of digital commerce then decides whether the sale opens with traffic capped at the edge.

`low` items never block the peak; they are tracked with owners and dates.

<a id="sec-scope_and_service"></a>

# Scope and Service Description

The review covers the order platform as the peak week exercises it: the edge and the regional balancers, the web shop and checkout services, payment and order services, the event broker, the managed database with its read replica, and the egress path to the payment provider through the NAT gateways of each zone [3]. The second region is in scope as recovery; its capacity for the peak is reviewed, not its failover, which the continuity plan covers.

<a id="tbl-plan"></a>**Table 1.** The peak week plan

| Item | Plan |
| :--- | :--- |
| Peak orders | About 210,000 on Black Friday; peak hour about 12 times the yearly average hour, three times a normal December peak hour [1] |
| Checkout services | Scaled in advance to plan plus 50 % headroom, six hours before the start [1] |
| Database | Larger instance for the month; read replica for catalogue reads [1] |
| Search and quotas | Quotas raised six weeks before [1] |
| Load test | Peak plus headroom, one zone removed; payment provider stubbed [1] |
| Alerts | Quotas, connections and NAT ports at 70 % and 85 % [1] |

<a id="sec-review_method"></a>

# Review Method

The load model comes from year 2 telemetry and the marketing plan: about nine service calls and four database writes per order, the hourly profile of last year's Black Friday and the 10 % growth [1] [4]. The panel checked each item against evidence it could open: a test report, a dashboard, an alert rule, a provider confirmation or a scheduled change. Items are grouped by the six Well-Architected pillars; statuses are `met`, `partial`, `not-met` or `n/a`, and risks `high`, `medium` or `low`.

<a id="sec-capacity"></a>

## Capacity

Last December exposed a database query regression [1]. This year the database runs on a larger instance for the month, catalogue reads go to a read replica, and a query plan check guards the ten heaviest queries in the pipeline [1] [2].

Autoscaling covers what the plan does not foresee. Pods scale on requests per second and workers on queue depth, but a new node takes about seven minutes, too slow for the first hour of the sale [5]. Known peaks are met by scaling in advance; capacity goes up at 18:00 on Thursday 23 November for a start at midnight [1] [2]. Topology-aware routing keeps a minimum number of pods per zone and falls back to all zones when a zone holds too few, the lesson of February 2028 [6].

<a id="sec-load-test"></a>

## The load test

<a id="fig-load-test"></a>

![The load generator drives the edge and the regional balancer at 1.5 times the planned peak. Checkout and payment services run in the two remaining zones with zone B drained. The payment adapter calls a stub inside the cluster instead of the payment provider; in production its calls leave through the NAT gateways of each zone to the provider.](draft_files/diagram-1.svg)

Figure 1. Container diagram: What the load test exercised

The test drove the platform at 1.5 times the planned peak with zone B drained; checkout's 95th percentile was 540 ms [1] [2]. The payment provider was stubbed, because its test environment cannot take the peak rate. The provider confirmed in writing that its production service can, and the panel rated the untested external calls `low` on that basis (RE-04) [2].

<a id="sec-results_by_pillar"></a>

# Results by Pillar

<a id="tbl-readiness-summary"></a>**Table 2.** Results by pillar

| Pillar | Items | Met | Partial | Not met | % met |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Operational excellence | 4 | 3 | 1 | 0 | 75.0% |
| Security | 2 | 2 | 0 | 0 | 100.0% |
| Reliability | 5 | 3 | 2 | 0 | 60.0% |
| Performance efficiency | 4 | 4 | 0 | 0 | 100.0% |
| Cost optimization | 2 | 2 | 0 | 0 | 100.0% |
| Sustainability | 1 | 1 | 0 | 0 | 100.0% |
| **Total** | **18** | **15** | **3** | **0** | **83.3%** |

Performance efficiency and security are complete. Reliability carries the two open items that matter: the standby cluster in the second region is a third of the primary's size and must be pre-scaled to half before the start, and the provider's capacity rests on its written word rather than a test. Operational excellence lacks one name on the rota.

<a id="sec-open_items"></a>

# Open Items and Conditions

<a id="tbl-readiness-open-items"></a>**Table 3.** Open items and conditions

| ID | Pillar | Question | Status | Risk | Owner | Due |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| RE-03 | Reliability | Is the second region's standby cluster pre-scaled for the peak week? | Partial | High | Platform team | 2028-11-23 |
| OE-03 | Operational excellence | Is the peak week rota staffed with an incident commander and on-call engineers for platform, checkout, payment and database? | Partial | Medium | Head of digital commerce | 2028-11-20 |
| RE-04 | Reliability | Are external calls on the checkout path tested at peak rate, including the payment provider? | Partial | Low | Payment team lead | 2028-11-22 |

RE-03 and OE-03 are the conditions. RE-04 is tracked: the payment team asks the provider for a peak-rate test environment for next year.

<a id="sec-rollback"></a>

# Rollback and Launch Plan

The peak week is not a release; code is frozen from 20 November to 4 December. Its controls are scheduled changes and switches [2].

<a id="tbl-launch"></a>**Table 4.** Peak week plan of action

| Step | When | Action | Who |
| :--- | :--- | :--- | :--- |
| Capacity up | 23 November, 18:00 | Checkout to plan plus 50 %; node pools and minimum pods raised | Platform team on call |
| Standby up | 23 November, 18:00 | Second region's standby cluster to half the primary | Platform team on call |
| Sale opens | 24 November, 00:00 | Watch checkout success and latency by country | Incident commander |
| Bots | Any time | Tighten edge rate limits | Security on call |
| Checkout p95 above 800 ms for 5 minutes | Any time | Turn off recommendations; add nodes by hand | Checkout and platform on call |
| A quota, connection or NAT port alert at 85 % | Any time | Follow the runbook of the alert; raise the limit or add capacity | Platform team on call |
| Errors above 1 % for 5 minutes | Any time | Cap traffic at the edge to the last rate with errors below 1 % | Incident commander |
| Stand-down | 4 December | Scheduled scale-back; freeze lifted | Platform team |

Confirmation e-mails go to a queue and can lag by an hour without harm, so a slow mail service never slows checkout; bots are limited at the edge [7].

<a id="sec-sign_off"></a>

# Sign-off

The head of digital commerce signs the decision once RE-03 and OE-03 have evidence attached on 23 November. The review is repeated before every peak whose plan exceeds the last tested load.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 17.6: Worked Example — Peak Week Capacity for the Web Shop*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch17-performance-capacity-and-observability.qmd
2. DocForge cloud and network architecture examples (2026). *Halving the transfer bill and getting through Black Friday, where the network hides its costs and limits: illustrative assumptions (cases/peak-and-transfer/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 17.3: Network Latency and Throughput*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch17-performance-capacity-and-observability.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 17.1: Sizing and Load Models*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch17-performance-capacity-and-observability.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 17.2: Autoscaling*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch17-performance-capacity-and-observability.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 18.6: Worked Example — A Design That Halved Transfer Charges*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch18-cost-aware-infrastructure.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 12.5: Traffic Shaping and Rate Limits*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch12-load-balancing.qmd
