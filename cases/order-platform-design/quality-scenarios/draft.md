---
title: "Quality Scenarios: Order Platform Infrastructure"
subtitle: "Fourteen targets, each with a test, and what the first year did to them"
doc_type: "quality-scenarios"
system: "Order platform in two EU regions"
version: "1.1.0"
status: "Approved"
owner: "Cloud and network architect, order platform"
language: "en"
date: "2028-01-21"
diagram_style: classic
data:
  scenarios: "data/scenarios.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Cloud and network architect, order platform"
  reviewers:
    - "Head of digital commerce"
    - "Platform team lead"
    - "Data architect, order platform"
    - "Finance partner"
  approvers:
    - "Design authority"
  history:
    - version: "1.0.0"
      date: "2026-04-10"
      author: "Cloud and network architect, order platform"
      changes: "Fourteen scenarios from the requirements page, each with its test"
    - version: "1.1.0"
      date: "2028-01-21"
      author: "Cloud and network architect, order platform"
      changes: "Results from go-live to December 2027, the first peak and QS-12 included; QS-03 measured in production after the December 2027 regression; QS-04 tested with the full dependency trace; QS-06 measured from the decision"
---

# Business Drivers {#sec-business_drivers}

Online ordering is an important business service with an impact tolerance of 4 hours [@opd-handbook-1-6]. The platform takes about 38,000 orders on a normal day and about 190,000 on Black Friday, and the December peak hour is about four times the yearly average; the Black Friday peak hour is about 12 times [@opd-handbook-4-6] [@opd-handbook-a-4]. Each order costs about nine service calls and four database writes, so the load model starts from orders, not from servers [@opd-handbook-2-2].

The requirements page of the design listed 14 quality targets on one page: availability, recovery points and times, checkout response, residency and cost per order among them [@opd-handbook-2-1]. Each target named its source and its test [@opd-handbook-2-5]. This document states them as scenarios, so that a test can decide whether each holds.

<!-- standards -->

## Where the targets come from {#sec-target_sources}

| Target | Source |
| :--- | :--- |
| 99.9 % a month, measured from the customer's side | Head of digital commerce, from the revenue of a lost hour at peak [@opd-handbook-2-1] |
| RPO 5 minutes, RTO 1 hour after database corruption | Data architecture of the order platform [@opd-handbook-1-6] |
| RPO 5 minutes, RTO 4 hours for a regional failure | Impact tolerance of online ordering [@opd-handbook-16-1] |
| RTO 24 hours after a destructive attack such as ransomware | Recovery objectives per scenario [@opd-handbook-16-1] |
| Checkout below 800 ms at the 95th percentile | Conversion studies of the web shop team [@opd-handbook-2-1] |
| Personal data, backups and logs in the two EU regions | Data protection officer [@opd-handbook-2-4] |
| Cost per order | Finance partner [@opd-handbook-2-1] [@opd-assumptions] |

