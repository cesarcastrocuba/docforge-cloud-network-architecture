---
title: "Low-Level Design: The Order Platform Network in Two EU Regions"
subtitle: "Subnets, routes, entry, egress and names of the production spokes, after the August load test"
doc_type: lld
system: "Order platform"
component: "Production network in each EU region"
version: "1.1.0"
status: "approved"
owner: "Cloud and network architect, order platform"
requirements: "data/requirements.csv"
language: en
date: "2026-09-04"
diagram_style: classic
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Cloud and network architect, order platform"
  reviewers:
    - "Network team lead"
    - "Platform team lead"
    - "Head of cloud platform"
    - "Security architecture"
  approvers:
    - "Design authority"
  history:
    - version: "1.0.0"
      date: "2026-06-12"
      author: "Cloud and network architect, order platform"
      changes: "First approved version, before the build: subnets by tier and zone, routable pod addresses from the node subnets"
    - version: "1.1.0"
      date: "2026-09-04"
      author: "Cloud and network architect, order platform"
      changes: "After the peak load test of 18 August 2026: non-routed /16 pod range per cluster; clusters rebuilt; address use measured; zone checks added to the tests"
---

# Introduction {#sec-introduction}

The order platform runs in two EU regions of the primary provider: active in the primary region, with a warm standby in the second [@trn-handbook-10-6] [@trn-handbook-1-6]. This document records how its production network is built in each region: the address plan inside the /20 that the landing zone allocates, the subnets, the routes to the transit hub, the paths in from the edge and out to the payment provider, and the names [@trn-handbook-10-3].

<!-- standards -->

## Purpose {#sec-purpose}

To let the network team, the platform team and the order platform's teams build and change the spokes from one description, and to let reviewers check a change against the reasons for the design.

## Scope {#sec-scope}

The production spokes of the order platform in both EU regions, and their attachment to the transit hubs. The transit hubs, the data centre and colocation networks and the interconnects belong to the network team and appear here only as interfaces [@trn-handbook-10-2] [@trn-handbook-10-4]. Staging and development follow the same plan in smaller ranges.

## References {#sec-references}

- *Order Platform Infrastructure Architecture Document*: the views this design refines.
- *Technology Standards: Addressing, Naming and Site Design* (enterprise cloud strategy cases): the address plan and the cloud block.
- The landing zone's network documentation: hubs, route tables and guardrails [@trn-handbook-10-3].

# Design Stakeholders and Concerns {#sec-stakeholders}

| Stakeholder | Concern |
| :--- | :--- |
| Platform team | Room for nodes and pods at the peak; cluster rebuilds without readdressing the spoke |
| Order platform service teams | Paths to the database, the payment provider and the warehouses that do not change under them |
| Network team | One /20 per region, summarised at the hub; no route the hub does not expect |
| Security architecture | One way in, through the edge provider; data services private; egress named |
| Head of cloud platform | Use of the landing zone as built, with exceptions recorded |

