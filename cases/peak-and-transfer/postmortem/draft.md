---
title: "Incident Postmortem: Black Friday Payments and the NAT Ports"
subtitle: "A new connection for every payment call, and a load test that never left the cluster"
doc_type: "postmortem"
incident_id: "ORD-2028-41"
service: "Card payments of the order platform in the primary EU region"
severity: "sev2"
status: "final"
authors:
  - "Cloud and network architect, order platform"
  - "Payment team lead"
date: "2028-12-08"
started: "2028-11-24T09:40:00+01:00"
detected: "2028-11-24T09:40:00+01:00"
mitigated: "2028-11-24T10:05:00+01:00"
resolved: "2028-11-30T11:00:00+01:00"
language: "en"
diagram_style: outline
data:
  timeline: "data/timeline.csv"
  actions: "data/actions.csv"
document_control:
  version: "1.0.0"
  status: "Final"
  owner: "Cloud and network architect, order platform"
  reviewers:
    - "Platform team lead"
    - "Checkout team lead"
    - "Head of digital commerce"
  approvers:
    - "Design authority"
---

# Summary {#sec-summary}

At 09:40 on Black Friday, Friday 24 November 2028, the NAT port alert fired at 85 %, and payment calls began timing out. About 2 % of payment attempts failed for 25 minutes [@pt-handbook-17-6] [@pt-assumptions]. The payment adapter opened a new connection for each call, and every connection to the payment provider used a port on the NAT gateway of its zone. The load test had stubbed the provider, so egress was never tested [@pt-handbook-17-6].

Operators added two NAT addresses per zone, and the errors stopped. The payment adapter gained a connection pool the following week. Checkout stayed at 620 ms at the 95th percentile on Black Friday [@pt-handbook-17-6].

<!-- postmortem-metrics -->

Mitigation is recorded when payment failures returned to normal; resolution when the payment adapter's connection pool was in production.

<!-- standards -->

This review names roles and never people. The regional outage of the next day, Saturday 25 November, has its own review in the enterprise cloud strategy cases; it appears here only where it changed this incident's fixes.

# Impact {#sec-impact}

| Measure | Value |
| :--- | :--- |
| Payment attempts failed | About 2 % from 09:40 to 10:05, about 1,900 attempts [@pt-handbook-17-6] [@pt-assumptions] |
| Recovered | About 1,500 succeeded on a retry within the hour [@pt-assumptions] |
| Checkout latency | 620 ms at the 95th percentile on Black Friday, against 800 ms [@pt-handbook-17-6] |
| Orders on the day | About 212,000, against about 210,000 planned [@pt-handbook-17-6] [@pt-assumptions] |

