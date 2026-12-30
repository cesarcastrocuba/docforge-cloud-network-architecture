---
title: "Order Platform Infrastructure Architecture Document"
subtitle: "Compute, network, traffic, recovery and identity of the new order platform in two EU regions"
doc_type: "sad"
system: "Order platform"
version: "1.1.0"
status: "approved"
owner: "Cloud and network architect, order platform"
language: "en"
date: "2026-10-20"
diagram_style: "classic"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Cloud and network architect, order platform"
  reviewers:
    - "Head of cloud platform"
    - "Platform team lead"
    - "Data architect, order platform"
    - "Security architecture"
  approvers:
    - "Design authority"
  history:
    - version: "1.0.0"
      date: "2026-04-14"
      author: "Cloud and network architect, order platform"
      changes: "Baseline after six weeks of design; approved by the design authority with three conditions"
    - version: "1.1.0"
      date: "2026-10-20"
      author: "Cloud and network architect, order platform"
      changes: "Conditions met or scheduled: sign-in from both regions; the load test at the planned Black Friday volume passed after the pod range rebuild; a staging recovery rehearsal before the move and the first regional failover test planned for February 2027; non-routed pod ranges after the August load test; quotas of the second region"
---

# Introduction and Goals {#sec-introduction_and_goals}

The order platform takes Quillmere Retail Group's online orders: the web shop, checkout, customer accounts, and the partner and mobile APIs. It replaces the online order service, which has run on virtual machines in the primary region since wave 1 of the data centre exit [@opd-handbook-1-6]. Online ordering is an important business service with an impact tolerance of 4 hours [@opd-handbook-1-6].

This document describes the platform's infrastructure: where its components run, how they connect, how traffic reaches them, how the platform recovers and who may change it. The services' internal design and the choice of data stores are described elsewhere; this document places them. It is the first infrastructure design of the four solutions that received a cloud and network architect in year 1, and its views and records are meant to be copied [@opd-handbook-1-1] [@opd-handbook-1-6].

The order database and order orchestration took over from the ERP at the cutover of 26 and 27 September 2026. The web shop, checkout and the APIs move from the virtual machines during October, and the old service is switched off on 3 November 2026, three weeks before Black Friday [@opd-assumptions].

<!-- standards -->

## Requirements Overview {#sec-requirements_overview}

| Requirement | Source |
| :--- | :--- |
| Take about 38,000 orders on a normal day and about 190,000 on Black Friday | Load model [@opd-handbook-2-2] [@opd-handbook-4-6] |
| Serve customers in nine countries from two EU regions, with personal data, backups and logs kept in them | Residency requirement [@opd-handbook-2-4] |
| Recover online ordering within its 4-hour tolerance after the loss of the primary region | Impact tolerance [@opd-handbook-1-6] |
| Keep card data out of the platform: payment through the provider's hosted page | Payment card scope [@opd-handbook-2-4] |
| Report cost per order every month | Requirements page [@opd-handbook-2-1] |

