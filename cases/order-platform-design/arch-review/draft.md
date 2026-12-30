---
title: "Architecture Review: Checkout on the Order Platform"
subtitle: "Well-architected review after the first months of production"
doc_type: "arch-review"
system: "Checkout and its infrastructure on the order platform"
review_date: "2027-07-06"
reviewers:
  - "Data platform cloud and network architect (facilitator)"
  - "Order platform cloud and network architect"
  - "Platform team lead"
  - "Checkout team lead"
  - "Security architecture"
  - "Finance partner"
scope: "Checkout, its order database, payment path, recovery topology and operations in both EU regions"
method: "well-architected"
language: "en"
date: "2027-07-30"
diagram_style: "classic"
data:
  findings: "data/findings.csv"
  utility_tree: "data/utility-tree.csv"
document_control:
  version: "1.1.0"
  status: "Reviewed"
  owner: "Order platform cloud and network architect"
  reviewers:
    - "Head of digital commerce"
  approvers:
    - "Design authority"
  history:
    - version: "1.0.0"
      date: "2027-07-06"
      author: "Data platform cloud and network architect"
      changes: "One-day review; 24 findings, four high"
    - version: "1.1.0"
      date: "2027-07-30"
      author: "Order platform cloud and network architect"
      changes: "Owners, dates and status of every finding; three fitness functions; the smaller standby in place"
---

# Executive Summary {#sec-executive_summary}

Checkout has run on the new order platform since October 2026. It takes about 38,000 orders on a normal day and took about 190,000 on Black Friday, and it supports online ordering, whose impact tolerance is 4 hours [@opd-handbook-4-6]. In its first months it went through a regional failover test that took 5 hours 40 minutes, an eviction of checkout pods and a zone incident in which card payments failed for 38 minutes [@opd-handbook-1-6] [@opd-handbook-6-6] [@opd-handbook-15-6].

The review used the primary provider's well-architected framework, its serverless lens for the notification functions and the enterprise's 18 questions [@opd-handbook-4-6]. It found **24 findings, four of them high**: a payment callback endpoint in one zone, a zone test that missed eight of checkout's dependencies, two workload roles that could write every order table, and failover steps still done by hand.

**Verdict: fit for the next peak once the four high findings are fixed.** By 30 July 2027 two high findings were closed and two were mitigated. Failover automation is to be verified in the August test. The zone isolation game day first runs in mid-October, at the start of the peak season. Three findings became fitness functions. The standby cluster now runs at a third of the primary's size. That cuts its node cost by two thirds. The database replica does not shrink and costs about a third as much as the full-size standby nodes, so checkout's recovery capacity cost falls by about half [@opd-handbook-4-6] [@opd-assumptions].

One medium finding deserves the sponsor's attention: database queries per checkout have grown from 6 to 11 in eight months, against a budget built on 6 [@opd-handbook-4-6]. The order team accepted it for next year's plan.

| Question the sponsor asked | Answer |
| :--- | :--- |
| Will checkout hold the December peak? | Yes, if the four high findings are closed and the query growth does not continue |
| Is the regional failover now within tolerance? | Not yet proven: the runbook is being automated; the next test is in August |
| Is the platform paying for what it needs? | Mostly. The recovery cluster ran at full production size all year (AR-11), and data transfer, the third-largest cost, is not attributed to flows (AR-12) |

