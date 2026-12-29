---
title: "Production Readiness Review: The Order Platform for the Peak Week of 2028"
subtitle: "Black Friday at about 210,000 orders, checked against the load model, the load test and the limits of the platform"
doc_type: "readiness"
service: "Order platform: web shop, checkout, payment and order services in the primary EU region"
review_date: "2028-11-14"
launch_date: "2028-11-24"
decision: "go-with-conditions"
reviewers:
  - "Cloud and network architect, order platform"
  - "Platform team lead"
  - "Checkout team lead"
  - "Payment team lead"
  - "Security architecture"
language: "en"
date: "2028-11-14"
data:
  checklist: "data/checklist.csv"
document_control:
  version: "1.0.0"
  status: "Reviewed"
  owner: "Cloud and network architect, order platform"
  reviewers:
    - "Platform team lead"
    - "Security architecture"
  approvers:
    - "Head of digital commerce"
---

# Summary and Decision {#sec-summary_and_decision}

The panel recommends **go with conditions**. Marketing expects 10 % more orders than last year, about 210,000 on Black Friday, with a peak hour about 12 times the yearly average hour; checkout must stay below 800 ms at the 95th percentile [@pt-handbook-17-6]. The load test of 31 October passed at 1.5 times the planned peak with one zone removed [@pt-handbook-17-6] [@pt-assumptions]. Capacity goes up in advance, six hours before the start, to plan plus 50 % headroom [@pt-handbook-17-6].

Two conditions remain: the Saturday night database engineer on the rota and the pre-scaling of the second region's standby cluster. Both have owners and dates before the start. The statuses of the items beyond the handbook's plan are illustrative [@pt-assumptions].

<!-- standards -->

# Go/No-Go Rule {#sec-go_no_go}

- **Go** if every `high` and `medium` item is `met`.
- **Go with conditions** if every open `high` or `medium` item has an owner and a date before 23 November, the day capacity goes up. On that day each condition needs its evidence attached.
- **No-go** otherwise. The head of digital commerce then decides whether the sale opens with traffic capped at the edge.

`low` items never block the peak; they are tracked with owners and dates.

# Scope and Service Description {#sec-scope_and_service}

The review covers the order platform as the peak week exercises it: the edge and the regional balancers, the web shop and checkout services, payment and order services, the event broker, the managed database with its read replica, and the egress path to the payment provider through the NAT gateways of each zone [@pt-handbook-17-3]. The second region is in scope as recovery; its capacity for the peak is reviewed, not its failover, which the continuity plan covers.

| Item | Plan |
| :--- | :--- |
| Peak orders | About 210,000 on Black Friday; peak hour about 12 times the yearly average hour, three times a normal December peak hour [@pt-handbook-17-6] |
| Checkout services | Scaled in advance to plan plus 50 % headroom, six hours before the start [@pt-handbook-17-6] |
| Database | Larger instance for the month; read replica for catalogue reads [@pt-handbook-17-6] |
| Search and quotas | Quotas raised six weeks before [@pt-handbook-17-6] |
| Load test | Peak plus headroom, one zone removed; payment provider stubbed [@pt-handbook-17-6] |
| Alerts | Quotas, connections and NAT ports at 70 % and 85 % [@pt-handbook-17-6] |