: Impact {#tbl-impact}

About 400 customers did not retry and may have bought elsewhere. That is the cost of the morning.

# Contributing Factors {#sec-contributing_factors}

| Factor | What the readiness review assumed | What was true on 24 November |
| :--- | :--- | :--- |
| Load test | Peak plus headroom with one zone removed shows the platform's limits [@pt-handbook-17-6] | The provider was stubbed inside the cluster; payment traffic never reached the NAT gateways [@pt-handbook-17-6] |
| External calls | Rated low on the provider's written assurance of its capacity [@pt-assumptions] | The provider had capacity; the limit was ours, on the path to it |
| Payment adapter | Not reviewed for connections | A new connection for each call, so ports in use grew with the payment rate [@pt-handbook-17-6] |
| NAT capacity | Two addresses per zone, sized from the average rate [@pt-assumptions] | Each address gives a fixed number of ports to one destination; one provider address took them all at the peak [@pt-handbook-17-3] |
| Alerts | NAT ports at 70 % and 85 % [@pt-handbook-17-6] | Both fired; the 70 % alert eight minutes earlier was read as expected at the peak [@pt-assumptions] |

: Factors and the information available {#tbl-factors}

```diagram
type: sequence
id: fig-ports
title: "How the payment calls ran out of NAT ports"
alt: "For each card payment the payment adapter opens a new connection to the provider, which takes a port on the NAT gateway of its zone. At the peak payment rate the ports in use reach 85 % and new connections time out. Operators add two NAT addresses per zone, which doubles the ports, and the calls succeed again. A week later the adapter reuses pooled connections."
participants:
  - id: adapter
    kind: container
    label: Payment adapter
  - id: nat
    kind: container
    label: NAT gateway, zone A
  - id: psp
    kind: system
    label: Payment provider
  - id: ops
    kind: person
    label: Operators
messages:
  - from: adapter
    to: nat
    label: New connection per payment
  - from: nat
    to: psp
    label: One port per connection
  - from: nat
    to: adapter
    label: Ports at 85 %, timeouts, 09:40
    kind: reply
  - from: ops
    to: nat
    label: Two more addresses, 10:03
  - from: adapter
    to: psp
    label: Pooled connections, 30 November
```

# Root Causes {#sec-root_causes}

**A connection per call through a shared limit.** A service that calls a provider through NAT and opens a new connection each time uses ports in proportion to its call rate, and ports to one destination are limited by the addresses behind the gateway [@pt-handbook-17-3]. The adapter had always done this; at the rates of an ordinary day, two addresses per zone were plenty.

**A load test that stopped at the cluster's edge.** A load test that stubs external services tests only part of the path; the network, egress and providers are often where limits hide [@pt-handbook-17-1]. The stub answered from inside the cluster, so the test exercised everything except the path that failed [@pt-handbook-17-6].

**A risk rated by the wrong question.** The readiness review asked whether the provider could take the load, got a written yes, and rated the untested calls low. The question that mattered was whether our path to the provider could [@pt-assumptions].

# Trigger {#sec-trigger}

The payment rate of Black Friday's busiest hour, about 12 times the yearly average hour, which raised the ports in use on the payment egress path above 85 % at 09:40 [@pt-handbook-17-6] [@pt-assumptions].

# Resolution {#sec-resolution}

At 09:52 the incident commander approved two more NAT addresses per zone through the infrastructure pipeline; they were in service at 10:03, and payment failures were back to normal at 10:05 [@pt-handbook-17-6] [@pt-assumptions]. The same change went to the second region at 14:00. The payment adapter's connection pool waited for the following week: the code freeze held, and the platform ran in the second region from Saturday until failback on 29 November [@pt-handbook-17-6] [@pt-assumptions]. The pool went into production on Thursday 30 November.

# Detection {#sec-detection}

The NAT port alert worked as designed. It fired at 70 % at 09:32 and at 85 % at 09:40, the minute the timeouts began [@pt-handbook-17-4] [@pt-assumptions]. The 70 % alert was acknowledged as expected at the peak, which it was, without asking which workload was using the ports. Eight minutes were lost there. The payment team linked the timeouts to the gateways by 09:44.

# Action Items {#sec-action_items}

<!-- postmortem-actions -->

# Lessons Learned {#sec-lessons_learned}

## What went well {#sec-went_well}

- The NAT port alert existed, fired at both thresholds and pointed at the right component.
- Adding addresses was one pipeline change, made in 11 minutes, during the peak.
- The change went to the second region the same afternoon; when online ordering moved there on Saturday, its NAT gateways already had the added addresses.

## What went wrong {#sec-went_wrong}

- The load test passed at 1.5 times the peak without ever reaching the NAT gateways.
- The readiness review rated the untested external calls low on a supplier's assurance about the supplier's side.
- The 70 % alert was acknowledged without a look at who was using the ports.

## Where we got lucky {#sec-got_lucky}

- Payments failed for about 2 % of attempts, not all of them, and most customers retried.
- Had the addresses been added only in the primary region, Saturday's failover would have met the same limit in the second.

# Timeline {#sec-timeline}

<!-- postmortem-timeline -->

# Supporting Information {#sec-supporting_information}

- *Production Readiness Review: The Order Platform for the Peak Week of 2028*: the plan, the load test and item RE-04.
- The NAT metrics per zone and the payment adapter's connection counts for 24 November are kept with the incident record.
- Later load tests use the provider's test environment, so egress is part of every test [@pt-handbook-17-6]; action BF-03 tracks the first one.
