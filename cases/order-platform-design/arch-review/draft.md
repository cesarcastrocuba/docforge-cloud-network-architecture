# Architecture Review: Checkout on the Order Platform

*Well-architected review after the first months of production*

2027-07-30
<a id="sec-executive_summary"></a>

# Executive Summary

Checkout has run on the new order platform since October 2026. It takes about 38,000 orders on a normal day and took about 190,000 on Black Friday, and it supports online ordering, whose impact tolerance is 4 hours [1]. In its first months it went through a regional failover test that took 5 hours 40 minutes, an eviction of checkout pods and a zone incident in which card payments failed for 38 minutes [2] [3] [4].

The review used the primary provider's well-architected framework, its serverless lens for the notification functions and the enterprise's 18 questions [1]. It found **24 findings, four of them high**: a payment callback endpoint in one zone, a zone test that missed eight of checkout's dependencies, two workload roles that could write every order table, and failover steps still done by hand.

**Verdict: fit for the next peak once the four high findings are fixed.** By 30 July 2027 two high findings were closed and two were mitigated. Failover automation is to be verified in the August test. The zone isolation game day first runs in mid-October, at the start of the peak season. Three findings became fitness functions. The standby cluster now runs at a third of the primary's size. That cuts its node cost by two thirds. The database replica does not shrink and costs about a third as much as the full-size standby nodes, so checkout's recovery capacity cost falls by about half [1] [5].

One medium finding deserves the sponsor's attention: database queries per checkout have grown from 6 to 11 in eight months, against a budget built on 6 [1]. The order team accepted it for next year's plan.

<a id="tbl-answers"></a>**Table 1.** Answers to the sponsor

| Question the sponsor asked | Answer |
| :--- | :--- |
| Will checkout hold the December peak? | Yes, if the four high findings are closed and the query growth does not continue |
| Is the regional failover now within tolerance? | Not yet proven: the runbook is being automated; the next test is in August |
| Is the platform paying for what it needs? | Mostly. The recovery cluster ran at full production size all year (AR-11), and data transfer, the third-largest cost, is not attributed to flows (AR-12) |