: Sources of the targets {#tbl-sources}

## The latency budget {#sec-budget}

Checkout's 800 ms are divided among the path: 80 ms to reach the entry point, 20 ms for entry and load balancing, 400 ms for services, 150 ms for the database and 150 ms for payment calls [@opd-handbook-2-3]. The budget is what makes QS-02 testable piece by piece: a release that adds a database query shows up in QS-03 before it shows up at the customer. The first test of the design put the database step at 310 ms, from 14 queries per checkout; the team cut them to 6 before go-live [@opd-handbook-2-3].

# Utility Tree {#sec-utility_tree}

Fourteen scenarios sit under four characteristics. Three are rated high in both importance and difficulty: checkout at the Black Friday and December peaks, the loss of a zone and the loss of the region. The database step that the budget depends on is rated high in importance since version 1.1.

<!-- utility-tree -->

# Quality Attribute Scenarios {#sec-scenarios}

The scenarios are written for the infrastructure. The order services' own behaviour under load, and the data stores' guarantees, are stated in the software and data architecture documents of the platform.

<!-- scenario-catalog -->

# Results from Go-Live to December 2027 {#sec-results}

| Scenario | Target | Result | Met |
| :--- | :--- | :--- | :--- |
| QS-06 Loss of the primary region | Ordering back within 4 hours | 5 hours 40 minutes in the first production test, February 2027: three manual steps and an expired certificate [@opd-handbook-1-6] | **No** |
| QS-06, second test | Same | 1 hour 50 minutes from the decision, August 2027, after the runbook steps were automated and a global entry replaced the DNS change; moving all checkout traffic at once caused 12 minutes of errors for about a fifth of customers [@opd-handbook-12-6] [@opd-handbook-16-5] | Yes |
| QS-02, first peak | 800 ms | 690 ms at the Black Friday 2026 peak hour, with 6 queries per checkout [@opd-assumptions] | Yes |
| QS-01 Availability | 99.9 % a month | Met every month; the February 2027 failover test ran in a planned window, excluded from the measure. The eviction of checkout pods in March 2027 (25 minutes) and the zone incident of May 2027 used most of their months' error budgets [@opd-handbook-6-6] [@opd-handbook-15-6] [@opd-assumptions] | Yes |
| QS-04 Loss of one zone | Checkout back within 5 minutes | Card payments failed for 38 minutes in the zone incident of May 2027: payment egress used a NAT gateway in one zone [@opd-handbook-15-6] | **No** |
| QS-02, second December | 800 ms | 1.4 seconds at the December 2027 peak [@opd-handbook-4-6] | **No** |
| QS-03 Database step | 150 ms, 6 queries | 380 ms; queries per checkout had grown from 6 to 11 [@opd-handbook-4-6] | **No** |
| QS-05 Corrupted database | 1 hour | Met in each monthly restore test [@opd-assumptions] | Yes |
| QS-11 Sign-in from the second region | Sign-in succeeds from the second region | Met: no failed synthetic sign-in outside the tests; sign-in worked in both regional tests [@opd-assumptions] | Yes |
| QS-12 Cost per order | Below EUR 0.40 | EUR 0.43 at the yearly average volume, with 96 % of cost allocated; the full-size standby cluster (AR-11) and unattributed transfer charges (AR-12) explain most of the gap [@opd-assumptions] | **No** |

: Results from go-live to December 2027 [@opd-assumptions] {#tbl-results}

Two of the misses were found by events rather than tests. The zone incident and the December regression each had a scenario and a test, but the test did not see the path that failed: the zone test in staging removed nodes and endpoints, not the NAT gateway; the release tests counted queries in the checkout service that changed, not in the services it called. Version 1.1 changes the tests, not the targets.

## Why QS-03 missed {#sec-qs03}

The review of July 2027 found that queries per checkout had grown from 6 to 11, rated it medium and left it for the following year [@opd-handbook-4-6]. Each new query came from a different team's release, and each release test passed, because the test measured the checkout service alone at normal load. At the December peak the database step took 380 ms against its 150 ms budget, and checkout rose to 1.4 seconds [@opd-handbook-4-6]. The query work was moved forward, and query count per checkout became an operational fitness function, measured in production from version 1.1 [@opd-handbook-4-6].

# Fitness Functions {#sec-fitness_functions}

Three tests run before every release, five run monthly, and six are monitored continuously with alerts to the on-call team [@opd-handbook-2-5]. The nine that run without a person are marked automated; the monthly ones need a decision to start or a person to judge the result.

<!-- fitness-functions -->

# Trade-offs and Sensitivity Points {#sec-tradeoffs}

| Conflict | Rule agreed |
| :--- | :--- |
| Standby capacity against recovery time | The standby cluster runs at a third of the primary's size and is scaled to full size before traffic moves; recovery time includes that scaling [@opd-handbook-4-6] [@opd-handbook-12-6] |
| Availability against cost | Three zones and a warm standby, not active-active regions; the 4-hour tolerance allows it [@opd-handbook-16-2] |
| Release speed against the database budget | Every release may add queries, but the sum is measured; the budget, not the team, decides [@opd-handbook-2-3] |

: Conflicts decided in advance {#tbl-tradeoffs}

The size of the standby cluster is a **sensitivity point**. A third of the primary's nodes cuts the standby cluster's node cost by two thirds. The database replica does not shrink and costs about a third as much as the full-size standby nodes, so checkout's recovery capacity cost falls by about half [@opd-assumptions]. Every node the standby lacks must be added before traffic moves [@opd-handbook-4-6].

# Review and Ownership {#sec-review}

| Scenarios | Owner | Reviewed |
| :--- | :--- | :--- |
| QS-01, QS-13 | Checkout team lead | Monthly with the availability report |
| QS-02, QS-03 | Cloud and network architect | Before each peak and after it |
| QS-04, QS-06, QS-11 | Cloud and network architect | After every test and every incident |
| QS-05, QS-07 | Data architect, order platform | Monthly with the restore test |
| QS-08 | Platform team lead | Monthly and six weeks before each peak |
| QS-09, QS-10, QS-14 | Platform team lead | Quarterly |
| QS-12 | Finance partner | Monthly |

: Owners of the scenarios {#tbl-review}

Every incident is read against the scenarios. When a scenario existed and its test passed, the test is changed within a month.