: Requirements overview {#tbl-requirements}

## Quality Goals {#sec-quality_goals}

The requirements page lists 14 quality targets, each with a test [@opd-handbook-2-1] [@opd-handbook-2-5]. The quality scenarios document holds them; the four that shape the infrastructure most are these.

| Priority | Quality | Goal |
| :--- | :--- | :--- |
| 1 | Availability | 99.9 % successful checkouts a month, measured from the customer's side [@opd-handbook-2-1] |
| 2 | Recoverability | No data loss and minutes of interruption for a zone failure; RPO 5 minutes and RTO 1 hour after database corruption or a failed database failover; RPO 5 minutes and RTO 4 hours for a regional failure; RTO 24 hours after a destructive attack such as ransomware [@opd-handbook-16-1] |
| 3 | Performance | Checkout below 800 ms at the 95th percentile up to the Black Friday peak hour, about 12 times the yearly average; the December peak hour is about four times [@opd-handbook-2-1] [@opd-handbook-a-4] |
| 4 | Cost | Cost per order reported monthly; recovery capacity paid for only where the targets need it [@opd-handbook-2-1] |

: Quality goals {#tbl-quality-goals}

## Stakeholders {#sec-stakeholders}

| Stakeholder | Expectation |
| :--- | :--- |
| Head of digital commerce | A platform live before the peak, without a December freeze on new features |
| Order platform service teams | Clusters, pipelines and data services they can release to weekly |
| Platform team | Clusters that follow the enterprise's platform, not a special case |
| Head of cloud platform | Use of the landing zone and the transit hubs as they are, with exceptions recorded |
| Security architecture | Private access, workload identities and keys under the retailer's control |
| Design authority | Conformance with the infrastructure strategy and a record of every hard-to-reverse choice |

: Stakeholders {#tbl-stakeholders}

# Architecture Constraints {#sec-architecture_constraints}

## Technical constraints {#sec-constraints_technical}

- Two EU regions of the primary provider, set by the infrastructure strategy; no second provider in the order path [@opd-handbook-1-6].
- The landing zone's guardrails apply as they are: no public databases, storage or instance addresses in solution accounts; private endpoints for data services; flow logs and audit events to the security account [@opd-handbook-1-3] [@opd-handbook-19-3].
- Every managed service used in the primary region must exist in the second. The first draft used a managed message service that the second region lacked; the design switched to one available in both [@opd-handbook-3-2].
- Compute comes from the approved platforms: virtual machines, managed Kubernetes, serverless containers and functions [@opd-handbook-3-1].

## Organisational constraints {#sec-constraints_organisational}

- Six weeks of design, from requirements to review [@opd-handbook-1-5].
- The platform team builds and runs the clusters; the service teams own their namespaces, releases and on-call [@opd-assumptions].
- The design authority approves the design and every exception to the strategy [@opd-handbook-1-6].

## Conventions {#sec-constraints_conventions}

- Six views, one page each, sharing one component list: context, deployment, network, data, recovery and security [@opd-handbook-1-2] [@opd-handbook-22-1].
- A decision record for every hard-to-reverse or contested choice; the design holds 31 [@opd-handbook-1-4].
- A decision that can be tested becomes an automated check in the infrastructure pipeline; nine did [@opd-handbook-1-6].

# Context and Scope {#sec-context_and_scope}

## Business Context {#sec-business_context}

@fig-context shows the platform with the people and systems it exchanges data with.

```diagram
type: c4-context
id: fig-context
title: "Order platform"
alt: "Customers use the web shop and the app, which reach the order platform through the edge provider's delivery and web protection service. Partners and the mobile app call its APIs. The platform signs customers in through the customer identity service, sends payments to the payment provider's hosted page, exchanges orders and stock with warehouse and store systems through the integration platform, and sends order events to the data platform."
elements:
  - {id: customers, kind: person, label: "Customers", description: "Web shop and app, nine countries"}
  - {id: partners, kind: system, external: true, label: "Partners and mobile app", description: "Order and stock APIs"}
  - {id: edge, kind: system, external: true, label: "Edge provider", description: "Delivery, web protection"}
  - {id: platform, kind: system, label: "Order platform", description: "Web shop, checkout, accounts, APIs"}
  - {id: identity, kind: system, external: true, label: "Customer identity", description: "Sign-in, tokens"}
  - {id: payment, kind: system, external: true, label: "Payment provider", description: "Hosted payment page"}
  - {id: integration, kind: system, external: true, label: "Integration platform", description: "Warehouses, stores, ERP"}
relations:
  - {from: customers, to: edge, label: "Browse and buy", technology: "HTTPS"}
  - {from: edge, to: platform, label: "Requests", technology: "HTTPS"}
  - {from: partners, to: platform, label: "API calls", technology: "HTTPS"}
  - {from: platform, to: identity, label: "Sign-in", technology: "OpenID Connect"}
  - {from: platform, to: payment, label: "Payments", technology: "HTTPS"}
  - {from: platform, to: integration, label: "Orders, stock", technology: "Events, APIs"}
```

| Partner | Inputs to the platform | Outputs from the platform |
| :--- | :--- | :--- |
| Customers, through the edge provider | Page requests, baskets, orders, account changes | Pages, order confirmations, order status |
| Partners and mobile app | Orders, order status queries, stock queries | Acknowledgments, status, available stock |
| Customer identity service | Tokens and sessions | Sign-in requests |
| Payment provider | Payment results, callbacks | Payment sessions with order and amount |
| Integration platform | Stock positions, fulfilment status | Orders and cancellations |
| Data platform (through the integration platform) | Nothing | Order events, order archive files |

: Partners of the platform {#tbl-partners}

## Technical Context {#sec-technical_context}

| Channel | Protocol and path | Carries |
| :--- | :--- | :--- |
| Public entry | HTTPS from the edge provider to the regional load balancer; origins accept only the edge provider's ranges | Web shop and checkout traffic |
| Partner and mobile APIs | HTTPS through the edge provider to the platform's gateway | API calls |
| Payment provider | HTTPS from the checkout services to the internet through a NAT gateway | Payment sessions and results; callbacks come back through the public entry |
| Integration platform | Private connectivity through the transit hub | Order and stock events |
| Warehouse systems in the data centre | The data centre's interconnect to the transit hub, then the spoke | Fulfilment calls |
| Operations | Pipelines and the operator role; no direct access from laptops | Deployments, elevated incident access |

: Technical context {#tbl-technical-context}

# Solution Strategy {#sec-solution_strategy}

| Quality goal | Approach | Where |
| :--- | :--- | :--- |
| Availability | Services active-active in three zones of the primary region, sized so two zones carry the Black Friday peak hour, about 12 times the yearly average [@opd-handbook-a-4] | @sec-deployment_view |
| Recoverability | Database standby in another zone; asynchronous replica in the second region; warm standby of the services there | Decision record 0001 |
| Recoverability | Customer sign-in available from both regions | Decision record 0002 |
| Performance | A latency budget for checkout; read replica for order search and reporting; scaling on requests and queue depth | @sec-runtime_view |
| Cost | Managed services, so that nobody runs database or cluster control planes; cost per order from tags and accounts | @sec-cross_cutting_concepts |

: Solution strategy {#tbl-strategy}

The platform uses four service models. Order services run on managed Kubernetes, the database is a managed relational service, notifications are serverless functions, and payment is a SaaS provider [@opd-handbook-3-1]. Some components stay on virtual machines. Product search runs on a self-run cluster of 12 virtual machines [@opd-handbook-3-6]. Two virtual machines generate invoice documents with a library licensed per server, and two run the carriers' file transfer server, a recorded exception to private-by-default; both are retired in a later year [@opd-handbook-23-6]. The batch scheduler runs on one virtual machine [@opd-handbook-15-6].

| Alternative | Why it was not chosen |
| :--- | :--- |
| Active-active writes in both regions | Every order would wait for the second region, or two regions would accept conflicting orders; the 4-hour tolerance does not need it |
| Keep the virtual machines and add a second region | Recovery by rebuilding machines does not reach 1 hour for the database, and peaks need manual scaling |
| A self-run database on virtual machines | Failover, patching and backups would fall to a team the platform does not have |
| A cluster of its own outside the enterprise's platform | The platform team would run a special case; the shared clusters were being designed |

: Alternatives not chosen {#tbl-strategy-alternatives}

# Building Block View {#sec-building_block_view}

## Whitebox Overall System (Level 1) {#sec-building_blocks_level_1}

@fig-containers shows the containers and their owners. The edge provider, customer identity and the payment provider are outside the platform and appear in the context view.

```diagram
type: c4-container
id: fig-containers
title: "Order platform"
orientation: landscape
alt: "The regional load balancer, behind the edge provider, routes web shop and API traffic to the order services on the managed Kubernetes cluster. The order services read and write the order database through a database proxy, keep sessions in the cache, query the self-run search cluster and publish order events to the event streaming service. Notification functions consume order events and send emails. Invoice generation runs on two virtual machines and the carriers' file transfer server on two more; the batch scheduler runs nightly jobs against the database from one."
relation_labels: technology
elements:
  - {id: lb, kind: container, label: "Regional load balancer", technology: "Managed layer 7", description: "Three zones", at: [0, 1]}
  - {id: services, kind: container, label: "Order services", technology: "Managed Kubernetes", description: "Web shop, checkout, accounts, APIs", at: [0, 2]}
  - {id: proxy, kind: container, label: "Database proxy", technology: "Managed proxy", description: "Pools connections", at: [0, 3]}
  - {id: db, kind: database, label: "Order database", technology: "Managed PostgreSQL", description: "Orders, accounts", at: [1, 3]}
  - {id: cache, kind: database, label: "Session cache", technology: "Managed cache", description: "Sessions, baskets", at: [1, 2]}
  - {id: queue, kind: queue, label: "Event streaming", technology: "Managed streaming (Kafka protocol)", description: "Order events", at: [2, 2]}
  - {id: notify, kind: container, label: "Notifications", technology: "Functions", description: "Order emails", at: [2, 1]}
  - {id: search, kind: database, label: "Search", technology: "12 virtual machines", description: "Self-run cluster", at: [1, 1]}
  - {id: invoices, kind: container, label: "Invoice generation", technology: "Two virtual machines", description: "Licensed per server", at: [2, 3]}
  - {id: transfer, kind: container, label: "Carrier file transfer", technology: "Two virtual machines", description: "Recorded exception", at: [1, 0]}
  - {id: batch, kind: container, label: "Batch scheduler", technology: "One virtual machine", description: "Nightly order jobs", at: [2, 0]}
boundaries:
  - {id: platform, label: "Order platform", contains: [lb, services, proxy, db, cache, queue, notify, search, invoices, transfer, batch]}
relations:
  - {from: lb, to: services, label: "Routes", technology: "HTTPS"}
  - {from: services, to: proxy, label: "Queries", technology: "SQL"}
  - {from: proxy, to: db, label: "Pooled", technology: "TLS"}
  - {from: services, to: cache, label: "Sessions", technology: "TLS"}
  - {from: services, to: search, label: "Queries", technology: "HTTPS"}
  - {from: services, to: queue, label: "Events", technology: "Kafka protocol"}
  - {from: queue, to: notify, label: "Triggers", technology: "Events"}
  - {from: invoices, to: db, label: "Reads replica", technology: "SQL"}
  - {from: batch, to: db, label: "Nightly jobs", technology: "SQL"}
  - {from: services, to: transfer, label: "Manifests", technology: "SFTP"}
```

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

: Building blocks {#tbl-blocks}

The database proxies work at layer 4 and keep TLS to the database [@opd-handbook-12-1] [@opd-handbook-17-3]. A read replica in the region feeds order search, invoices and reports, which keeps about 60 % of reads off the primary [@opd-handbook-7-4].

# Runtime View {#sec-runtime_view}

## Scenario 1: A checkout within its budget {#sec-runtime_checkout}

@fig-checkout shows a checkout from the customer's click to the payment session. The 800 ms target is divided among the path's parts: 80 ms to reach the entry point, 20 ms for entry and load balancing, 400 ms for services, 150 ms for the database and 150 ms for payment calls [@opd-handbook-2-3].

```diagram
type: sequence
id: fig-checkout
title: "Checkout and its latency budget"
alt: "The customer submits the basket, which passes the edge provider and the regional load balancer within 100 ms in total. The checkout service validates the basket, writes the order through the database proxy within 150 ms and asks the payment provider for a payment session within 150 ms, then returns the hosted payment page to the customer."
participants:
  - id: customer
    kind: person
    label: Customer
  - id: checkout
    kind: container
    label: Checkout service
  - id: db
    kind: database
    label: Order database
  - id: pay
    kind: system
    label: Payment provider
messages:
  - from: customer
    to: checkout
    label: Submit basket via edge and balancer (100 ms)
  - from: checkout
    to: db
    label: Write order (150 ms)
  - from: db
    to: checkout
    label: Committed
    kind: reply
  - from: checkout
    to: pay
    label: Payment session (150 ms)
  - from: pay
    to: checkout
    label: Session URL
    kind: reply
  - from: checkout
    to: customer
    label: Hosted payment page
    kind: reply
```

The first test put the database step at 310 ms, from 14 queries per checkout. The team cut them to 6 before go-live, and the step now fits its 150 ms [@opd-handbook-2-3]. Query count per checkout is watched in every release test.

## Scenario 2: A zone fails {#sec-runtime_zone}

The services run in all three zones and two zones carry the Black Friday peak hour, so the balancer's health checks remove the failed zone's backends and the others take its load [@opd-handbook-15-2]. The database fails over to its standby in another zone; the spike measured 2 to 4 minutes, during which checkout writes fail and are retried by the customer [@opd-handbook-1-6]. The target is no data loss and minutes of interruption [@opd-handbook-16-1].

## Scenario 3: The primary region is lost {#sec-runtime_region}

1. The incident commander decides to fail over; the runbook names the decision as its first step.
2. The replica in the second region is promoted. Replication is asynchronous, with lag below 20 seconds in normal running, so the 5-minute recovery point holds [@opd-handbook-7-5] [@opd-handbook-16-4].
3. The standby services in the second region, already at production size in the first year, take the traffic, and the session cache starts empty: customers sign in again.
4. Sign-in works from the second region, where the identity service now runs too (decision record 0002).
5. Operators change the public DNS records for the web shop and the APIs to the second region's load balancer.
6. Checks confirm checkout, accounts and APIs from outside, then the incident commander declares the platform running.

The runbook has manual steps: the promotion command, the start of the order services against the promoted replica, the DNS change and the checks. The first full regional failover test is planned for February 2027, after the peak; the design authority asked for it within six months of go-live. The steps that can be automated will be decided from it [@opd-assumptions].

## Failure behaviour {#sec-runtime_failures}

| Failure | Behaviour |
| :--- | :--- |
| One service pod fails | Restarted by the cluster; other pods in three zones keep serving |
| Database failover in the region | 2 to 4 minutes of failed writes; the proxy reconnects |
| Payment provider slow | Checkout waits up to its budget, then shows a retry page; the order stays unpaid |
| Event streaming unavailable | Order writes continue; events wait in the outbox and are published when it returns |
| Search unavailable | Product pages work from the catalogue; search results show a message |
| Region lost | Warm standby in the second region, as in @sec-runtime_region |

: Failure behaviour {#tbl-failures}

# Deployment View {#sec-deployment_view}

## Infrastructure Level 1 {#sec-infrastructure_level_1}

@fig-deployment shows the platform in its two regions. The services run in the production clusters that the platform team builds for each region; the order platform is their first tenant.

```diagram
type: deployment
id: fig-deployment
title: "Order platform in two EU regions"
orientation: landscape
alt: "In the primary region, the regional load balancer routes to the order services on the production cluster in three zones, which use the order database, its standby in another zone and the session cache. A NAT gateway carries calls to the payment provider. In the second region, a warm standby cluster and the database replica wait; the replica is fed from the primary database. The transit hub in each region connects the platform to the data centre and the integration platform."
relation_labels: technology
elements:
  - {id: lb1, kind: container, label: "Load balancer", technology: "Layer 7", description: "Three zones", at: [0, 0]}
  - {id: svc1, kind: container, label: "Order services", technology: "Production cluster", description: "Three zones", at: [0, 1]}
  - {id: db1, kind: database, label: "Order database", technology: "Managed PostgreSQL", description: "Standby in other zone", at: [0, 2]}
  - {id: nat, kind: container, label: "NAT gateway", technology: "Managed NAT", description: "Payment egress", at: [1, 1]}
  - {id: hub1, kind: container, label: "Transit hub", technology: "Landing zone", description: "Data centre, integration", at: [1, 0]}
  - {id: svc2, kind: container, label: "Standby services", technology: "Production cluster", description: "Warm standby", at: [0, 3]}
  - {id: db2, kind: database, label: "Database replica", technology: "Managed PostgreSQL", description: "Asynchronous", at: [1, 3]}
  - {id: pay, kind: system, external: true, label: "Payment provider", description: "Internet", at: [2, 1]}
nodes:
  - {id: primary, label: "Primary EU region", technology: "Production account", contains: [lb1, svc1, db1, nat, hub1]}
  - {id: second, label: "Second EU region", technology: "Production account", contains: [svc2, db2]}
relations:
  - {from: lb1, to: svc1, label: "Routes", technology: "HTTPS"}
  - {from: svc1, to: db1, label: "Orders", technology: "SQL"}
  - {from: svc1, to: nat, label: "Payment calls", technology: "HTTPS"}
  - {from: nat, to: pay, label: "Egress", technology: "Internet"}
  - {from: db1, to: db2, label: "Replicates", technology: "Asynchronous"}
  - {from: hub1, to: svc1, label: "Private routes", technology: "Peering"}
```

## Infrastructure Level 2: accounts and networks {#sec-infrastructure_level_2}

The platform has four accounts: production, staging, development and shared tooling [@opd-handbook-1-3]. Each production spoke receives a /20 in its region, attached to the transit hub, with private DNS and flow logs [@opd-handbook-10-3].

| Subnet | Size per zone | Purpose |
| :--- | :--- | :--- |
| Entry | /26 | Regional load balancer, gateways and NAT gateway |
| Nodes | /23 | Cluster nodes |
| Data | /26 | Private endpoints of the database and cache; the search cluster's virtual machines |
| Pods | Non-routed /16 per cluster | Pod addresses, not advertised outside the cluster |

: Subnets of the production spoke in each region [@opd-handbook-10-6] {#tbl-subnets}

The first design gave pods routable addresses from the node subnets. In the peak load test of 18 August 2026 the cluster stopped adding pods at about 75 % of the planned Black Friday capacity, because those addresses ran out. The cluster was rebuilt with a non-routed pod range, and the next test passed with room for twice the planned peak; the platform now uses about 1,400 of the 4,096 routable addresses in each region [@opd-handbook-10-6] [@opd-assumptions]. The network case of this site describes the address plan in full.

The database replica in the second region is fed over the peering between the two transit hubs [@opd-handbook-10-2]. Warehouse systems in the data centre reach the platform through its single 1 Gbit/s interconnect and the hub; the strategy moves the network hub to two colocation sites, each with two 10 Gbit/s interconnects, by the end of 2027 [@opd-handbook-10-6] [@opd-handbook-11-5].

# Cross-cutting Concepts {#sec-cross_cutting_concepts}

## Identity and roles {#sec-concept_identity}

Every service uses a workload identity for every cloud service it calls; no service holds a stored key [@opd-handbook-19-1]. People sign in through the enterprise directory, with no local cloud users. The platform defines four human and pipeline roles, pipeline, operator, read-only and break-glass, plus one workload role per service [@opd-handbook-19-2]. Production changes go through the pipeline; operators elevate only during incidents.

## Private by default {#sec-concept_private}

The database, cache and storage have public access turned off by the landing zone's guardrails and are reached through private endpoints in the data subnets. The search cluster's virtual machines sit in the data subnets with no public addresses. Public entry is only through the edge provider and the API gateway behind it [@opd-handbook-19-3]. The carriers' file transfer server is the one recorded exception: carriers connect to it from the internet [@opd-handbook-23-6].

## Shared responsibility {#sec-concept_responsibility}

The responsibility matrix lists 12 services and 7 tasks each: patching, scaling, backup, restore testing, monitoring, access and limits. It found that nobody owned testing restores of the managed database; the solution team took the task and runs a monthly restore test [@opd-handbook-3-3].

## Limits and quotas {#sec-concept_limits}

The design lists 23 limits that matter for the platform, from cores per region to connections per database. Four quotas in the second region were below the primary's peak; they are raised before the first failover test [@opd-handbook-3-4].

## Observability {#sec-concept_observability}

Dashboards start with checkout success and latency by country, then the gateway, the services and the resources [@opd-handbook-17-4]. Audit logs, hub flow logs and cluster audit events go to the security account [@opd-handbook-19-3].

## Cost {#sec-concept_cost}

Every resource carries the platform's tags and the four accounts belong to it alone; its share of the shared clusters is allocated by namespace requests, so cost per order is reported from the first month of production [@opd-handbook-2-1] [@opd-handbook-18-2]. Requests and limits of containers start from load tests and are revised from measured use after three months of production [@opd-assumptions].

# Architecture Decisions {#sec-architecture_decisions}

The design holds 31 decision records [@opd-handbook-1-4]. Two were escalated to the design authority and are indexed here; the others sit in the platform's repository with the code they govern.

<!-- adr-index -->

| Other records the design authority read | Decision |
| :--- | :--- |
| Event streaming | A managed streaming service with the Kafka protocol, available in both regions, after the first draft's message service proved missing in the second [@opd-handbook-3-2] |
| Pod addresses | Non-routed pod range per cluster; inbound traffic only through the load balancers [@opd-handbook-10-6] |
| Payment card scope | Hosted payment page; no card data in the platform's accounts [@opd-handbook-2-4] |
| Notifications | Serverless functions for about 120,000 messages a day, at a few euros a day [@opd-handbook-5-3] |

: Other decision records read at the review {#tbl-other-records}

Nine decisions are automated checks in the infrastructure pipeline, among them the zone spread of every node pool, private access to every data service and the tags on every resource [@opd-handbook-1-6].

# Quality Requirements {#sec-quality_requirements}

## Quality Requirements Overview {#sec-quality_requirements_overview}

The 14 targets of the requirements page each have a test: three run before every release, five run monthly, and six are monitored continuously with alerts to the on-call team [@opd-handbook-2-5]. The quality scenarios document states each as a scenario with its source and its check.

## Quality Scenarios {#sec-quality_scenarios}

| Id | Stimulus | Response measure | Test |
| :--- | :--- | :--- | :--- |
| QS-02 | Black Friday peak hour, about 12 times the yearly average, and the December peak | Checkout below 800 ms at the 95th percentile | Load test at the peak mix before every release that changes the checkout path |
| QS-04 | Loss of one zone | No committed order lost and checkout back within 5 minutes | Monthly zone test in staging |
| QS-05 | Corruption of the order database | Restored within 1 hour, at most 5 minutes lost | Monthly restore test |
| QS-06 | Loss of the primary region | Ordering back within 4 hours; at most 5 minutes of data lost | Regional failover test twice a year |

: Main quality scenarios {#tbl-quality-scenarios}

# Risks and Technical Debts {#sec-risks_and_technical_debt}

| Risk or debt | Owner | Treatment |
| :--- | :--- | :--- |
| The regional failover runbook has manual steps, and no full failover has run in production | Cloud and network architect | First full test in February 2027; automation of the steps it shows to be slow |
| The move ends three weeks before Black Friday, which leaves little time for a second peak test | Head of digital commerce | Peak load test at planned capacity on 26 October; change freeze for the platform's infrastructure from 16 November |
| The standby cluster in the second region is kept at full production size | Platform team lead | Reviewed after the first peak, with the cost per order |
| Four virtual machines remain: invoice generation, licensed per server, and the carriers' file transfer server, an exception to private-by-default | Order team | Retired in a later year, after a replacement for each is chosen |
| The batch scheduler runs on one virtual machine in one zone | Order team | Accepted until year 2 |
| Product search runs on a self-run cluster of 12 virtual machines | Catalogue team | Managed options reviewed in year 2 |
| Second-region quotas below the primary's peak | Platform team lead | Four quotas raised before the first failover test; quota review before each peak |

: Risks and technical debt {#tbl-risks}

# Glossary {#sec-glossary}

| Term | Meaning |
| :--- | :--- |
| Warm standby | A copy of the services and data in the second region that can run at reduced size and scale up on failover; full size in the first year |
| Production spoke | The production virtual network of the platform in one region, attached to the landing zone's transit hub |
| Non-routed pod range | Pod addresses that are not advertised beyond the cluster; traffic reaches pods through load balancers |
| Latency budget | The share of the end-to-end target given to each part of the path |
| Impact tolerance | The longest disruption of an important business service the board accepts |

: Glossary {#tbl-glossary}

# Related Documents {#sec-references}

- *Order and Stock Platform Architecture Document* (enterprise architecture cases): the software of order orchestration and the stock service.
- *Data Architecture: Order Platform* (data architecture cases): the choice of stores and their guarantees.
- *Quality Scenarios: Order Platform Infrastructure* (this case).
- *Reference Architecture: Store Sites, WAN and Hubs* (enterprise cloud strategy cases): the colocation hubs and interconnects.
