# Order Platform Infrastructure Architecture Document

*Compute, network, traffic, recovery and identity of the new order platform in two EU regions*

2026-10-20
<a id="sec-introduction_and_goals"></a>

# Introduction and Goals

The order platform takes Quillmere Retail Group's online orders: the web shop, checkout, customer accounts, and the partner and mobile APIs. It replaces the online order service, which has run on virtual machines in the primary region since wave 1 of the data centre exit [1]. Online ordering is an important business service with an impact tolerance of 4 hours [1].

This document describes the platform's infrastructure: where its components run, how they connect, how traffic reaches them, how the platform recovers and who may change it. The services' internal design and the choice of data stores are described elsewhere; this document places them. It is the first infrastructure design of the four solutions that received a cloud and network architect in year 1, and its views and records are meant to be copied [2] [1].

The order database and order orchestration took over from the ERP at the cutover of 26 and 27 September 2026. The web shop, checkout and the APIs move from the virtual machines during October, and the old service is switched off on 3 November 2026, three weeks before Black Friday [3].

This document follows [arc42 9.1](https://arc42.org), [C4 model](https://c4model.com) and ISO/IEC/IEEE 42010:2022 (viewpoints annex). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-requirements_overview"></a>

## Requirements Overview

<a id="tbl-requirements"></a>**Table 1.** Requirements overview

| Requirement | Source |
| :--- | :--- |
| Take about 38,000 orders on a normal day and about 190,000 on Black Friday | Load model [4] [5] |
| Serve customers in nine countries from two EU regions, with personal data, backups and logs kept in them | Residency requirement [6] |
| Recover online ordering within its 4-hour tolerance after the loss of the primary region | Impact tolerance [1] |
| Keep card data out of the platform: payment through the provider's hosted page | Payment card scope [6] |
| Report cost per order every month | Requirements page [7] |

<a id="sec-quality_goals"></a>

## Quality Goals

The requirements page lists 14 quality targets, each with a test [7] [8]. The quality scenarios document holds them; the four that shape the infrastructure most are these.

<a id="tbl-quality-goals"></a>**Table 2.** Quality goals

| Priority | Quality | Goal |
| :--- | :--- | :--- |
| 1 | Availability | 99.9 % successful checkouts a month, measured from the customer's side [7] |
| 2 | Recoverability | No data loss and minutes of interruption for a zone failure; RPO 5 minutes and RTO 1 hour after database corruption or a failed database failover; RPO 5 minutes and RTO 4 hours for a regional failure; RTO 24 hours after a destructive attack such as ransomware [9] |
| 3 | Performance | Checkout below 800 ms at the 95th percentile up to the Black Friday peak hour, about 12 times the yearly average; the December peak hour is about four times [7] [10] |
| 4 | Cost | Cost per order reported monthly; recovery capacity paid for only where the targets need it [7] |

<a id="sec-stakeholders"></a>

## Stakeholders

<a id="tbl-stakeholders"></a>**Table 3.** Stakeholders

| Stakeholder | Expectation |
| :--- | :--- |
| Head of digital commerce | A platform live before the peak, without a December freeze on new features |
| Order platform service teams | Clusters, pipelines and data services they can release to weekly |
| Platform team | Clusters that follow the enterprise's platform, not a special case |
| Head of cloud platform | Use of the landing zone and the transit hubs as they are, with exceptions recorded |
| Security architecture | Private access, workload identities and keys under the retailer's control |
| Design authority | Conformance with the infrastructure strategy and a record of every hard-to-reverse choice |

<a id="sec-architecture_constraints"></a>

# Architecture Constraints

<a id="sec-constraints_technical"></a>

## Technical constraints

- Two EU regions of the primary provider, set by the infrastructure strategy; no second provider in the order path [1].
- The landing zone's guardrails apply as they are: no public databases, storage or instance addresses in solution accounts; private endpoints for data services; flow logs and audit events to the security account [11] [12].
- Every managed service used in the primary region must exist in the second. The first draft used a managed message service that the second region lacked; the design switched to one available in both [13].
- Compute comes from the approved platforms: virtual machines, managed Kubernetes, serverless containers and functions [14].

<a id="sec-constraints_organisational"></a>

## Organisational constraints

- Six weeks of design, from requirements to review [15].
- The platform team builds and runs the clusters; the service teams own their namespaces, releases and on-call [3].
- The design authority approves the design and every exception to the strategy [1].

<a id="sec-constraints_conventions"></a>

## Conventions

- Six views, one page each, sharing one component list: context, deployment, network, data, recovery and security [16] [17].
- A decision record for every hard-to-reverse or contested choice; the design holds 31 [18].
- A decision that can be tested becomes an automated check in the infrastructure pipeline; nine did [1].

<a id="sec-context_and_scope"></a>

# Context and Scope

<a id="sec-business_context"></a>

## Business Context

[Figure 1](#fig-context) shows the platform with the people and systems it exchanges data with.

<a id="fig-context"></a>

![Customers use the web shop and the app, which reach the order platform through the edge provider's delivery and web protection service. Partners and the mobile app call its APIs. The platform signs customers in through the customer identity service, sends payments to the payment provider's hosted page, exchanges orders and stock with warehouse and store systems through the integration platform, and sends order events to the data platform.](draft_files/diagram-1.svg)

Figure 1. System Context diagram: Order platform

<a id="tbl-partners"></a>**Table 4.** Partners of the platform

| Partner | Inputs to the platform | Outputs from the platform |
| :--- | :--- | :--- |
| Customers, through the edge provider | Page requests, baskets, orders, account changes | Pages, order confirmations, order status |
| Partners and mobile app | Orders, order status queries, stock queries | Acknowledgments, status, available stock |
| Customer identity service | Tokens and sessions | Sign-in requests |
| Payment provider | Payment results, callbacks | Payment sessions with order and amount |
| Integration platform | Stock positions, fulfilment status | Orders and cancellations |
| Data platform (through the integration platform) | Nothing | Order events, order archive files |

<a id="sec-technical_context"></a>

## Technical Context

<a id="tbl-technical-context"></a>**Table 5.** Technical context

| Channel | Protocol and path | Carries |
| :--- | :--- | :--- |
| Public entry | HTTPS from the edge provider to the regional load balancer; origins accept only the edge provider's ranges | Web shop and checkout traffic |
| Partner and mobile APIs | HTTPS through the edge provider to the platform's gateway | API calls |
| Payment provider | HTTPS from the checkout services to the internet through a NAT gateway | Payment sessions and results; callbacks come back through the public entry |
| Integration platform | Private connectivity through the transit hub | Order and stock events |
| Warehouse systems in the data centre | The data centre's interconnect to the transit hub, then the spoke | Fulfilment calls |
| Operations | Pipelines and the operator role; no direct access from laptops | Deployments, elevated incident access |

<a id="sec-solution_strategy"></a>

# Solution Strategy

<a id="tbl-strategy"></a>**Table 6.** Solution strategy

| Quality goal | Approach | Where |
| :--- | :--- | :--- |
| Availability | Services active-active in three zones of the primary region, sized so two zones carry the Black Friday peak hour, about 12 times the yearly average [10] | [Deployment View](#sec-deployment_view) |
| Recoverability | Database standby in another zone; asynchronous replica in the second region; warm standby of the services there | Decision record 0001 |
| Recoverability | Customer sign-in available from both regions | Decision record 0002 |
| Performance | A latency budget for checkout; read replica for order search and reporting; scaling on requests and queue depth | [Runtime View](#sec-runtime_view) |
| Cost | Managed services, so that nobody runs database or cluster control planes; cost per order from tags and accounts | [Cross-cutting Concepts](#sec-cross_cutting_concepts) |

The platform uses four service models. Order services run on managed Kubernetes, the database is a managed relational service, notifications are serverless functions, and payment is a SaaS provider [14]. Some components stay on virtual machines. Product search runs on a self-run cluster of 12 virtual machines [19]. Two virtual machines generate invoice documents with a library licensed per server, and two run the carriers' file transfer server, a recorded exception to private-by-default; both are retired in a later year [20]. The batch scheduler runs on one virtual machine [21].

<a id="tbl-strategy-alternatives"></a>**Table 7.** Alternatives not chosen

| Alternative | Why it was not chosen |
| :--- | :--- |
| Active-active writes in both regions | Every order would wait for the second region, or two regions would accept conflicting orders; the 4-hour tolerance does not need it |
| Keep the virtual machines and add a second region | Recovery by rebuilding machines does not reach 1 hour for the database, and peaks need manual scaling |
| A self-run database on virtual machines | Failover, patching and backups would fall to a team the platform does not have |
| A cluster of its own outside the enterprise's platform | The platform team would run a special case; the shared clusters were being designed |

<a id="sec-building_block_view"></a>

# Building Block View

<a id="sec-building_blocks_level_1"></a>

## Whitebox Overall System (Level 1)

[Figure 2](#fig-containers) shows the containers and their owners. The edge provider, customer identity and the payment provider are outside the platform and appear in the context view.

<a id="fig-containers"></a>

![The regional load balancer, behind the edge provider, routes web shop and API traffic to the order services on the managed Kubernetes cluster. The order services read and write the order database through a database proxy, keep sessions in the cache, query the self-run search cluster and publish order events to the event streaming service. Notification functions consume order events and send emails. Invoice generation runs on two virtual machines and the carriers' file transfer server on two more; the batch scheduler runs nightly jobs against the database from one.](draft_files/diagram-2.svg)

Figure 2. Container diagram: Order platform

<a id="tbl-blocks"></a>**Table 8.** Building blocks

| Building block | Responsibility | Owner |
| :--- | :--- | :--- |
| Regional load balancer | TLS termination from the edge provider, routing by path, health checks of zonal backends | Platform team |
| Order services | About 30 services of the web shop, checkout, accounts and APIs, in namespaces per team | Service teams |
| Database proxy | Pools connections so the database stays under its connection limit at peak; layer 4, TLS to the database | Platform team |
| Order database | Orders, accounts and baskets saved at checkout; standby in another zone; read replica in the region; replica in the second region | Data architect, order platform |
| Session cache | Sessions and live baskets | Checkout team |
| Search | Product search index on a self-run cluster of 12 virtual machines, rebuilt from the catalogue | Catalogue team |
| Event streaming | Order events for notifications and the integration platform, on a managed streaming service with the Kafka protocol of the enterprise event backbone | Order team |
| Notifications | Order confirmation and dispatch emails, about 120,000 messages a day | Order team |
| Invoice generation | Invoice documents from the replica; two virtual machines, library licensed per server | Order team |
| Carrier file transfer | Nightly shipping manifests for carriers; two virtual machines, a recorded exception to private-by-default | Order team |
| Batch scheduler | Nightly order jobs | Order team; one virtual machine (single zone, accepted until year 2) |

The database proxies work at layer 4 and keep TLS to the database [22] [23]. A read replica in the region feeds order search, invoices and reports, which keeps about 60 % of reads off the primary [24].

<a id="sec-runtime_view"></a>

# Runtime View

<a id="sec-runtime_checkout"></a>

## Scenario 1: A checkout within its budget

[Figure 3](#fig-checkout) shows a checkout from the customer's click to the payment session. The 800 ms target is divided among the path's parts: 80 ms to reach the entry point, 20 ms for entry and load balancing, 400 ms for services, 150 ms for the database and 150 ms for payment calls [25].

<a id="fig-checkout"></a>

![The customer submits the basket, which passes the edge provider and the regional load balancer within 100 ms in total. The checkout service validates the basket, writes the order through the database proxy within 150 ms and asks the payment provider for a payment session within 150 ms, then returns the hosted payment page to the customer.](draft_files/diagram-3.svg)

Figure 3. Sequence diagram: Checkout and its latency budget

The first test put the database step at 310 ms, from 14 queries per checkout. The team cut them to 6 before go-live, and the step now fits its 150 ms [25]. Query count per checkout is watched in every release test.

<a id="sec-runtime_zone"></a>

## Scenario 2: A zone fails

The services run in all three zones and two zones carry the Black Friday peak hour, so the balancer's health checks remove the failed zone's backends and the others take its load [26]. The database fails over to its standby in another zone; the spike measured 2 to 4 minutes, during which checkout writes fail and are retried by the customer [1]. The target is no data loss and minutes of interruption [9].

<a id="sec-runtime_region"></a>

## Scenario 3: The primary region is lost

1. The incident commander decides to fail over; the runbook names the decision as its first step.
2. The replica in the second region is promoted. Replication is asynchronous, with lag below 20 seconds in normal running, so the 5-minute recovery point holds [27] [28].
3. The standby services in the second region, already at production size in the first year, take the traffic, and the session cache starts empty: customers sign in again.
4. Sign-in works from the second region, where the identity service now runs too (decision record 0002).
5. Operators change the public DNS records for the web shop and the APIs to the second region's load balancer.
6. Checks confirm checkout, accounts and APIs from outside, then the incident commander declares the platform running.

The runbook has manual steps: the promotion command, the start of the order services against the promoted replica, the DNS change and the checks. The first full regional failover test is planned for February 2027, after the peak; the design authority asked for it within six months of go-live. The steps that can be automated will be decided from it [3].

<a id="sec-runtime_failures"></a>

## Failure behaviour

<a id="tbl-failures"></a>**Table 9.** Failure behaviour

| Failure | Behaviour |
| :--- | :--- |
| One service pod fails | Restarted by the cluster; other pods in three zones keep serving |
| Database failover in the region | 2 to 4 minutes of failed writes; the proxy reconnects |
| Payment provider slow | Checkout waits up to its budget, then shows a retry page; the order stays unpaid |
| Event streaming unavailable | Order writes continue; events wait in the outbox and are published when it returns |
| Search unavailable | Product pages work from the catalogue; search results show a message |
| Region lost | Warm standby in the second region, as in [Scenario 3: The primary region is lost](#sec-runtime_region) |

<a id="sec-deployment_view"></a>

# Deployment View

<a id="sec-infrastructure_level_1"></a>

## Infrastructure Level 1

[Figure 4](#fig-deployment) shows the platform in its two regions. The services run in the production clusters that the platform team builds for each region; the order platform is their first tenant.

<a id="fig-deployment"></a>

![In the primary region, the regional load balancer routes to the order services on the production cluster in three zones, which use the order database, its standby in another zone and the session cache. A NAT gateway carries calls to the payment provider. In the second region, a warm standby cluster and the database replica wait; the replica is fed from the primary database. The transit hub in each region connects the platform to the data centre and the integration platform.](draft_files/diagram-4.svg)

Figure 4. Deployment diagram: Order platform in two EU regions

<a id="sec-infrastructure_level_2"></a>

## Infrastructure Level 2: accounts and networks

The platform has four accounts: production, staging, development and shared tooling [11]. Each production spoke receives a /20 in its region, attached to the transit hub, with private DNS and flow logs [29].

<a id="tbl-subnets"></a>**Table 10.** Subnets of the production spoke in each region [30]

| Subnet | Size per zone | Purpose |
| :--- | :--- | :--- |
| Entry | /26 | Regional load balancer, gateways and NAT gateway |
| Nodes | /23 | Cluster nodes |
| Data | /26 | Private endpoints of the database and cache; the search cluster's virtual machines |
| Pods | Non-routed /16 per cluster | Pod addresses, not advertised outside the cluster |

The first design gave pods routable addresses from the node subnets. In the peak load test of 18 August 2026 the cluster stopped adding pods at about 75 % of the planned Black Friday capacity, because those addresses ran out. The cluster was rebuilt with a non-routed pod range, and the next test passed with room for twice the planned peak; the platform now uses about 1,400 of the 4,096 routable addresses in each region [30] [3]. The network case of this site describes the address plan in full.

The database replica in the second region is fed over the peering between the two transit hubs [31]. Warehouse systems in the data centre reach the platform through its single 1 Gbit/s interconnect and the hub; the strategy moves the network hub to two colocation sites, each with two 10 Gbit/s interconnects, by the end of 2027 [30] [32].

<a id="sec-cross_cutting_concepts"></a>

# Cross-cutting Concepts

<a id="sec-concept_identity"></a>

## Identity and roles

Every service uses a workload identity for every cloud service it calls; no service holds a stored key [33]. People sign in through the enterprise directory, with no local cloud users. The platform defines four human and pipeline roles, pipeline, operator, read-only and break-glass, plus one workload role per service [34]. Production changes go through the pipeline; operators elevate only during incidents.

<a id="sec-concept_private"></a>

## Private by default

The database, cache and storage have public access turned off by the landing zone's guardrails and are reached through private endpoints in the data subnets. The search cluster's virtual machines sit in the data subnets with no public addresses. Public entry is only through the edge provider and the API gateway behind it [12]. The carriers' file transfer server is the one recorded exception: carriers connect to it from the internet [20].

<a id="sec-concept_responsibility"></a>

## Shared responsibility

The responsibility matrix lists 12 services and 7 tasks each: patching, scaling, backup, restore testing, monitoring, access and limits. It found that nobody owned testing restores of the managed database; the solution team took the task and runs a monthly restore test [35].

<a id="sec-concept_limits"></a>

## Limits and quotas

The design lists 23 limits that matter for the platform, from cores per region to connections per database. Four quotas in the second region were below the primary's peak; they are raised before the first failover test [36].

<a id="sec-concept_observability"></a>

## Observability

Dashboards start with checkout success and latency by country, then the gateway, the services and the resources [37]. Audit logs, hub flow logs and cluster audit events go to the security account [12].

<a id="sec-concept_cost"></a>

## Cost

Every resource carries the platform's tags and the four accounts belong to it alone; its share of the shared clusters is allocated by namespace requests, so cost per order is reported from the first month of production [7] [38]. Requests and limits of containers start from load tests and are revised from measured use after three months of production [3].

<a id="sec-architecture_decisions"></a>

# Architecture Decisions

The design holds 31 decision records [18]. Two were escalated to the design authority and are indexed here; the others sit in the platform's repository with the code they govern.

| ID | Title | Status | Date |
| :--- | :--- | :--- | :--- |
| ADR-0001 | [The Order Platform Recovers in the Second EU Region from a Warm Standby](adr/0001-warm-standby-second-region/draft.md) | accepted | 2026-04-14 |
| ADR-0002 | [Customer Sign-in Runs in Both EU Regions before the Order Platform Goes Live](adr/0002-sign-in-from-both-regions/draft.md) | accepted | 2026-04-14 |

<a id="tbl-other-records"></a>**Table 12.** Other decision records read at the review

| Other records the design authority read | Decision |
| :--- | :--- |
| Event streaming | A managed streaming service with the Kafka protocol, available in both regions, after the first draft's message service proved missing in the second [13] |
| Pod addresses | Non-routed pod range per cluster; inbound traffic only through the load balancers [30] |
| Payment card scope | Hosted payment page; no card data in the platform's accounts [6] |
| Notifications | Serverless functions for about 120,000 messages a day, at a few euros a day [39] |

Nine decisions are automated checks in the infrastructure pipeline, among them the zone spread of every node pool, private access to every data service and the tags on every resource [1].

<a id="sec-quality_requirements"></a>

# Quality Requirements

<a id="sec-quality_requirements_overview"></a>

## Quality Requirements Overview

The 14 targets of the requirements page each have a test: three run before every release, five run monthly, and six are monitored continuously with alerts to the on-call team [8]. The quality scenarios document states each as a scenario with its source and its check.

<a id="sec-quality_scenarios"></a>

## Quality Scenarios

<a id="tbl-quality-scenarios"></a>**Table 13.** Main quality scenarios

| Id | Stimulus | Response measure | Test |
| :--- | :--- | :--- | :--- |
| QS-02 | Black Friday peak hour, about 12 times the yearly average, and the December peak | Checkout below 800 ms at the 95th percentile | Load test at the peak mix before every release that changes the checkout path |
| QS-04 | Loss of one zone | No committed order lost and checkout back within 5 minutes | Monthly zone test in staging |
| QS-05 | Corruption of the order database | Restored within 1 hour, at most 5 minutes lost | Monthly restore test |
| QS-06 | Loss of the primary region | Ordering back within 4 hours; at most 5 minutes of data lost | Regional failover test twice a year |

<a id="sec-risks_and_technical_debt"></a>

# Risks and Technical Debts

<a id="tbl-risks"></a>**Table 14.** Risks and technical debt

| Risk or debt | Owner | Treatment |
| :--- | :--- | :--- |
| The regional failover runbook has manual steps, and no full failover has run in production | Cloud and network architect | First full test in February 2027; automation of the steps it shows to be slow |
| The move ends three weeks before Black Friday, which leaves little time for a second peak test | Head of digital commerce | Peak load test at planned capacity on 26 October; change freeze for the platform's infrastructure from 16 November |
| The standby cluster in the second region is kept at full production size | Platform team lead | Reviewed after the first peak, with the cost per order |
| Four virtual machines remain: invoice generation, licensed per server, and the carriers' file transfer server, an exception to private-by-default | Order team | Retired in a later year, after a replacement for each is chosen |
| The batch scheduler runs on one virtual machine in one zone | Order team | Accepted until year 2 |
| Product search runs on a self-run cluster of 12 virtual machines | Catalogue team | Managed options reviewed in year 2 |
| Second-region quotas below the primary's peak | Platform team lead | Four quotas raised before the first failover test; quota review before each peak |

<a id="sec-glossary"></a>

# Glossary

<a id="tbl-glossary"></a>**Table 15.** Glossary

| Term | Meaning |
| :--- | :--- |
| Warm standby | A copy of the services and data in the second region that can run at reduced size and scale up on failover; full size in the first year |
| Production spoke | The production virtual network of the platform in one region, attached to the landing zone's transit hub |
| Non-routed pod range | Pod addresses that are not advertised beyond the cluster; traffic reaches pods through load balancers |
| Latency budget | The share of the end-to-end target given to each part of the path |
| Impact tolerance | The longest disruption of an important business service the board accepts |

<a id="sec-references"></a>

# Related Documents

- *Order and Stock Platform Architecture Document* (enterprise architecture cases): the software of order orchestration and the stock service.
- *Data Architecture: Order Platform* (data architecture cases): the choice of stores and their guarantees.
- *Quality Scenarios: Order Platform Infrastructure* (this case).
- *Reference Architecture: Store Sites, WAN and Hubs* (enterprise cloud strategy cases): the colocation hubs and interconnects.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 1.6: Worked Example — The Infrastructure Design of the New Order Platform*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch01-cloud-and-network-architecture-foundations.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 1.1: What This Architect Decides*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch01-cloud-and-network-architecture-foundations.qmd
3. DocForge cloud and network architecture examples (2026). *The infrastructure design of the new order platform, and a sign-in that lived in one region: illustrative assumptions (cases/order-platform-design/assumptions.yaml)*.
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 2.2: Capacity and Growth*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch02-infrastructure-requirements.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 4.6: Worked Example — Reviewing the Checkout Platform*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch04-reference-architectures-and-well-architected-reviews.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 2.4: Compliance and Residency Requirements*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch02-infrastructure-requirements.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 2.1: Quality Attributes of Infrastructure*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch02-infrastructure-requirements.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 2.5: Turning Requirements into Tests*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch02-infrastructure-requirements.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 16.1: Recovery Objectives in Design*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch16-disaster-recovery-and-multi-region.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Appendix A.4: Canonical Facts*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/appendices/appendix-a-worked-solution-cases.qmd
11. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 1.3: Building on the Landing Zone*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch01-cloud-and-network-architecture-foundations.qmd
12. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 19.3: Private by Default*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch19-identity-access-and-security.qmd
13. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 3.2: Regions, Zones and Edge Locations*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch03-cloud-service-models-and-building-blocks.qmd
14. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 3.1: IaaS, PaaS, Serverless and SaaS*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch03-cloud-service-models-and-building-blocks.qmd
15. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 1.5: The Architect's Working Method*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch01-cloud-and-network-architecture-foundations.qmd
16. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 1.2: Views of Infrastructure Architecture*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch01-cloud-and-network-architecture-foundations.qmd
17. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 22.1: Views and Diagrams for Infrastructure*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch22-documenting-infrastructure.qmd
18. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 1.4: Decisions and Their Records*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch01-cloud-and-network-architecture-foundations.qmd
19. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 3.6: Worked Example — Rebuilding Search on Managed Services*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch03-cloud-service-models-and-building-blocks.qmd
20. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 23.6: Worked Example — Retiring the Last Virtual Machines of the Web Shop*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch23-evolving-cloud-solutions.qmd
21. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 15.6: Worked Example — Finding the Single Zone in a Multi-Zone Design*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch15-availability-and-multi-zone.qmd
22. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 12.1: Layer 4 and Layer 7 Load Balancing*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch12-load-balancing.qmd
23. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 17.3: Network Latency and Throughput*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch17-performance-capacity-and-observability.qmd
24. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 7.4: Placing Data near Compute*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch07-storage-and-stateful-workloads.qmd
25. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 2.3: Latency Budgets*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch02-infrastructure-requirements.qmd
26. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 15.2: Redundancy Patterns*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch15-availability-and-multi-zone.qmd
27. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 7.5: State during Failover*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch07-storage-and-stateful-workloads.qmd
28. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 16.4: Data Replication across Regions*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch16-disaster-recovery-and-multi-region.qmd
29. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 10.3: Using the Landing Zone Network*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch10-virtual-and-data-centre-network-design.qmd
30. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 10.6: Worked Example — A Network for the Order Platform in Two Regions*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch10-virtual-and-data-centre-network-design.qmd
31. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 10.2: Hub and Spoke and Shared Network Services*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch10-virtual-and-data-centre-network-design.qmd
32. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 11.5: Dedicated Links in Solution Designs*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch11-connectivity-patterns.qmd
33. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 19.1: Identities of People and Workloads*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch19-identity-access-and-security.qmd
34. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 19.2: Roles and Least Privilege in Solutions*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch19-identity-access-and-security.qmd
35. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 3.3: Managed Services and Shared Responsibility*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch03-cloud-service-models-and-building-blocks.qmd
36. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 3.4: Service Limits and Quotas*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch03-cloud-service-models-and-building-blocks.qmd
37. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 17.4: What to Measure in Infrastructure*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch17-performance-capacity-and-observability.qmd
38. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 18.2: Unit Costs per Request and per Order*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch18-cost-aware-infrastructure.qmd
39. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 5.3: Serverless Functions*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch05-choosing-compute.qmd
