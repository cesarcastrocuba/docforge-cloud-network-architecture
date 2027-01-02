# Incident Postmortem: Black Friday Payments and the NAT Ports

*A new connection for every payment call, and a load test that never left the cluster*

2028-12-08
<a id="sec-summary"></a>

# Summary

At 09:40 on Black Friday, Friday 24 November 2028, the NAT port alert fired at 85 %, and payment calls began timing out. About 2 % of payment attempts failed for 25 minutes [1] [2]. The payment adapter opened a new connection for each call, and every connection to the payment provider used a port on the NAT gateway of its zone. The load test had stubbed the provider, so egress was never tested [1].

Operators added two NAT addresses per zone, and the errors stopped. The payment adapter gained a connection pool the following week. Checkout stayed at 620 ms at the 95th percentile on Black Friday [1].

<a id="tbl-postmortem-metrics"></a>**Table 1.** Incident metrics

| Metric | Interval | Duration |
| :--- | :--- | ---: |
| Time to detect | Started → Detected | 0m |
| Time to mitigate | Detected → Mitigated | 25m |
| Time to resolve | Mitigated → Resolved | 6d 55m |
| Total duration | Started → Resolved | 6d 1h 20m |
| Impact duration | Started → Mitigated | 25m |

Mitigation is recorded when payment failures returned to normal; resolution when the payment adapter's connection pool was in production.