This document follows [SEI Architecture Tradeoff Analysis Method (ATAM)](https://www.sei.cmu.edu/library/atam-method-for-architecture-evaluation/), ISO/IEC/IEEE 42010:2022 and [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-scope_and_method"></a>

# Scope and Method

**Scope.** Checkout from the entry point to the payment session, the order database and its replicas, the payment egress and callback paths, the recovery topology in the second region, and the operations around them. Search, catalogue and the partner APIs were out of scope, except where checkout depends on them.

**Evidence.** Sent to participants a week ahead: the six views of the architecture document, the 31 decision records, the eight months of incidents and cost reports since go-live, and the old service's last year of incidents [1] [5].

**Method.** The primary provider's framework, with its six pillars, its serverless lens for the notification functions, and the 18 enterprise questions that every important-service application answers [6] [1]. Each pillar had an owner who prepared answers and evidence in about half a day. The workshop took one day. A peer architect from the data platform facilitated, so that the design's author was a participant, not the judge [7].

<a id="tbl-pillars"></a>**Table 2.** Findings by pillar [1]

| Pillar | Findings | High | Example of a high finding |
| :--- | :--- | :--- | :--- |
| Reliability | 6 | 2 | Payment provider callback endpoint in one zone |
| Security | 4 | 1 | Two workload roles with write access to all order tables |
| Cost | 5 | 0 | — |
| Performance | 3 | 0 | — |
| Operations | 4 | 1 | Failover runbook steps not automated |
| Sustainability | 2 | 0 | — |

The findings table below files each finding under an ISO/IEC 25010 characteristic: cost, performance and sustainability findings appear as performance efficiency, operations findings as maintainability. This is a convention of the review, not part of the standard, which names neither cost nor sustainability; the pillar stays in each finding's title.

<a id="sec-business_drivers"></a>

# Business Drivers

- Online ordering must stay within its 4-hour tolerance, and the regional failover had not yet done so [2].
- The December peak hour is about four times the yearly average and the Black Friday peak hour about 12 times; peak season starts in October [8].
- The head of digital commerce wants no release freeze in the peak season.
- Finance asked why the platform's monthly cost had risen faster than its orders [5].

<a id="sec-architectural_approaches"></a>

# Architectural Approaches

<a id="tbl-approaches"></a>**Table 3.** Approaches in use and their assessment

| Approach | Quality served | Assessment |
| :--- | :--- | :--- |
| Services active-active in three zones, two zones sized for the peak | Reliability | Sound for the services; the zone incident showed paths around them that were not |
| Database standby in another zone; asynchronous replica in the second region | Reliability | Sound; lag below 20 seconds [9] |
| Warm standby in the second region | Reliability, cost | Sound in shape; oversized and dependent on manual steps |
| Latency budget for checkout | Performance | Sound; not enforced across teams |
| Workload identities, private endpoints, guardrails | Security | Sound; two roles too broad |

<a id="sec-quality_attribute_utility_tree"></a>

# Quality Attribute Utility Tree

<a id="tbl-review-utility-tree"></a>**Table 4.** Quality attribute utility tree

| Quality attribute | Refinement | ID | Scenario | Importance | Difficulty |
| :--- | :--- | :--- | :--- | :---: | :---: |
| **Reliability** | Loss of one zone | UT-01 | A zone of the primary region fails at peak; checkout and payment continue in the other two zones within 5 minutes | H | H |
|  | Loss of the region | UT-02 | The primary region fails; ordering runs in the second region within 4 hours of the decision without manual configuration steps | H | H |
| **Security** | Least privilege | UT-03 | A compromised service can change only the tables it owns | H | M |
| **Performance efficiency** | Checkout at peak | UT-04 | Checkout stays below 800 ms at the 95th percentile at the Black Friday and December peak hours | H | M |
|  | Cost of recovery capacity | UT-05 | The recovery capacity costs no more than the recovery targets need | M | M |
|  | Carbon | UT-07 | Batch work runs when the grid's carbon intensity is low | L | L |
| **Maintainability** | Operability | UT-06 | The on-call engineer finds the runbook and the current deployment from the alert | M | L |

<a id="sec-scenarios_analysed"></a>

# Scenarios Analysed

The workshop walked through three scenarios in depth.

**UT-01, a zone fails at peak.** The trace of May's incident listed 22 dependencies of checkout, against 14 in the first design review [10]. The monthly zone test in staging removes cluster nodes and private endpoints in one zone; it does not remove NAT gateways, managed cache nodes or the callback endpoint's backends. The payment provider's callback endpoint, which confirms payments to the platform, still had its backends in zone A. A zone failure would again stop payments being confirmed, even with egress fixed.

**UT-02, the region is lost.** The test of February 2027 took 5 hours 40 minutes: three manual steps and an expired certificate in the second region [2]. The DNS change has since been replaced by a global entry in front of both regional balancers [11]. The promotion, the scaling and the traffic steps are still typed by an operator from the runbook, and two second-region quotas had fallen below the primary's peak as the platform grew [12].

**UT-03, a service is compromised.** Two workload roles, those of the order history and the returns services, could write to every order table. Either service, if compromised, could alter orders it does not own.

<a id="sec-findings"></a>

# Findings

<a id="tbl-review-findings"></a>**Table 5.** Architecture review findings

| ID | Title | Severity | Quality attribute | Status | Owner | Due | Recommendation |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AR-01 | Payment provider callback endpoint in one zone | High | Reliability | Closed | Checkout team lead | 2027-07-16 | Spread the callback endpoint's backends over three zones and add zone spread of every endpoint as a fitness function |
| AR-02 | Zone test in staging misses 8 of the 22 dependencies the May trace found | High | Reliability | Mitigated | Cloud and network architect | 2027-10-15 | Run a zone isolation game day each quarter that removes network paths and managed service nodes as well as cluster nodes |
| AR-07 | Two workload roles with write access to all order tables | High | Security | Closed | Order team | 2027-07-16 | Scope each workload role to the tables its service owns and check role scope per table in the pipeline |
| AR-19 | Failover runbook steps not automated | High | Maintainability | Mitigated | Cloud and network architect | 2027-08-31 | Automate promotion; scaling and traffic steps and check them with a fitness function |
| AR-03 | Batch scheduler on one virtual machine | Medium | Reliability | Closed | Order team | 2027-07-30 | Move the scheduler to the managed service already chosen after the zone incident |
| AR-04 | Two second-region quotas below the primary's peak after growth | Medium | Reliability | Closed | Platform team lead | 2027-08-31 | Review the 23 listed limits in both regions six weeks before each peak |
| AR-06 | Certificates of the second region tracked apart from the primary's | Medium | Reliability | Closed | Platform team lead | 2027-07-16 | One certificate inventory with expiry alerts for both regions |
| AR-08 | Break-glass accounts last tested nine months ago | Medium | Security | Closed | Security architecture | 2027-07-30 | Test break-glass access every quarter with an alert on use |
| AR-09 | Container images admitted without signature checks | Medium | Security | Open | Platform team lead | 2027-11-30 | Sign released images and admit only signed images in production clusters |
| AR-11 | Recovery cluster sized at full production capacity all year | Medium | Performance efficiency | Closed | Platform team lead | 2027-07-30 | Run the standby at a third of the primary's nodes and scale it on failover |
| AR-12 | Data transfer is the third-largest cost with no flow attributed | Medium | Performance efficiency | Open | Cloud and network architect | 2027-12-17 | Add volumes and charges to the main flows of the network view and change the largest ones |
| AR-16 | Database queries per checkout grew from 6 to 11 | Medium | Performance efficiency | Accepted | Order team | 2028-03-31 | Reduce queries per checkout to the budget's 6 in next year's plan |
| AR-20 | Runbooks not linked from the alerts that need them | Medium | Maintainability | Closed | Platform team lead | 2027-09-30 | Link each alert to its runbook and owner |
| AR-21 | Deployment view drawn by hand differs from the accounts in three places | Medium | Maintainability | Open | Cloud and network architect | 2027-12-17 | Generate the deployment view from infrastructure code each week and compare it with the inventory |
| AR-23 | Batch reports run at peak grid intensity hours | Medium | Performance efficiency | Closed | Order team | 2027-09-30 | Schedule batch reports in low-intensity hours |
| AR-05 | Load balancer health checks test a static page only | Low | Reliability | Open | Platform team lead | 2027-11-30 | Check the checkout path's own dependencies in a deep health check used for regional health |
| AR-10 | Operator elevation lasts eight hours | Low | Security | Closed | Platform team lead | 2027-07-30 | Limit elevation to two hours with renewal |
| AR-13 | Development and staging run at night and at weekends | Low | Performance efficiency | Closed | Platform team lead | 2027-08-31 | Scale non-production node pools to zero outside working hours |
| AR-14 | No commitment covers the database's steady use | Low | Performance efficiency | Open | Finance partner | 2028-02-28 | Buy a commitment for the database's measured base load at the next renewal |
| AR-15 | Log volume grew 70 % in six months | Low | Performance efficiency | Open | Platform team lead | 2027-12-17 | Set retention and sampling per log class |
| AR-17 | Catalogue origin never tested with a cold cache | Low | Performance efficiency | Open | Catalogue team | 2027-11-15 | Load test the origin with the cache emptied before the peak |
| AR-18 | Node scale-up takes about seven minutes | Low | Performance efficiency | Accepted | Platform team lead | 2027-11-15 | Scale in advance for planned peaks; keep reactive scaling for the rest |
| AR-22 | No capacity status in the weekend on-call handover | Low | Maintainability | Closed | Platform team lead | 2027-07-30 | Add quota and capacity status to the Friday handover |
| AR-24 | Carbon per order not reported | Low | Performance efficiency | Closed | Cloud and network architect | 2027-09-30 | Report carbon per order beside cost per order from provider reports |

<a id="tbl-review-summary"></a>**Table 6.** Findings by severity and status

| Severity | Open | Accepted | Mitigated | Closed | Total | Share |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Critical | 0 | 0 | 0 | 0 | 0 | 0.0% |
| High | 0 | 0 | 2 | 2 | 4 | 16.7% |
| Medium | 3 | 1 | 0 | 7 | 11 | 45.8% |
| Low | 4 | 1 | 0 | 4 | 9 | 37.5% |
| **Total** | **7** | **2** | **2** | **13** | **24** | **100.0%** |

<a id="sec-risks_and_non_risks"></a>

# Risks and Non-Risks

<a id="tbl-risks"></a>**Table 7.** Risks and non-risks

| Kind | Statement |
| :--- | :--- |
| Risk | Checkout's latency depends on queries added by several teams, each of whose release tests passes alone (AR-16) |
| Risk | Recovery depends on scaling a smaller standby before traffic moves (AR-11, AR-19) |
| Risk | Network paths and managed service nodes can hide a single zone behind three-zone services (AR-01, AR-02) |
| Non-risk | Database replication lag, below 20 seconds, keeps the 5-minute recovery point with room to spare |
| Non-risk | Personal data, backups and logs stay in the two EU regions |
| Non-risk | Notification functions cost a few euros a day and scale without capacity planning [13] |

<a id="sec-risk_themes"></a>

# Risk Themes

- **Single zones behind redundancy** (AR-01, AR-02, AR-03) threatens the availability target and the 4-hour tolerance.
- **Recovery by hand** (AR-04, AR-06, AR-19) threatens the 4-hour tolerance.
- **Budgets nobody owns** (AR-12, AR-16) threatens checkout latency and cost per order.

<a id="sec-sensitivity_points_and_trade_offs"></a>

# Sensitivity Points and Trade-offs

- **Standby size** is a trade-off between cost and recovery time. A third of the primary's nodes cuts the standby cluster's node cost by two thirds. The database replica does not shrink and costs about a third as much as the full-size standby nodes, so checkout's recovery capacity cost falls by about half. The runbook must scale the standby before traffic moves [1].
- **Queries per checkout** are a sensitivity point for latency: at the peak, each query adds load to one primary database whose step has a 150 ms budget [14].

<a id="sec-recommendations"></a>

# Recommendations

1. Fix the four high findings before the peak season, and verify each in a test, not in a configuration review.
2. Turn three findings into fitness functions in the infrastructure pipeline: **zone spread of every endpoint** (AR-01), **role scope per table** (AR-07) and **automated failover steps** (AR-19) [1].
3. Run the standby at a third of the primary's nodes, scaled on failover (AR-11) [1].
4. Attribute transfer charges to flows before the next budget (AR-12).
5. Use this review's template, with the 18 enterprise questions, for every important-service application [1].

<a id="sec-action_plan"></a>

# Action Plan

<a id="tbl-actions"></a>**Table 8.** Action plan for the high and accepted findings

| Action | Owner | Due | Status on 30 July 2027 |
| :--- | :--- | :--- | :--- |
| Callback endpoint in three zones; zone spread check | Checkout team lead | 16 July 2027 | Closed |
| Role scope per table; pipeline check | Order team | 16 July 2027 | Closed |
| Smaller standby cluster | Platform team lead | 30 July 2027 | Closed |
| Failover automation, verified in the August test | Cloud and network architect | 31 August 2027 | Mitigated: automated in staging |
| Zone isolation game day, first run | Cloud and network architect | 15 October 2027 | Mitigated: scheduled |
| Queries per checkout | Order team | 31 March 2028 | Accepted for next year |

<a id="sec-annexes"></a>

# Annexes

**The 18 enterprise questions** cover, among others: the business service and its tolerance, the dependencies outside the solution's accounts, the recovery test of the last year, the regions of personal data, the exit path from the provider, the unit cost and its trend, and the runbooks linked from alerts. The template is kept by the design authority.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 4.6: Worked Example — Reviewing the Checkout Platform*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch04-reference-architectures-and-well-architected-reviews.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 1.6: Worked Example — The Infrastructure Design of the New Order Platform*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch01-cloud-and-network-architecture-foundations.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 6.6: Worked Example — One Cluster per Team or One per Environment*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch06-kubernetes-platform-architecture.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 15.6: Worked Example — Finding the Single Zone in a Multi-Zone Design*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch15-availability-and-multi-zone.qmd
5. DocForge cloud and network architecture examples (2026). *The infrastructure design of the new order platform, and a sign-in that lived in one region: illustrative assumptions (cases/order-platform-design/assumptions.yaml)*.
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 4.2: The Well-Architected Frameworks*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch04-reference-architectures-and-well-architected-reviews.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 4.3: Running a Well-Architected Review*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch04-reference-architectures-and-well-architected-reviews.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Appendix A.4: Canonical Facts*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/appendices/appendix-a-worked-solution-cases.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 7.5: State during Failover*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch07-storage-and-stateful-workloads.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 15.3: Hidden Dependencies*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch15-availability-and-multi-zone.qmd
11. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 12.2: Global Load Balancing and Failover*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch12-load-balancing.qmd
12. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 3.4: Service Limits and Quotas*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch03-cloud-service-models-and-building-blocks.qmd
13. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 5.3: Serverless Functions*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch05-choosing-compute.qmd
14. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 2.3: Latency Budgets*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch02-infrastructure-requirements.qmd