: The peak week plan {#tbl-plan}

# Review Method {#sec-review_method}

The load model comes from year 2 telemetry and the marketing plan: about nine service calls and four database writes per order, the hourly profile of last year's Black Friday and the 10 % growth [@pt-handbook-17-6] [@pt-handbook-17-1]. The panel checked each item against evidence it could open: a test report, a dashboard, an alert rule, a provider confirmation or a scheduled change. Items are grouped by the six Well-Architected pillars; statuses are `met`, `partial`, `not-met` or `n/a`, and risks `high`, `medium` or `low`.

## Capacity {#sec-capacity}

Last December exposed a database query regression [@pt-handbook-17-6]. This year the database runs on a larger instance for the month, catalogue reads go to a read replica, and a query plan check guards the ten heaviest queries in the pipeline [@pt-handbook-17-6] [@pt-assumptions].

Autoscaling covers what the plan does not foresee. Pods scale on requests per second and workers on queue depth, but a new node takes about seven minutes, too slow for the first hour of the sale [@pt-handbook-17-2]. Known peaks are met by scaling in advance; capacity goes up at 18:00 on Thursday 23 November for a start at midnight [@pt-handbook-17-6] [@pt-assumptions]. Topology-aware routing keeps a minimum number of pods per zone and falls back to all zones when a zone holds too few, the lesson of February 2028 [@pt-handbook-18-6].

## The load test {#sec-load-test}

```diagram
type: c4-container
id: fig-load-test
title: "What the load test exercised"
alt: "The load generator drives the edge and the regional balancer at 1.5 times the planned peak. Checkout and payment services run in the two remaining zones with zone B drained. The payment adapter calls a stub inside the cluster instead of the payment provider; in production its calls leave through the NAT gateways of each zone to the provider."
elements:
  - {id: gen, kind: container, label: "Load generator", technology: "Test account", description: "1.5 times the peak", at: [0, 0]}
  - {id: shop, kind: container, label: "Web shop and checkout", technology: "Shared cluster", description: "Zones A and C, B drained", at: [0, 1]}
  - {id: pay, kind: container, label: "Payment adapter", technology: "Shared cluster", description: "Calls the provider", at: [0, 2]}
  - {id: stub, kind: container, label: "Provider stub", technology: "Test namespace", description: "Used in the load test", at: [1, 2]}
  - {id: nat, kind: container, label: "NAT gateways", technology: "One per zone", description: "Production egress", at: [0, 3]}
  - {id: psp, kind: system, external: true, label: "Payment provider", description: "Confirmed capacity in writing", at: [1, 3]}
relations:
  - {from: gen, to: shop, label: "Orders", technology: "HTTPS"}
  - {from: shop, to: pay, label: "Authorize", technology: "HTTPS"}
  - {from: pay, to: stub, label: "In the test", technology: "HTTPS"}
  - {from: pay, to: nat, label: "In production", technology: "HTTPS"}
  - {from: nat, to: psp, label: "Card calls", technology: "HTTPS"}
```

The test drove the platform at 1.5 times the planned peak with zone B drained; checkout's 95th percentile was 540 ms [@pt-handbook-17-6] [@pt-assumptions]. The payment provider was stubbed, because its test environment cannot take the peak rate. The provider confirmed in writing that its production service can, and the panel rated the untested external calls `low` on that basis (RE-04) [@pt-assumptions].

# Results by Pillar {#sec-results_by_pillar}

<!-- readiness-summary -->

Performance efficiency and security are complete. Reliability carries the two open items that matter: the standby cluster in the second region is a third of the primary's size and must be pre-scaled to half before the start, and the provider's capacity rests on its written word rather than a test. Operational excellence lacks one name on the rota.

# Open Items and Conditions {#sec-open_items}

<!-- readiness-open-items -->

RE-03 and OE-03 are the conditions. RE-04 is tracked: the payment team asks the provider for a peak-rate test environment for next year.

# Rollback and Launch Plan {#sec-rollback}

The peak week is not a release; code is frozen from 20 November to 4 December. Its controls are scheduled changes and switches [@pt-assumptions].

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

: Peak week plan of action {#tbl-launch}

Confirmation e-mails go to a queue and can lag by an hour without harm, so a slow mail service never slows checkout; bots are limited at the edge [@pt-handbook-12-5].

# Sign-off {#sec-sign_off}

The head of digital commerce signs the decision once RE-03 and OE-03 have evidence attached on 23 November. The review is repeated before every peak whose plan exceeds the last tested load.