: Answers to the sponsor {#tbl-answers}

<!-- standards -->

# Scope and Method {#sec-scope_and_method}

**Scope.** Checkout from the entry point to the payment session, the order database and its replicas, the payment egress and callback paths, the recovery topology in the second region, and the operations around them. Search, catalogue and the partner APIs were out of scope, except where checkout depends on them.

**Evidence.** Sent to participants a week ahead: the six views of the architecture document, the 31 decision records, the eight months of incidents and cost reports since go-live, and the old service's last year of incidents [@opd-handbook-4-6] [@opd-assumptions].

**Method.** The primary provider's framework, with its six pillars, its serverless lens for the notification functions, and the 18 enterprise questions that every important-service application answers [@opd-handbook-4-2] [@opd-handbook-4-6]. Each pillar had an owner who prepared answers and evidence in about half a day. The workshop took one day. A peer architect from the data platform facilitated, so that the design's author was a participant, not the judge [@opd-handbook-4-3].

| Pillar | Findings | High | Example of a high finding |
| :--- | :--- | :--- | :--- |
| Reliability | 6 | 2 | Payment provider callback endpoint in one zone |
| Security | 4 | 1 | Two workload roles with write access to all order tables |
| Cost | 5 | 0 | — |
| Performance | 3 | 0 | — |
| Operations | 4 | 1 | Failover runbook steps not automated |
| Sustainability | 2 | 0 | — |

: Findings by pillar [@opd-handbook-4-6] {#tbl-pillars}

The findings table below files each finding under an ISO/IEC 25010 characteristic: cost, performance and sustainability findings appear as performance efficiency, operations findings as maintainability. This is a convention of the review, not part of the standard, which names neither cost nor sustainability; the pillar stays in each finding's title.

# Business Drivers {#sec-business_drivers}

- Online ordering must stay within its 4-hour tolerance, and the regional failover had not yet done so [@opd-handbook-1-6].
- The December peak hour is about four times the yearly average and the Black Friday peak hour about 12 times; peak season starts in October [@opd-handbook-a-4].
- The head of digital commerce wants no release freeze in the peak season.
- Finance asked why the platform's monthly cost had risen faster than its orders [@opd-assumptions].

# Architectural Approaches {#sec-architectural_approaches}

| Approach | Quality served | Assessment |
| :--- | :--- | :--- |
| Services active-active in three zones, two zones sized for the peak | Reliability | Sound for the services; the zone incident showed paths around them that were not |
| Database standby in another zone; asynchronous replica in the second region | Reliability | Sound; lag below 20 seconds [@opd-handbook-7-5] |
| Warm standby in the second region | Reliability, cost | Sound in shape; oversized and dependent on manual steps |
| Latency budget for checkout | Performance | Sound; not enforced across teams |
| Workload identities, private endpoints, guardrails | Security | Sound; two roles too broad |

: Approaches in use and their assessment {#tbl-approaches}

# Quality Attribute Utility Tree {#sec-quality_attribute_utility_tree}

<!-- utility-tree -->

# Scenarios Analysed {#sec-scenarios_analysed}

The workshop walked through three scenarios in depth.

**UT-01, a zone fails at peak.** The trace of May's incident listed 22 dependencies of checkout, against 14 in the first design review [@opd-handbook-15-3]. The monthly zone test in staging removes cluster nodes and private endpoints in one zone; it does not remove NAT gateways, managed cache nodes or the callback endpoint's backends. The payment provider's callback endpoint, which confirms payments to the platform, still had its backends in zone A. A zone failure would again stop payments being confirmed, even with egress fixed.

**UT-02, the region is lost.** The test of February 2027 took 5 hours 40 minutes: three manual steps and an expired certificate in the second region [@opd-handbook-1-6]. The DNS change has since been replaced by a global entry in front of both regional balancers [@opd-handbook-12-2]. The promotion, the scaling and the traffic steps are still typed by an operator from the runbook, and two second-region quotas had fallen below the primary's peak as the platform grew [@opd-handbook-3-4].

**UT-03, a service is compromised.** Two workload roles, those of the order history and the returns services, could write to every order table. Either service, if compromised, could alter orders it does not own.

# Findings {#sec-findings}

<!-- review-findings -->

<!-- review-summary -->

# Risks and Non-Risks {#sec-risks_and_non_risks}

| Kind | Statement |
| :--- | :--- |
| Risk | Checkout's latency depends on queries added by several teams, each of whose release tests passes alone (AR-16) |
| Risk | Recovery depends on scaling a smaller standby before traffic moves (AR-11, AR-19) |
| Risk | Network paths and managed service nodes can hide a single zone behind three-zone services (AR-01, AR-02) |
| Non-risk | Database replication lag, below 20 seconds, keeps the 5-minute recovery point with room to spare |
| Non-risk | Personal data, backups and logs stay in the two EU regions |
| Non-risk | Notification functions cost a few euros a day and scale without capacity planning [@opd-handbook-5-3] |

: Risks and non-risks {#tbl-risks}

# Risk Themes {#sec-risk_themes}

- **Single zones behind redundancy** (AR-01, AR-02, AR-03) threatens the availability target and the 4-hour tolerance.
- **Recovery by hand** (AR-04, AR-06, AR-19) threatens the 4-hour tolerance.
- **Budgets nobody owns** (AR-12, AR-16) threatens checkout latency and cost per order.

# Sensitivity Points and Trade-offs {#sec-sensitivity_points_and_trade_offs}

- **Standby size** is a trade-off between cost and recovery time. A third of the primary's nodes cuts the standby cluster's node cost by two thirds. The database replica does not shrink and costs about a third as much as the full-size standby nodes, so checkout's recovery capacity cost falls by about half. The runbook must scale the standby before traffic moves [@opd-handbook-4-6].
- **Queries per checkout** are a sensitivity point for latency: at the peak, each query adds load to one primary database whose step has a 150 ms budget [@opd-handbook-2-3].

# Recommendations {#sec-recommendations}

1. Fix the four high findings before the peak season, and verify each in a test, not in a configuration review.
2. Turn three findings into fitness functions in the infrastructure pipeline: **zone spread of every endpoint** (AR-01), **role scope per table** (AR-07) and **automated failover steps** (AR-19) [@opd-handbook-4-6].
3. Run the standby at a third of the primary's nodes, scaled on failover (AR-11) [@opd-handbook-4-6].
4. Attribute transfer charges to flows before the next budget (AR-12).
5. Use this review's template, with the 18 enterprise questions, for every important-service application [@opd-handbook-4-6].

# Action Plan {#sec-action_plan}

| Action | Owner | Due | Status on 30 July 2027 |
| :--- | :--- | :--- | :--- |
| Callback endpoint in three zones; zone spread check | Checkout team lead | 16 July 2027 | Closed |
| Role scope per table; pipeline check | Order team | 16 July 2027 | Closed |
| Smaller standby cluster | Platform team lead | 30 July 2027 | Closed |
| Failover automation, verified in the August test | Cloud and network architect | 31 August 2027 | Mitigated: automated in staging |
| Zone isolation game day, first run | Cloud and network architect | 15 October 2027 | Mitigated: scheduled |
| Queries per checkout | Order team | 31 March 2028 | Accepted for next year |

: Action plan for the high and accepted findings {#tbl-actions}

# Annexes {#sec-annexes}

**The 18 enterprise questions** cover, among others: the business service and its tolerance, the dependencies outside the solution's accounts, the recovery test of the last year, the regions of personal data, the exit path from the provider, the unit cost and its trend, and the runbooks linked from alerts. The template is kept by the design authority.