: Stakeholders and concerns {#tbl-stakeholders}

# Context {#sec-context}

Each region has a transit hub of the landing zone. In year 1 the data centre still holds the enterprise network hub, with a single 1 Gbit/s interconnect to the primary provider [@trn-handbook-10-6]. The strategy moves the hub to two colocation sites by the end of 2027. Each colocation hub will run a small fabric of two spines and four leaves with EVPN and VXLAN; its border leaves connect the SD-WAN hubs, the partner exchange links and two 10 Gbit/s interconnects to the primary provider [@trn-handbook-10-4]. The order platform uses managed Kubernetes in three zones, a managed relational database and a cache. Search runs on a self-run cluster of 12 virtual machines [@trn-handbook-10-6] [@trn-handbook-3-6].

# Composition {#sec-composition}

The landing zone gives each large production account a /20 per region and each small account a /23 [@trn-handbook-10-5]. The order platform's production spoke receives a /20 in each region, attachment to the hub, private DNS and flow logs; the solution team designs its subnets, security rules and private endpoints within that range [@trn-handbook-10-3].

| Subnet | Size per zone | Purpose |
| :--- | :--- | :--- |
| Entry | /26 | Regional load balancers, gateways and the zone's NAT gateway |
| Application (nodes) | /23 | Cluster nodes |
| Data | /26 | Private endpoints to database and cache; the search cluster's virtual machines |
| Pods (version 1.0) | /23 shared with nodes | Routable pod addresses |
| Pods (version 1.1) | Non-routed /16 per cluster | Pod addresses not advertised |

: Subnets of the production spoke in each region [@trn-handbook-10-6] {#tbl-subnets}



@fig-spoke shows the building blocks of the spoke in one region.

```diagram
type: c4-component
id: fig-spoke
title: "Production spoke of the order platform"
alt: "The production spoke holds three tiers in each of three zones. The entry subnets hold the regional load balancer and the zone's NAT gateway; the application subnets hold the cluster nodes, whose pods take addresses from a non-routed range; the data subnets hold the private endpoints of the database and the cache, and the search cluster's virtual machines. The load balancer routes to the nodes, pods call the private endpoints and leave through the NAT gateway to the payment provider."
relation_labels: technology
elements:
  - {id: lb, kind: component, label: "Load balancer", technology: "Entry /26 x 3", description: "Layer 7, three zones", at: [0, 0]}
  - {id: nodes, kind: component, label: "Cluster nodes", technology: "Nodes /23 x 3", description: "Three node pools", at: [0, 1]}
  - {id: pods, kind: component, label: "Pods", technology: "Non-routed /16", description: "Not advertised", at: [0, 2]}
  - {id: nat, kind: component, label: "NAT gateways", technology: "Entry /26 x 3", description: "One per zone", at: [1, 0]}
  - {id: pe, kind: component, label: "Private endpoints", technology: "Data /26 x 3", description: "Database, cache", at: [1, 2]}
  - {id: pay, kind: system, external: true, label: "Payment provider", description: "Internet", at: [2, 0]}
boundaries:
  - {id: spoke, label: "Production spoke /20", contains: [lb, nodes, pods, nat, pe]}
relations:
  - {from: lb, to: nodes, label: "Routes", technology: "HTTPS"}
  - {from: nodes, to: pods, label: "Hosts", technology: "Overlay"}
  - {from: pods, to: pe, label: "Queries", technology: "Private link"}
  - {from: pods, to: nat, label: "Payment calls", technology: "HTTPS"}
  - {from: nat, to: pay, label: "Egress", technology: "Internet"}
```

Security rules reference groups, not addresses, and are deployed from code [@trn-handbook-10-1]. Data subnets accept traffic only from the application subnets [@trn-handbook-10-6].

# Logical Structure {#sec-logical_structure}

The spoke has three tiers, each in three zones. The **entry tier** holds what the outside world and the hub reach: the regional layer 7 balancer with backends in three zones, and the gateways [@trn-handbook-12-1]. The **application tier** holds the nodes of the production cluster. The **data tier** holds the private endpoints of the database and the cache, whose managed services live in the provider's network [@trn-handbook-11-2]. It also holds the virtual machines of the self-run search cluster, with no public addresses [@trn-handbook-3-6]. Pods sit outside all three: their addresses exist only inside the cluster.

@fig-network-change shows the change of version 1.1 in the primary region: routable pods retired, a non-routed range added, everything else as built.

```diagram
type: deployment
id: fig-network-change
title: "The primary region's production network, version 1.0 to 1.1"
alt: "The edge provider sends requests to the load balancer in the entry subnets of the production spoke, which routes to the cluster nodes. In version 1.0 the nodes hosted routable pods with addresses from the node subnets; version 1.1 retires them and hosts non-routed pods from a /16 per cluster. Pods reach the private endpoints of the database and cache and the search cluster, and call the payment provider through the NAT gateways. Warehouse calls pass the central firewalls of the transit hub and reach the load balancer over the peering."
orientation: landscape
spacing: compact
relation_labels: technology
model: ../model/network.yaml
view: {level: 3, transition: true}
```

# Interfaces {#sec-interfaces}

| Interface | Peer | Design |
| :--- | :--- | :--- |
| Hub attachment | Regional transit hub | Production route table: reaches shared services, the data centre and colocation, not non-production spokes [@trn-handbook-11-1] |
| Public entry | Edge provider | Balancer accepts only the edge provider's ranges and checks a secret header [@trn-handbook-13-4] |
| Payment egress | Payment provider on the internet | One NAT gateway per zone; each zone's application subnet routes to its own; allow-list of the provider's names [@trn-assumptions] |
| Data centre, later colocation | Warehouse systems | The data centre's interconnect to the hub, then the colocation interconnects; inspected by the central firewalls [@trn-handbook-11-5] |
| Second region | Database replica | Peering between the two transit hubs [@trn-handbook-10-2] |

: Interfaces of the spoke {#tbl-interfaces}

Payment egress leaves from the spoke, not through the hub's central internet path, because each card payment would otherwise cross the hub firewalls twice. The exception is recorded with the landing zone team [@trn-assumptions].

# Information {#sec-information}

| Range | Region 1 | Region 2 |
| :--- | :--- | :--- |
| Production spoke | /20 from the cloud block | /20 from the cloud block |
| Routable addresses | 4,096 | 4,096 |
| Pod range | /16, non-routed, same in both regions | /16, non-routed, same in both regions |

: Address ranges [@trn-handbook-10-5] [@trn-handbook-10-6] {#tbl-ranges}

The pod range can repeat in every cluster because it is never advertised: no route outside the cluster points to it, and traffic from outside reaches pods only through the load balancers [@trn-handbook-10-6]. The address management tool records the /20s; the pod ranges are recorded per cluster as non-routed.

# Interaction {#sec-interaction}

A checkout request enters through the edge provider, reaches the regional balancer in the entry subnet of any zone and is routed to a pod on a node in any zone. The pod writes through the database proxy's private endpoint in the data subnet, and calls the payment provider through its own zone's NAT gateway [@trn-assumptions]. Warehouse systems in the data centre reach the platform's internal API through its interconnect, the hub's firewalls and the peering to the spoke [@trn-handbook-11-5]. The database replicates to the second region over the peering between the transit hubs, at about 40 Mbit/s at peak [@trn-handbook-10-2].


```diagram
type: sequence
id: fig-checkout-path
title: "A checkout's network path"
alt: "A checkout request from the edge provider reaches the regional load balancer, which routes it to a checkout pod. The pod writes the order through the database's private endpoint and calls the payment provider through the NAT gateway of its own zone, then the response returns through the balancer and the edge."
participants:
  - id: lb
    kind: container
    label: Load balancer
  - id: pod
    kind: container
    label: Checkout pod
  - id: pe
    kind: database
    label: Database endpoint
  - id: nat
    kind: container
    label: Zone NAT gateway
messages:
  - from: lb
    to: pod
    label: Route to any zone
  - from: pod
    to: pe
    label: Write order
  - from: pod
    to: nat
    label: Payment call to the provider
  - from: pod
    to: lb
    label: Response
    kind: reply
```

# State Dynamics {#sec-state_dynamics}

The network has no state of its own beyond routes and connections. Two changes alter it: a zone failure, after which the balancer and each zone's routes keep the other zones independent; and a regional failover, after which the edge provider and the public names point to the second region's balancer and the second region's spoke takes the traffic [@trn-handbook-12-6].

# Algorithms {#sec-algorithms}

## Sizing the pod range {#sec-pod_sizing}

Version 1.0 gave pods routable addresses from the node subnets: each node reserved a block of 30 addresses for its pods when it started [@trn-assumptions]. Three /23s give about 1,520 usable addresses, so the cluster could hold about 49 nodes. The planned Black Friday capacity needed about 64 general nodes [@trn-assumptions].

In the peak load test of 18 August 2026 the cluster scaled to about 75 % of the planned Black Friday capacity and stopped adding pods: routable pod addresses had exhausted the node subnets [@trn-handbook-10-6]. Version 1.1 rebuilt the cluster with pods in a non-routed /16, so a node now uses one routable address, and inbound traffic reaches pods only through the load balancers [@trn-handbook-10-6].

## Choosing a zone's egress {#sec-egress}

Each zone's application subnet has its own route table, whose default route points to the NAT gateway in the same zone. A zone failure removes one NAT gateway and the nodes behind it together; the others are unaffected [@trn-assumptions].

# Resources {#sec-resources}

| Resource | Version 1.0 | Version 1.1 |
| :--- | :--- | :--- |
| Nodes at planned peak | About 64 needed; about 49 possible | About 64; room for about 128 |
| Load test result | About 75 % of planned peak | Full test passed with room for twice the planned peak |
| Routable addresses used per region | Node subnets exhausted at the test | About 1,400 of 4,096 |
| Replication between hubs | — | About 40 Mbit/s at peak |

: Resources before and after the change [@trn-handbook-10-6] [@trn-handbook-10-2] [@trn-assumptions] {#tbl-resources}

# Error Handling {#sec-error_handling}

| Failure | Effect | Handling |
| :--- | :--- | :--- |
| One zone lost | Its nodes, balancer backends, endpoints and NAT gateway go | Balancer health checks; other zones' routes unaffected |
| Address use near the limit | New nodes cannot start | Alarm at 80 % of each subnet |
| Hub firewall failure | Paths to the data centre and colocation fail | Network team's firewall pair; the public path is unaffected |
| Interconnect lost | In year 1, warehouse calls stop: the data centre has one interconnect | A recorded risk until the two colocation hubs, each with two interconnects to two provider locations, take over [@trn-handbook-10-6] [@trn-handbook-11-5] |

: Failures and their handling {#tbl-errors}

# Configuration {#sec-configuration}

All of it is code: the spoke, its subnets, route tables, security groups, NAT gateways and private endpoints are created by the infrastructure pipeline from the platform's repository, with the landing zone's modules for the attachment and the DNS [@trn-handbook-10-1]. The cluster's pod range is a parameter of the cluster module and defaults to the non-routed /16 for IPv4 clusters [@trn-handbook-10-6].

# Test Approach {#sec-test_approach}

- **Capacity.** A peak load test at twice the planned capacity before each peak; address use per subnet alarmed at 80 %.
- **Zones.** A monthly zone test in staging that removes one zone's nodes and private endpoints.
- **Paths.** Connection tests after every network change: from the edge, from outside the edge ranges, and from the data centre, later from each colocation hub.
- **Names.** Resolution checks from both regions in every failover test.

# Traceability {#sec-traceability}

<!-- lld-traceability -->
