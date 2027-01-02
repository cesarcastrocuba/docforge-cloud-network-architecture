# Low-Level Design: The Order Platform Network in Two EU Regions

*Subnets, routes, entry, egress and names of the production spokes, after the August load test*

2026-09-04
<a id="sec-introduction"></a>

# Introduction

The order platform runs in two EU regions of the primary provider: active in the primary region, with a warm standby in the second [1] [2]. This document records how its production network is built in each region: the address plan inside the /20 that the landing zone allocates, the subnets, the routes to the transit hub, the paths in from the edge and out to the payment provider, and the names [3].

This document follows IEEE Std 1016-2009. It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-purpose"></a>

## Purpose

To let the network team, the platform team and the order platform's teams build and change the spokes from one description, and to let reviewers check a change against the reasons for the design.

<a id="sec-scope"></a>

## Scope

The production spokes of the order platform in both EU regions, and their attachment to the transit hubs. The transit hubs, the data centre and colocation networks and the interconnects belong to the network team and appear here only as interfaces [4] [5]. Staging and development follow the same plan in smaller ranges.

<a id="sec-references"></a>

## References

- *Order Platform Infrastructure Architecture Document*: the views this design refines.
- *Technology Standards: Addressing, Naming and Site Design* (enterprise cloud strategy cases): the address plan and the cloud block.
- The landing zone's network documentation: hubs, route tables and guardrails [3].

<a id="sec-stakeholders"></a>

# Design Stakeholders and Concerns

<a id="tbl-stakeholders"></a>**Table 1.** Stakeholders and concerns

| Stakeholder | Concern |
| :--- | :--- |
| Platform team | Room for nodes and pods at the peak; cluster rebuilds without readdressing the spoke |
| Order platform service teams | Paths to the database, the payment provider and the warehouses that do not change under them |
| Network team | One /20 per region, summarised at the hub; no route the hub does not expect |
| Security architecture | One way in, through the edge provider; data services private; egress named |
| Head of cloud platform | Use of the landing zone as built, with exceptions recorded |

<a id="sec-context"></a>

# Context

Each region has a transit hub of the landing zone. In year 1 the data centre still holds the enterprise network hub, with a single 1 Gbit/s interconnect to the primary provider [1]. The strategy moves the hub to two colocation sites by the end of 2027. Each colocation hub will run a small fabric of two spines and four leaves with EVPN and VXLAN; its border leaves connect the SD-WAN hubs, the partner exchange links and two 10 Gbit/s interconnects to the primary provider [5]. The order platform uses managed Kubernetes in three zones, a managed relational database and a cache. Search runs on a self-run cluster of 12 virtual machines [1] [6].

<a id="sec-composition"></a>

# Composition

The landing zone gives each large production account a /20 per region and each small account a /23 [7]. The order platform's production spoke receives a /20 in each region, attachment to the hub, private DNS and flow logs; the solution team designs its subnets, security rules and private endpoints within that range [3].

<a id="tbl-subnets"></a>**Table 2.** Subnets of the production spoke in each region [1]

| Subnet | Size per zone | Purpose |
| :--- | :--- | :--- |
| Entry | /26 | Regional load balancers, gateways and the zone's NAT gateway |
| Application (nodes) | /23 | Cluster nodes |
| Data | /26 | Private endpoints to database and cache; the search cluster's virtual machines |
| Pods (version 1.0) | /23 shared with nodes | Routable pod addresses |
| Pods (version 1.1) | Non-routed /16 per cluster | Pod addresses not advertised |