This document follows [Google SRE book, chapter 15 and appendix D](https://sre.google/sre-book/postmortem-culture/) and [The Site Reliability Workbook, chapter 10](https://sre.google/workbook/postmortem-culture/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

This review names roles and never people. The regional outage of the next day, Saturday 25 November, has its own review in the enterprise cloud strategy cases; it appears here only where it changed this incident's fixes.

<a id="sec-impact"></a>

# Impact

<a id="tbl-impact"></a>**Table 2.** Impact

| Measure | Value |
| :--- | :--- |
| Payment attempts failed | About 2 % from 09:40 to 10:05, about 1,900 attempts [1] [2] |
| Recovered | About 1,500 succeeded on a retry within the hour [2] |
| Checkout latency | 620 ms at the 95th percentile on Black Friday, against 800 ms [1] |
| Orders on the day | About 212,000, against about 210,000 planned [1] [2] |

About 400 customers did not retry and may have bought elsewhere. That is the cost of the morning.

<a id="sec-contributing_factors"></a>

# Contributing Factors

<a id="tbl-factors"></a>**Table 3.** Factors and the information available

| Factor | What the readiness review assumed | What was true on 24 November |
| :--- | :--- | :--- |
| Load test | Peak plus headroom with one zone removed shows the platform's limits [1] | The provider was stubbed inside the cluster; payment traffic never reached the NAT gateways [1] |
| External calls | Rated low on the provider's written assurance of its capacity [2] | The provider had capacity; the limit was ours, on the path to it |
| Payment adapter | Not reviewed for connections | A new connection for each call, so ports in use grew with the payment rate [1] |
| NAT capacity | Two addresses per zone, sized from the average rate [2] | Each address gives a fixed number of ports to one destination; one provider address took them all at the peak [3] |
| Alerts | NAT ports at 70 % and 85 % [1] | Both fired; the 70 % alert eight minutes earlier was read as expected at the peak [2] |

<a id="fig-ports"></a>

![For each card payment the payment adapter opens a new connection to the provider, which takes a port on the NAT gateway of its zone. At the peak payment rate the ports in use reach 85 % and new connections time out. Operators add two NAT addresses per zone, which doubles the ports, and the calls succeed again. A week later the adapter reuses pooled connections.](draft_files/diagram-1.svg)

Figure 1. Sequence diagram: How the payment calls ran out of NAT ports

<a id="sec-root_causes"></a>

# Root Causes

**A connection per call through a shared limit.** A service that calls a provider through NAT and opens a new connection each time uses ports in proportion to its call rate, and ports to one destination are limited by the addresses behind the gateway [3]. The adapter had always done this; at the rates of an ordinary day, two addresses per zone were plenty.

**A load test that stopped at the cluster's edge.** A load test that stubs external services tests only part of the path; the network, egress and providers are often where limits hide [4]. The stub answered from inside the cluster, so the test exercised everything except the path that failed [1].

**A risk rated by the wrong question.** The readiness review asked whether the provider could take the load, got a written yes, and rated the untested calls low. The question that mattered was whether our path to the provider could [2].

<a id="sec-trigger"></a>

# Trigger

The payment rate of Black Friday's busiest hour, about 12 times the yearly average hour, which raised the ports in use on the payment egress path above 85 % at 09:40 [1] [2].

<a id="sec-resolution"></a>

# Resolution

At 09:52 the incident commander approved two more NAT addresses per zone through the infrastructure pipeline; they were in service at 10:03, and payment failures were back to normal at 10:05 [1] [2]. The same change went to the second region at 14:00. The payment adapter's connection pool waited for the following week: the code freeze held, and the platform ran in the second region from Saturday until failback on 29 November [1] [2]. The pool went into production on Thursday 30 November.

<a id="sec-detection"></a>

# Detection

The NAT port alert worked as designed. It fired at 70 % at 09:32 and at 85 % at 09:40, the minute the timeouts began [5] [2]. The 70 % alert was acknowledged as expected at the peak, which it was, without asking which workload was using the ports. Eight minutes were lost there. The payment team linked the timeouts to the gateways by 09:44.

<a id="sec-action_items"></a>

# Action Items

<a id="tbl-postmortem-actions"></a>**Table 4.** Action items

| ID and action | Priority and type |
| :--- | :--- |
| BF-01 · Two more NAT addresses per zone for the payment egress path in both regions; verified by ports in use below 50 % at the peak | P0 · Mitigate |
| BF-02 · Payment adapter reuses connections from a pool; verified by new connections per minute in a test at peak rate | P0 · Prevent |
| BF-03 · Load tests call the provider's test environment, so egress is part of every test; verified in the next load test | P1 · Process |
| BF-04 · NAT port capacity in the load model: ports per call path from connection rates at the planned peak | P1 · Prevent |
| BF-05 · Readiness rule: an external call not tested at peak rate is rated high, whatever the supplier's written assurance | P1 · Process |
| BF-06 · Alert on new connections per minute through NAT per workload, below the port alert | P2 · Detect |

<a id="tbl-postmortem-action-owners"></a>**Table 5.** Action ownership

| ID | Owner | Due | Status | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| BF-01 | Platform team lead | 2028-11-24 | Done | PLT-1204 |
| BF-02 | Payment team lead | 2028-12-01 | Done | PAY-388 |
| BF-03 | Cloud and network architect | 2029-03-31 | Open | PLT-1211 |
| BF-04 | Cloud and network architect | 2029-02-28 | Open | PLT-1212 |
| BF-05 | Cloud and network architect | 2028-12-15 | Open | PLT-1213 |
| BF-06 | Platform team | 2029-01-31 | Open | PLT-1214 |

<a id="sec-lessons_learned"></a>

# Lessons Learned

<a id="sec-went_well"></a>

## What went well

- The NAT port alert existed, fired at both thresholds and pointed at the right component.
- Adding addresses was one pipeline change, made in 11 minutes, during the peak.
- The change went to the second region the same afternoon; when online ordering moved there on Saturday, its NAT gateways already had the added addresses.

<a id="sec-went_wrong"></a>

## What went wrong

- The load test passed at 1.5 times the peak without ever reaching the NAT gateways.
- The readiness review rated the untested external calls low on a supplier's assurance about the supplier's side.
- The 70 % alert was acknowledged without a look at who was using the ports.

<a id="sec-got_lucky"></a>

## Where we got lucky

- Payments failed for about 2 % of attempts, not all of them, and most customers retried.
- Had the addresses been added only in the primary region, Saturday's failover would have met the same limit in the second.

<a id="sec-timeline"></a>

# Timeline

<a id="tbl-postmortem-timeline"></a>**Table 6.** Incident timeline

| Offset and time | Event | Source |
| :--- | :--- | :--- |
| -15:40 2028-11-23 18:00+01:00 | Capacity raised to plan plus 50 % headroom; standby cluster in the second region pre-scaled to half the primary | Change record |
| -9:40 00:00+01:00 | Black Friday sale opens | Sale plan |
| -0:25 09:15+01:00 | Order rate passes the year's highest hour; NAT ports in use on the payment egress path at 60 % | NAT metrics |
| -0:08 09:32+01:00 | NAT port alert at 70 % in zones A and C; acknowledged as expected at the peak | Alerting |
| +0:00 09:40+01:00 | NAT port alert at 85 %; payment calls begin timing out | Alerting |
| +0:04 09:44+01:00 | Payment failure rate about 2 %; the payment team links the timeouts to connections refused at the NAT gateways | Payment dashboard |
| +0:12 09:52+01:00 | Incident commander approves two more NAT addresses per zone through the infrastructure pipeline | Incident channel |
| +0:23 10:03+01:00 | The added addresses are in service in the primary region; ports in use fall to about 45 % | NAT metrics |
| +0:25 10:05+01:00 | Payment failure rate back to normal | Payment dashboard |
| +4:20 14:00+01:00 | The same change applied in the second region | Change record |
| +24:32 2028-11-25 10:12+01:00 | Primary region partly fails; online ordering moves to the second region (reviewed separately) | Incident record |
| +112:50 2028-11-29 02:30+01:00 | Failback to the primary region complete | Change record |
| +145:20 2028-11-30 11:00+01:00 | Payment adapter released with a connection pool; new connections per minute fall by about 95 % | Release log |

<a id="sec-supporting_information"></a>

# Supporting Information

- *Production Readiness Review: The Order Platform for the Peak Week of 2028*: the plan, the load test and item RE-04.
- The NAT metrics per zone and the payment adapter's connection counts for 24 November are kept with the incident record.
- Later load tests use the provider's test environment, so egress is part of every test [1]; action BF-03 tracks the first one.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 17.6: Worked Example — Peak Week Capacity for the Web Shop*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch17-performance-capacity-and-observability.qmd
2. DocForge cloud and network architecture examples (2026). *Halving the transfer bill and getting through Black Friday, where the network hides its costs and limits: illustrative assumptions (cases/peak-and-transfer/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 17.3: Network Latency and Throughput*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch17-performance-capacity-and-observability.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 17.1: Sizing and Load Models*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch17-performance-capacity-and-observability.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 17.4: What to Measure in Infrastructure*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch17-performance-capacity-and-observability.qmd
