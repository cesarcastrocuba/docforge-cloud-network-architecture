# Reference Architecture: Private Connectivity and Edge Delivery for Solutions

*How a solution reaches private services, model providers and its customers, and the lessons of a promotion and a fallback test*

2028-02-29
<a id="sec-purpose_and_scope"></a>

# Purpose and Scope

Every solution of Quillmere Retail Group needs the same few paths: from its services to private data and platform services, to model providers, and from customers to its front door. The order platform designed them first, in its production spokes [1] [2]. This reference architecture makes them the default for every solution in both EU regions, so that each design applies them instead of inventing them.

It covers private service access, shared endpoints, DNS, protected public entry, edge delivery, private paths to model providers, access for people and partner connections. The landing zone's hubs and the colocation fabrics are the network team's own design; the store WAN belongs to the enterprise network.

This document follows [TOGAF Standard, 10th Edition, building blocks and the Enterprise Continuum](https://www.opengroup.org/togaf) and [C4 model](https://c4model.com). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-problem_and_context"></a>

# Problem and Context

The landing zone gives each solution a spoke attached to a transit hub in each region [1]. What the solution builds inside differs from team to team unless it is written down, and the differences show only when a path is used for the first time: in a failover, or at a promotion. In years 1 and 2 every account of the retailer connected to the regional transit hub. Production and non-production used separate route tables, and central firewalls inspected traffic to colocation and the internet [3].

<a id="sec-principles_applied"></a>

# Principles Applied

- **Private by default.** Data services are reached through private endpoints; public access is off by guardrail [4].
- **One way in.** Public traffic reaches a solution only through the edge provider [5].
- **Every region alike.** What works in one region must resolve and route the same way in the other [6].
- **Prices and stock stay home.** The edge serves and shapes content; business data is decided in the solution [7].

<a id="sec-architecture_overview"></a>

# Architecture Overview

[Figure 1](#fig-overview) shows a solution's paths in one region.

<a id="fig-overview"></a>

![Customers reach the edge provider, which applies web protection and caching and forwards to the solution's load balancer in its production spoke. The solution's services reach data services through private endpoints in the spoke, and key management and the model gateway through shared endpoints in the transit hub. The model gateway reaches the provider's models through a private endpoint. The hub connects the spoke to colocation through central firewalls.](draft_files/diagram-1.svg)

Figure 1. Container diagram: A solution's paths in one region

<a id="sec-names"></a>

## Names in both regions

Each private endpoint has a private DNS zone that maps the service's name to the endpoint's address. The zone must be linked to the resolvers of **both** regions. A zone linked only to the first region's resolvers leaves the second region resolving the name to the service's public address, where public access is off [6]. The landing zone module that creates a private zone now links it to both regions, and resolution checks from each region join every failover drill (SBB-04).

Public names live in one public zone with steered records for the web shop and the APIs; internal services use a private zone per environment, created by the deployment pipeline [8].

<a id="sec-models"></a>

## Private paths to model providers

<a id="tbl-models"></a>**Table 1.** Private paths to model providers [6]

| Path | Design | DNS |
| :--- | :--- | :--- |
| Gateway to the primary provider's models | Private endpoint in each region's AI platform network; public access off | Private zone for the model service domain |
| Gateway to the external developer's service | Private connectivity offered by the developer through the primary provider; egress allow-list as fallback | Private zone for the developer's domain |
| Applications to the gateway | Shared private endpoint in each hub | Private zone for the gateway name |
| Agents to the gateway | Same shared endpoint, separate policy | Same zone |

The model gateway runs in the AI platform account in both EU regions. Since the December quota event of year 2, its fallback route points to the private endpoint in the second region [6].

<a id="sec-edge"></a>

## Edge delivery

The web shop serves nine countries from one domain with country paths; the edge provider has locations in all nine [9]. Catalogue pages are cached for five minutes per country [10]. Edge functions select the country, add security headers and resize images; prices and stock stay in the order platform [7].

<a id="tbl-images"></a>**Table 2.** Product image delivery [11]

| Concern | Design |
| :--- | :--- |
| Origin | Object storage in the primary region, replicated to the second region; access only from the CDN |
| Shielding | Shield cache near the primary region |
| Sizes and formats | Resized at the edge on request, cached; modern formats where supported |
| Cache key | Path, size and format only |
| Lifetime | One year, with versioned file names on change |
| Failover | The CDN switches to the replica origin if the primary fails |

<a id="sec-architecture_building_blocks"></a>

# Architecture Building Blocks

<a id="tbl-reference-abbs"></a>**Table 3.** Architecture building blocks (ABBs) by domain

| ID | Domain | Name | Description | Owner |
| :--- | :--- | :--- | :--- | :--- |
| REF-01 | Technology | Production spoke per region | A virtual network per region and environment with entry; application and data subnets in three zones; attached to the regional hub | Head of cloud platform |
| REF-02 | Technology | Segmented transit | Three route tables in each hub: production; non-production and shared services; production reaches shared services and colocation but not non-production | Network team lead |
| REF-03 | Technology | Private service access | Data and platform services reached through private endpoints; public access off by guardrail | Security architecture |
| REF-04 | Technology | Shared endpoints in the hub | Services every solution uses reached once per region through the hub: key management and the model gateway | Network team lead |
| REF-05 | Technology | Names resolved alike everywhere | Private zones linked to the resolvers of both regions and forwarded from colocation; a public zone with steered records | Network team lead |
| REF-06 | Technology | Protected public entry | Public traffic only through the edge provider's web firewall and DDoS protection; origins accept only the edge ranges and a secret header | Security architecture |
| REF-07 | Technology | Edge delivery | Static content and images cached at the edge with a lean cache key; country selection; security headers and resizing at the edge; prices and stock stay in the solution | Network team lead |
| REF-08 | Technology | Private paths to model providers | Model traffic over private endpoints or the developer's private connectivity; egress allow-list as fallback; a route to the same model in the second region | AI platform architect |
| REF-09 | Technology | Access for people | Zero trust access for remote users; privileged access management for administrators | Security architecture |
| REF-10 | Technology | Partner connections | Partners through APIs or exchange links; temporary tunnels only until an exchange link is ready | Network team lead |

<a id="sec-solution_building_blocks"></a>

# Solution Building Blocks

<a id="tbl-reference-sbbs"></a>**Table 4.** Solution building blocks (SBBs)

| ID | Name | Realises | Standard | Lifecycle | Owner |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SBB-01 | Landing zone network module | REF-01, REF-02 | — | Current | Cloud foundation team |
| SBB-02 | Provider private endpoints | REF-03 | — | Current | Solution teams |
| SBB-03 | Hub shared endpoints | REF-04 | — | Current | Network team lead |
| SBB-04 | Hub resolvers with zone links in both regions | REF-05 | — | Current | Network team lead |
| SBB-05 | Edge provider with web firewall and DDoS protection | REF-06, REF-07 | — | Current | Network team lead |
| SBB-06 | Image delivery from object storage | REF-07 | — | Current | Catalogue team |
| SBB-07 | Model gateway private paths | REF-08 | — | Current | AI platform architect |
| SBB-08 | Zero trust access and privileged access management | REF-09 | — | Current | Security architecture |
| SBB-09 | Partner APIs and exchange links | REF-10 | — | Current | Network team lead |

<a id="sec-abb_coverage"></a>

## ABB Coverage

<a id="tbl-reference-coverage"></a>**Table 5.** ABB coverage by solution building blocks

| ABB ID | ABB Name | Domain | Realising SBBs | Coverage |
| :--- | :--- | :--- | :--- | :--- |
| REF-01 | Production spoke per region | Technology | SBB-01 | Current |
| REF-02 | Segmented transit | Technology | SBB-01 | Current |
| REF-03 | Private service access | Technology | SBB-02 | Current |
| REF-04 | Shared endpoints in the hub | Technology | SBB-03 | Current |
| REF-05 | Names resolved alike everywhere | Technology | SBB-04 | Current |
| REF-06 | Protected public entry | Technology | SBB-05 | Current |
| REF-07 | Edge delivery | Technology | SBB-05, SBB-06 | Current |
| REF-08 | Private paths to model providers | Technology | SBB-07 | Current |
| REF-09 | Access for people | Technology | SBB-08 | Current |
| REF-10 | Partner connections | Technology | SBB-09 | Current |

<a id="sec-key_decisions"></a>

# Key Decisions

<a id="tbl-decisions"></a>**Table 6.** Key decisions

| Decision | Choice | Reason |
| :--- | :--- | :--- |
| Data service access | Private endpoints per solution, not shared | Each solution's security groups and DNS stay its own [4] |
| Services every solution uses | Shared endpoints in the hub for keys and the model gateway | One endpoint per region instead of one per account [4] |
| Route separation | Three route tables per hub | A production spoke cannot reach non-production [12] |
| Image cache key | Path, size and format only | Tracking parameters created new cache objects for every email [11] |
| Image changes | Versioned names, one-year lifetime | No purges needed [11] |
| Remote users | Zero trust access; administrators on privileged access management from month 28 | No network-level access for users [13] |

<a id="sec-quality_attributes"></a>

# Quality Attributes

<a id="tbl-quality"></a>**Table 7.** Quality attributes

| Attribute | Target | Result |
| :--- | :--- | :--- |
| Model failover | Under a minute | Under a minute in the second fallback test, February 2028 [6] |
| Image cache hit ratio | Above 90 % | 61 % at the spring promotion; 96 % after the change [11] |
| Origin load | Image storage below its request limit at the peak | Origin requests about 90 % lower after the change [11] |
| Public exposure | No data service with public access | Guardrail; no exception [4] |

<a id="sec-variations_and_options"></a>

# Variations and Options

- **Small accounts.** A /23 per region instead of a /20, with the same tiers [14].
- **Model sources without private access.** An egress allow-list through the hub's firewalls, recorded as an exception [6].
- **Partners.** An API where the partner can call one; an exchange link otherwise; a temporary tunnel only until the exchange link is ready, as for the payment processor [15].

<a id="sec-constraints"></a>

# Constraints

- The landing zone's guardrails and route tables apply as built [1].
- Personal data in model traffic stays on private paths where the source offers one [6].
- Edge functions hold no prices, stock or personal data [7].

<a id="sec-conformance"></a>

# Conformance

A solution conforms when its data services have public access off, every private zone it creates is linked in both regions, its origins accept only the edge provider's ranges and secret header, and its cache rules pass the cache key check.

**What the spring promotion changed (version 1.1).** At the first spring promotion, marketing emails added tracking tags to image links, and the CDN rule included every query parameter in the cache key. Each email created new cache objects, the hit ratio fell to 61 % and image storage throttled [11]. The key was limited to path, size and format; the hit ratio rose to 96 % and origin requests fell by about 90 % [11]. A fitness function now warns when a rule adds parameters to the key [11].

**What the first model fallback test changed (version 1.2).** The December quota event of year 2 added a fallback route to the same model in the second region. In its first test, in January 2028, the gateway in the second region could not reach its models. The private zone of the model service was linked only to the first region's resolvers. The name resolved to the public address, and every call failed [6]. The zone was linked in both regions; the second test switched model traffic to the second region in under a minute [6].

<a id="sec-governance"></a>

# Governance

The network team lead owns this architecture; the design authority approves exceptions; each solution's architect shows conformance at the design review. The module that creates private zones and the cache key check are owned by the network team. The architecture is reviewed each September, before the peak season.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 10.3: Using the Landing Zone Network*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch10-virtual-and-data-centre-network-design.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 10.6: Worked Example — A Network for the Order Platform in Two Regions*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch10-virtual-and-data-centre-network-design.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 10.2: Hub and Spoke and Shared Network Services*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch10-virtual-and-data-centre-network-design.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 11.2: Private Endpoints and Private Service Access*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch11-connectivity-patterns.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 13.4: WAF and DDoS Protection at the Edge*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch13-dns-cdn-and-edge.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 11.6: Worked Example — Private Access to Model Endpoints*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch11-connectivity-patterns.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 13.5: Compute at the Edge*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch13-dns-cdn-and-edge.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 13.1: DNS Architecture for Solutions*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch13-dns-cdn-and-edge.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 13.2: Anycast and Global Delivery*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch13-dns-cdn-and-edge.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 13.3: Content Delivery Networks*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch13-dns-cdn-and-edge.qmd
11. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 13.6: Worked Example — Serving Product Images to Nine Countries*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch13-dns-cdn-and-edge.qmd
12. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 11.1: Peering and Transit*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch11-connectivity-patterns.qmd
13. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 11.4: Zero Trust Network Access*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch11-connectivity-patterns.qmd
14. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 10.5: Address Plans for Solutions*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch10-virtual-and-data-centre-network-design.qmd
15. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 11.3: Site-to-Site and User VPNs*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch11-connectivity-patterns.qmd