[Figure 1](#fig-spoke) shows the building blocks of the spoke in one region.

<a id="fig-spoke"></a>

![The production spoke holds three tiers in each of three zones. The entry subnets hold the regional load balancer and the zone's NAT gateway; the application subnets hold the cluster nodes, whose pods take addresses from a non-routed range; the data subnets hold the private endpoints of the database and the cache, and the search cluster's virtual machines. The load balancer routes to the nodes, pods call the private endpoints and leave through the NAT gateway to the payment provider.](draft_files/diagram-1.svg)

Figure 1. Component diagram: Production spoke of the order platform

Security rules reference groups, not addresses, and are deployed from code [8]. Data subnets accept traffic only from the application subnets [1].

<a id="sec-logical_structure"></a>

# Logical Structure

The spoke has three tiers, each in three zones. The **entry tier** holds what the outside world and the hub reach: the regional layer 7 balancer with backends in three zones, and the gateways [9]. The **application tier** holds the nodes of the production cluster. The **data tier** holds the private endpoints of the database and the cache, whose managed services live in the provider's network [10]. It also holds the virtual machines of the self-run search cluster, with no public addresses [6]. Pods sit outside all three: their addresses exist only inside the cluster.

[Figure 2](#fig-network-change) shows the change of version 1.1 in the primary region: routable pods retired, a non-routed range added, everything else as built.

<a id="fig-network-change"></a>

![The edge provider sends requests to the load balancer in the entry subnets of the production spoke, which routes to the cluster nodes. In version 1.0 the nodes hosted routable pods with addresses from the node subnets; version 1.1 retires them and hosts non-routed pods from a /16 per cluster. Pods reach the private endpoints of the database and cache and the search cluster, and call the payment provider through the NAT gateways. Warehouse calls pass the central firewalls of the transit hub and reach the load balancer over the peering.](draft_files/diagram-2.svg)

Figure 2. Deployment diagram: The primary region's production network, version 1.0 to 1.1

<a id="sec-interfaces"></a>

# Interfaces

<a id="tbl-interfaces"></a>**Table 3.** Interfaces of the spoke

| Interface | Peer | Design |
| :--- | :--- | :--- |
| Hub attachment | Regional transit hub | Production route table: reaches shared services, the data centre and colocation, not non-production spokes [11] |
| Public entry | Edge provider | Balancer accepts only the edge provider's ranges and checks a secret header [12] |
| Payment egress | Payment provider on the internet | One NAT gateway per zone; each zone's application subnet routes to its own; allow-list of the provider's names [13] |
| Data centre, later colocation | Warehouse systems | The data centre's interconnect to the hub, then the colocation interconnects; inspected by the central firewalls [14] |
| Second region | Database replica | Peering between the two transit hubs [4] |

Payment egress leaves from the spoke, not through the hub's central internet path, because each card payment would otherwise cross the hub firewalls twice. The exception is recorded with the landing zone team [13].

<a id="sec-information"></a>

# Information

<a id="tbl-ranges"></a>**Table 4.** Address ranges [7] [1]

| Range | Region 1 | Region 2 |
| :--- | :--- | :--- |
| Production spoke | /20 from the cloud block | /20 from the cloud block |
| Routable addresses | 4,096 | 4,096 |
| Pod range | /16, non-routed, same in both regions | /16, non-routed, same in both regions |

The pod range can repeat in every cluster because it is never advertised: no route outside the cluster points to it, and traffic from outside reaches pods only through the load balancers [1]. The address management tool records the /20s; the pod ranges are recorded per cluster as non-routed.

<a id="sec-interaction"></a>

# Interaction

A checkout request enters through the edge provider, reaches the regional balancer in the entry subnet of any zone and is routed to a pod on a node in any zone. The pod writes through the database proxy's private endpoint in the data subnet, and calls the payment provider through its own zone's NAT gateway [13]. Warehouse systems in the data centre reach the platform's internal API through its interconnect, the hub's firewalls and the peering to the spoke [14]. The database replicates to the second region over the peering between the transit hubs, at about 40 Mbit/s at peak [4].

<a id="fig-checkout-path"></a>

![A checkout request from the edge provider reaches the regional load balancer, which routes it to a checkout pod. The pod writes the order through the database's private endpoint and calls the payment provider through the NAT gateway of its own zone, then the response returns through the balancer and the edge.](draft_files/diagram-3.svg)

Figure 3. Sequence diagram: A checkout's network path

<a id="sec-state_dynamics"></a>

# State Dynamics

The network has no state of its own beyond routes and connections. Two changes alter it: a zone failure, after which the balancer and each zone's routes keep the other zones independent; and a regional failover, after which the edge provider and the public names point to the second region's balancer and the second region's spoke takes the traffic [15].

<a id="sec-algorithms"></a>

# Algorithms

<a id="sec-pod_sizing"></a>

## Sizing the pod range

Version 1.0 gave pods routable addresses from the node subnets: each node reserved a block of 30 addresses for its pods when it started [13]. Three /23s give about 1,520 usable addresses, so the cluster could hold about 49 nodes. The planned Black Friday capacity needed about 64 general nodes [13].

In the peak load test of 18 August 2026 the cluster scaled to about 75 % of the planned Black Friday capacity and stopped adding pods: routable pod addresses had exhausted the node subnets [1]. Version 1.1 rebuilt the cluster with pods in a non-routed /16, so a node now uses one routable address, and inbound traffic reaches pods only through the load balancers [1].

<a id="sec-egress"></a>

## Choosing a zone's egress

Each zone's application subnet has its own route table, whose default route points to the NAT gateway in the same zone. A zone failure removes one NAT gateway and the nodes behind it together; the others are unaffected [13].

<a id="sec-resources"></a>

# Resources

<a id="tbl-resources"></a>**Table 5.** Resources before and after the change [1] [4] [13]

| Resource | Version 1.0 | Version 1.1 |
| :--- | :--- | :--- |
| Nodes at planned peak | About 64 needed; about 49 possible | About 64; room for about 128 |
| Load test result | About 75 % of planned peak | Full test passed with room for twice the planned peak |
| Routable addresses used per region | Node subnets exhausted at the test | About 1,400 of 4,096 |
| Replication between hubs | — | About 40 Mbit/s at peak |

<a id="sec-error_handling"></a>

# Error Handling

<a id="tbl-errors"></a>**Table 6.** Failures and their handling

| Failure | Effect | Handling |
| :--- | :--- | :--- |
| One zone lost | Its nodes, balancer backends, endpoints and NAT gateway go | Balancer health checks; other zones' routes unaffected |
| Address use near the limit | New nodes cannot start | Alarm at 80 % of each subnet |
| Hub firewall failure | Paths to the data centre and colocation fail | Network team's firewall pair; the public path is unaffected |
| Interconnect lost | In year 1, warehouse calls stop: the data centre has one interconnect | A recorded risk until the two colocation hubs, each with two interconnects to two provider locations, take over [1] [14] |

<a id="sec-configuration"></a>

# Configuration

All of it is code: the spoke, its subnets, route tables, security groups, NAT gateways and private endpoints are created by the infrastructure pipeline from the platform's repository, with the landing zone's modules for the attachment and the DNS [8]. The cluster's pod range is a parameter of the cluster module and defaults to the non-routed /16 for IPv4 clusters [1].

<a id="sec-test_approach"></a>

# Test Approach

- **Capacity.** A peak load test at twice the planned capacity before each peak; address use per subnet alarmed at 80 %.
- **Zones.** A monthly zone test in staging that removes one zone's nodes and private endpoints.
- **Paths.** Connection tests after every network change: from the edge, from outside the edge ranges, and from the data centre, later from each colocation hub.
- **Names.** Resolution checks from both regions in every failover test.

<a id="sec-traceability"></a>

# Traceability

<a id="tbl-lld-traceability"></a>**Table 7.** Requirements traceability matrix

| ID | Requirement | Design element | Test |
| :--- | :--- | :--- | :--- |
| NR-01 | The platform's production network fits the /20 the landing zone allocates per region and leaves room for twice the planned Black Friday peak. | Subnet plan; non-routed pod range | Peak load test at 2x planned capacity in staging; address use per subnet alarmed at 80 % |
| NR-02 | Traffic from the internet reaches the platform only through the edge provider. | Entry subnets; balancer allow-list of the edge provider's ranges and secret header | Pipeline check: no public address outside the entry subnets; probe from outside the edge ranges refused |
| NR-03 | Data services are reached only from the application subnets, through private endpoints. | Data subnets; security groups; landing zone guardrail | Pipeline check of public access flags; connection test from the entry subnet refused |
| NR-04 | A zone failure leaves every path of checkout working from the other two zones. | Three zones for every subnet; NAT gateway and route table per zone | Monthly zone test in staging removing one zone's nodes and endpoints |
| NR-05 | Warehouse systems in the data centre, and later in colocation, reach the platform without crossing the internet. | Transit hub production route table; interconnects; central firewalls | Connection test from each on-premises hub after every hub change |
| NR-06 | The database replica in the second region receives changes within its 5-minute recovery point. | Peering between the transit hubs | Replication lag alert above 1 minute |
| NR-07 | Names resolve the same way from both regions and from the data centre and colocation. | Private zone per environment; private endpoint zones linked to both regions' resolvers | Resolution check from both regions in every failover test |

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 10.6: Worked Example — A Network for the Order Platform in Two Regions*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch10-virtual-and-data-centre-network-design.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 1.6: Worked Example — The Infrastructure Design of the New Order Platform*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch01-cloud-and-network-architecture-foundations.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 10.3: Using the Landing Zone Network*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch10-virtual-and-data-centre-network-design.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 10.2: Hub and Spoke and Shared Network Services*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch10-virtual-and-data-centre-network-design.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 10.4: Data Centre Fabrics: Spine-Leaf, EVPN and VXLAN*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch10-virtual-and-data-centre-network-design.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 3.6: Worked Example — Rebuilding Search on Managed Services*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch03-cloud-service-models-and-building-blocks.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 10.5: Address Plans for Solutions*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch10-virtual-and-data-centre-network-design.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 10.1: Virtual Networks and Subnets*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch10-virtual-and-data-centre-network-design.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 12.1: Layer 4 and Layer 7 Load Balancing*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch12-load-balancing.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 11.2: Private Endpoints and Private Service Access*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch11-connectivity-patterns.qmd
11. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 11.1: Peering and Transit*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch11-connectivity-patterns.qmd
12. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 13.4: WAF and DDoS Protection at the Edge*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch13-dns-cdn-and-edge.qmd
13. DocForge cloud and network architecture examples (2026). *A network for the order platform in two regions, private paths to models and an entry that moves checkout in steps: illustrative assumptions (cases/two-region-network/assumptions.yaml)*.
14. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 11.5: Dedicated Links in Solution Designs*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch11-connectivity-patterns.qmd
15. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 12.6: Worked Example — Shifting Checkout Traffic between Regions*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch12-load-balancing.qmd
