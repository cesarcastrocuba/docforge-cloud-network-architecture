# Quality Scenarios: Order Platform Infrastructure

*Fourteen targets, each with a test, and what the first year did to them*

2028-01-21
<a id="sec-business_drivers"></a>

# Business Drivers

Online ordering is an important business service with an impact tolerance of 4 hours [1]. The platform takes about 38,000 orders on a normal day and about 190,000 on Black Friday, and the December peak hour is about four times the yearly average; the Black Friday peak hour is about 12 times [2] [3]. Each order costs about nine service calls and four database writes, so the load model starts from orders, not from servers [4].

The requirements page of the design listed 14 quality targets on one page: availability, recovery points and times, checkout response, residency and cost per order among them [5]. Each target named its source and its test [6]. This document states them as scenarios, so that a test can decide whether each holds.

This document follows [ISO/IEC 25010:2023, Product quality model](https://www.iso.org/standard/78176.html), [SEI ATAM utility tree (CMU/SEI-2000-TR-004) and Quality Attribute Workshop (CMU/SEI-2003-TR-016)](https://www.sei.cmu.edu/library/) and Bass, Clements and Kazman, Software Architecture in Practice, 4th edition (2021). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-target_sources"></a>

## Where the targets come from

<a id="tbl-sources"></a>**Table 1.** Sources of the targets

| Target | Source |
| :--- | :--- |
| 99.9 % a month, measured from the customer's side | Head of digital commerce, from the revenue of a lost hour at peak [5] |
| RPO 5 minutes, RTO 1 hour after database corruption | Data architecture of the order platform [1] |
| RPO 5 minutes, RTO 4 hours for a regional failure | Impact tolerance of online ordering [7] |
| RTO 24 hours after a destructive attack such as ransomware | Recovery objectives per scenario [7] |
| Checkout below 800 ms at the 95th percentile | Conversion studies of the web shop team [5] |
| Personal data, backups and logs in the two EU regions | Data protection officer [8] |
| Cost per order | Finance partner [5] [9] |

<a id="sec-budget"></a>

## The latency budget

Checkout's 800 ms are divided among the path: 80 ms to reach the entry point, 20 ms for entry and load balancing, 400 ms for services, 150 ms for the database and 150 ms for payment calls [10]. The budget is what makes QS-02 testable piece by piece: a release that adds a database query shows up in QS-03 before it shows up at the customer. The first test of the design put the database step at 310 ms, from 14 queries per checkout; the team cut them to 6 before go-live [10].

<a id="sec-utility_tree"></a>

# Utility Tree

Fourteen scenarios sit under four characteristics. Three are rated high in both importance and difficulty: checkout at the Black Friday and December peaks, the loss of a zone and the loss of the region. The database step that the budget depends on is rated high in importance since version 1.1.

<a id="tbl-utility-tree"></a>**Table 2.** Utility tree (importance, difficulty)

| Attribute | Refinement | ID | Scenario | Rating |
| :--- | :--- | :--- | :--- | :--- |
| **Performance efficiency** | Checkout at the peak | QS-02 | Checkouts at the Black Friday peak hour of about 12 times the yearly average and at the December peak hour of about four times → Each checkout returns the payment page → 95th percentile below 800 ms at every peak hour | (H,H) |
|   | Cost per order | QS-12 | A month closes → Cost per order is reported → Below EUR 0.40 at the yearly average volume; at least 95 % of cost allocated | (M,M) |
|   | Database step of checkout | QS-03 | One checkout writes the order → The order is committed → 95th percentile below 150 ms with at most 6 queries per checkout | (H,M) |
|   | Room to scale | QS-08 | A promotion doubles traffic within an hour → Capacity is added → Quotas at least 1.5 times the planned peak in both regions; nodes added within 10 minutes | (M,M) |
| **Reliability** | Availability from the customer's side | QS-01 | Customers start checkouts → Checkouts complete → 99.9 % of started checkouts succeed in a calendar month | (H,M) |
|   | Corrupted database | QS-05 | Order data is corrupted → The database is restored to a point before the corruption → Restored within 1 hour with at most 5 minutes of data lost | (H,M) |
|   | Loss of one zone | QS-04 | One zone of the primary region fails → Traffic and writes continue in the other two zones → No committed order lost and checkout back within 5 minutes | (H,H) |
|   | Loss of the primary region | QS-06 | The primary region fails → Ordering runs in the second region → Ordering back within 4 hours of the decision with at most 5 minutes of data lost | (H,H) |
|   | Replica in step | QS-07 | Orders are written → Changes reach the replica → Lag below 20 seconds in normal running; alert above 1 minute | (M,L) |
|   | Sign-in from the second region | QS-11 | Customers sign in while the primary region is unavailable → Sign-in works → Synthetic sign-in from the second region succeeds every 5 minutes | (H,M) |
|   | Slow payment provider | QS-13 | The provider answers slowly or not at all → Checkout stops waiting and offers a retry → No checkout waits more than 2 seconds for the provider; alert when 1 % of calls exceed 150 ms | (M,M) |
| **Security** | Private by default | QS-09 | An infrastructure change is proposed → The change is checked before it is applied → No public database; storage or instance address reaches production; 0 exceptions without an end date | (H,L) |
|   | Residency | QS-10 | Personal data is stored or copied → Data stays in the two EU regions → 100 % of resources holding personal data in the two EU regions | (M,L) |
| **Maintainability** | Infrastructure as described | QS-14 | A resource is changed outside the pipeline → The drift is detected → Drift reported within 24 hours; 0 unreviewed drift older than a week | (M,L) |

<a id="sec-scenarios"></a>

# Quality Attribute Scenarios

The scenarios are written for the infrastructure. The order services' own behaviour under load, and the data stores' guarantees, are stated in the software and data architecture documents of the platform.

<a id="tbl-scenario-stimulus"></a>**Table 3.** Scenarios: source, stimulus, artifact and environment

| ID | Source | Stimulus | Artifact | Environment |
| :--- | :--- | :--- | :--- | :--- |
| QS-02 | Customers | Checkouts at the Black Friday peak hour of about 12 times the yearly average and at the December peak hour of about four times | Checkout path from the entry point to the payment session | Black Friday and December peaks |
| QS-04 | Provider | One zone of the primary region fails | Order platform | Normal trading |
| QS-06 | Provider | The primary region fails | Order platform with its warm standby | Normal trading |
| QS-01 | Customers | Customers start checkouts | Order platform in the primary region | Any hour |
| QS-03 | Checkout service | One checkout writes the order | Order database through the proxy | December peak |
| QS-05 | Operator or software fault | Order data is corrupted | Order database | Any hour |
| QS-11 | Customers | Customers sign in while the primary region is unavailable | Customer identity service in the second region | Regional failover |
| QS-09 | Pipeline | An infrastructure change is proposed | Solution accounts of the platform | Any change |
| QS-08 | Marketing | A promotion doubles traffic within an hour | Clusters and managed services in both regions | Promotion or peak |
| QS-12 | Finance partner | A month closes | Accounts and tags of the platform | Month end |
| QS-13 | Payment provider | The provider answers slowly or not at all | Checkout service | Peak or normal trading |
| QS-07 | Order database | Orders are written | Replica in the second region | Any hour |
| QS-10 | Auditor | Personal data is stored or copied | Databases; backups; logs; replicas | Any hour |
| QS-14 | Engineer | A resource is changed outside the pipeline | Production accounts | Any hour |

<a id="tbl-scenario-response"></a>**Table 4.** Scenarios: response and response measure

| ID | Response | Response measure | Rating |
| :--- | :--- | :--- | :--- |
| QS-02 | Each checkout returns the payment page | 95th percentile below 800 ms at every peak hour | (H,H) |
| QS-04 | Traffic and writes continue in the other two zones | No committed order lost and checkout back within 5 minutes | (H,H) |
| QS-06 | Ordering runs in the second region | Ordering back within 4 hours of the decision with at most 5 minutes of data lost | (H,H) |
| QS-01 | Checkouts complete | 99.9 % of started checkouts succeed in a calendar month | (H,M) |
| QS-03 | The order is committed | 95th percentile below 150 ms with at most 6 queries per checkout | (H,M) |
| QS-05 | The database is restored to a point before the corruption | Restored within 1 hour with at most 5 minutes of data lost | (H,M) |
| QS-11 | Sign-in works | Synthetic sign-in from the second region succeeds every 5 minutes | (H,M) |
| QS-09 | The change is checked before it is applied | No public database; storage or instance address reaches production; 0 exceptions without an end date | (H,L) |
| QS-08 | Capacity is added | Quotas at least 1.5 times the planned peak in both regions; nodes added within 10 minutes | (M,M) |
| QS-12 | Cost per order is reported | Below EUR 0.40 at the yearly average volume; at least 95 % of cost allocated | (M,M) |
| QS-13 | Checkout stops waiting and offers a retry | No checkout waits more than 2 seconds for the provider; alert when 1 % of calls exceed 150 ms | (M,M) |
| QS-07 | Changes reach the replica | Lag below 20 seconds in normal running; alert above 1 minute | (M,L) |
| QS-10 | Data stays in the two EU regions | 100 % of resources holding personal data in the two EU regions | (M,L) |
| QS-14 | The drift is detected | Drift reported within 24 hours; 0 unreviewed drift older than a week | (M,L) |

<a id="sec-results"></a>

# Results from Go-Live to December 2027

<a id="tbl-results"></a>**Table 5.** Results from go-live to December 2027 [9]

| Scenario | Target | Result | Met |
| :--- | :--- | :--- | :--- |
| QS-06 Loss of the primary region | Ordering back within 4 hours | 5 hours 40 minutes in the first production test, February 2027: three manual steps and an expired certificate [1] | **No** |
| QS-06, second test | Same | 1 hour 50 minutes from the decision, August 2027, after the runbook steps were automated and a global entry replaced the DNS change; moving all checkout traffic at once caused 12 minutes of errors for about a fifth of customers [11] [12] | Yes |
| QS-02, first peak | 800 ms | 690 ms at the Black Friday 2026 peak hour, with 6 queries per checkout [9] | Yes |
| QS-01 Availability | 99.9 % a month | Met every month; the February 2027 failover test ran in a planned window, excluded from the measure. The eviction of checkout pods in March 2027 (25 minutes) and the zone incident of May 2027 used most of their months' error budgets [13] [14] [9] | Yes |
| QS-04 Loss of one zone | Checkout back within 5 minutes | Card payments failed for 38 minutes in the zone incident of May 2027: payment egress used a NAT gateway in one zone [14] | **No** |
| QS-02, second December | 800 ms | 1.4 seconds at the December 2027 peak [2] | **No** |
| QS-03 Database step | 150 ms, 6 queries | 380 ms; queries per checkout had grown from 6 to 11 [2] | **No** |
| QS-05 Corrupted database | 1 hour | Met in each monthly restore test [9] | Yes |
| QS-11 Sign-in from the second region | Sign-in succeeds from the second region | Met: no failed synthetic sign-in outside the tests; sign-in worked in both regional tests [9] | Yes |
| QS-12 Cost per order | Below EUR 0.40 | EUR 0.43 at the yearly average volume, with 96 % of cost allocated; the full-size standby cluster (AR-11) and unattributed transfer charges (AR-12) explain most of the gap [9] | **No** |

Two of the misses were found by events rather than tests. The zone incident and the December regression each had a scenario and a test, but the test did not see the path that failed: the zone test in staging removed nodes and endpoints, not the NAT gateway; the release tests counted queries in the checkout service that changed, not in the services it called. Version 1.1 changes the tests, not the targets.

<a id="sec-qs03"></a>

## Why QS-03 missed

The review of July 2027 found that queries per checkout had grown from 6 to 11, rated it medium and left it for the following year [2]. Each new query came from a different team's release, and each release test passed, because the test measured the checkout service alone at normal load. At the December peak the database step took 380 ms against its 150 ms budget, and checkout rose to 1.4 seconds [2]. The query work was moved forward, and query count per checkout became an operational fitness function, measured in production from version 1.1 [2].

<a id="sec-fitness_functions"></a>

# Fitness Functions

Three tests run before every release, five run monthly, and six are monitored continuously with alerts to the on-call team [6]. The nine that run without a person are marked automated; the monthly ones need a decision to start or a person to judge the result.

<a id="tbl-fitness-functions"></a>**Table 6.** Fitness functions

| ID | Fitness function | Automated | Measure it protects |
| :--- | :--- | :--- | :--- |
| QS-02 | Load test of the checkout path at the peak mix before every release that changes it | Yes | 95th percentile below 800 ms at every peak hour |
| QS-04 | Monthly zone test in staging with one zone's nodes and endpoints removed | No | No committed order lost and checkout back within 5 minutes |
| QS-06 | Monthly runbook rehearsal in staging; full regional failover in production twice a year outside peak | No | Ordering back within 4 hours of the decision with at most 5 minutes of data lost |
| QS-01 | Success rate of real checkouts and a synthetic checkout every minute from three countries with an alert to the on-call team | Yes | 99.9 % of started checkouts succeed in a calendar month |
| QS-03 | Query count per checkout in every release test; since version 1.1 also measured in production with a warning above 6 | Yes | 95th percentile below 150 ms with at most 6 queries per checkout |
| QS-05 | Monthly restore test in staging owned by the solution team with the application reading the restored data | No | Restored within 1 hour with at most 5 minutes of data lost |
| QS-11 | Synthetic sign-in from the second region every 5 minutes with an alert | Yes | Synthetic sign-in from the second region succeeds every 5 minutes |
| QS-09 | Policy check in the infrastructure pipeline that blocks the change | Yes | No public database; storage or instance address reaches production; 0 exceptions without an end date |
| QS-08 | Monthly review of the 23 listed limits against the next peak plan | No | Quotas at least 1.5 times the planned peak in both regions; nodes added within 10 minutes |
| QS-12 | Monthly cost report by account and tag reviewed by the architect and the finance partner | No | Below EUR 0.40 at the yearly average volume; at least 95 % of cost allocated |
| QS-13 | Payment call latency and error metrics with an alert | Yes | No checkout waits more than 2 seconds for the provider; alert when 1 % of calls exceed 150 ms |
| QS-07 | Replication lag metric with an alert to the on-call team | Yes | Lag below 20 seconds in normal running; alert above 1 minute |
| QS-10 | Continuous policy evaluation of resource locations with a report to the data protection officer | Yes | 100 % of resources holding personal data in the two EU regions |
| QS-14 | Daily comparison of infrastructure code with the deployed resources | Yes | Drift reported within 24 hours; 0 unreviewed drift older than a week |

<a id="sec-tradeoffs"></a>

# Trade-offs and Sensitivity Points

<a id="tbl-tradeoffs"></a>**Table 7.** Conflicts decided in advance

| Conflict | Rule agreed |
| :--- | :--- |
| Standby capacity against recovery time | The standby cluster runs at a third of the primary's size and is scaled to full size before traffic moves; recovery time includes that scaling [2] [11] |
| Availability against cost | Three zones and a warm standby, not active-active regions; the 4-hour tolerance allows it [15] |
| Release speed against the database budget | Every release may add queries, but the sum is measured; the budget, not the team, decides [10] |

The size of the standby cluster is a **sensitivity point**. A third of the primary's nodes cuts the standby cluster's node cost by two thirds. The database replica does not shrink and costs about a third as much as the full-size standby nodes, so checkout's recovery capacity cost falls by about half [9]. Every node the standby lacks must be added before traffic moves [2].

<a id="sec-review"></a>

# Review and Ownership

<a id="tbl-review"></a>**Table 8.** Owners of the scenarios

| Scenarios | Owner | Reviewed |
| :--- | :--- | :--- |
| QS-01, QS-13 | Checkout team lead | Monthly with the availability report |
| QS-02, QS-03 | Cloud and network architect | Before each peak and after it |
| QS-04, QS-06, QS-11 | Cloud and network architect | After every test and every incident |
| QS-05, QS-07 | Data architect, order platform | Monthly with the restore test |
| QS-08 | Platform team lead | Monthly and six weeks before each peak |
| QS-09, QS-10, QS-14 | Platform team lead | Quarterly |
| QS-12 | Finance partner | Monthly |

Every incident is read against the scenarios. When a scenario existed and its test passed, the test is changed within a month.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 1.6: Worked Example — The Infrastructure Design of the New Order Platform*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch01-cloud-and-network-architecture-foundations.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 4.6: Worked Example — Reviewing the Checkout Platform*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch04-reference-architectures-and-well-architected-reviews.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Appendix A.4: Canonical Facts*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/appendices/appendix-a-worked-solution-cases.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 2.2: Capacity and Growth*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch02-infrastructure-requirements.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 2.1: Quality Attributes of Infrastructure*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch02-infrastructure-requirements.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 2.5: Turning Requirements into Tests*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch02-infrastructure-requirements.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 16.1: Recovery Objectives in Design*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch16-disaster-recovery-and-multi-region.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 2.4: Compliance and Residency Requirements*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch02-infrastructure-requirements.qmd
9. DocForge cloud and network architecture examples (2026). *The infrastructure design of the new order platform, and a sign-in that lived in one region: illustrative assumptions (cases/order-platform-design/assumptions.yaml)*.
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 2.3: Latency Budgets*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch02-infrastructure-requirements.qmd
11. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 12.6: Worked Example — Shifting Checkout Traffic between Regions*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch12-load-balancing.qmd
12. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 16.5: Testing Recovery*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch16-disaster-recovery-and-multi-region.qmd
13. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 6.6: Worked Example — One Cluster per Team or One per Environment*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch06-kubernetes-platform-architecture.qmd
14. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 15.6: Worked Example — Finding the Single Zone in a Multi-Zone Design*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch15-availability-and-multi-zone.qmd
15. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 16.2: Recovery Topologies*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch16-disaster-recovery-and-multi-region.qmd
