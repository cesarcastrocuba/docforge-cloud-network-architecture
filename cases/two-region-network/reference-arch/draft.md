---
title: "Reference Architecture: Private Connectivity and Edge Delivery for Solutions"
doc_type: reference-arch
subtitle: "How a solution reaches private services, model providers and its customers, and the lessons of a promotion and a fallback test"
name: "Solution connectivity and edge delivery"
domain: "technology"
version: "1.2.0"
status: approved
owner: "Network team lead"
review_date: "2028-09-30"
language: en
date: "2028-02-29"
diagram_style: classic
data:
  building_blocks: "data/building_blocks.csv"
document_control:
  version: "1.2.0"
  status: "Approved"
  owner: "Network team lead"
  reviewers:
    - "Cloud and network architects of the four solutions"
    - "AI platform architect"
    - "Head of cloud platform"
    - "Security architecture"
  approvers:
    - "Design authority"
  history:
    - version: "1.0.0"
      date: "2027-01-26"
      author: "Network team lead"
      changes: "Spokes, segmented transit, private endpoints, shared endpoints, names, protected entry and edge delivery, from the order platform's design"
    - version: "1.1.0"
      date: "2027-09-28"
      author: "Network team lead"
      changes: "Private paths to model providers; lean cache key after the spring promotion"
    - version: "1.2.0"
      date: "2028-02-29"
      author: "Network team lead"
      changes: "Model fallback route to the second region after the December quota event; private zones linked in both regions after the first model fallback test"
---

# Purpose and Scope {#sec-purpose_and_scope}

Every solution of Quillmere Retail Group needs the same few paths: from its services to private data and platform services, to model providers, and from customers to its front door. The order platform designed them first, in its production spokes [@trn-handbook-10-3] [@trn-handbook-10-6]. This reference architecture makes them the default for every solution in both EU regions, so that each design applies them instead of inventing them.

It covers private service access, shared endpoints, DNS, protected public entry, edge delivery, private paths to model providers, access for people and partner connections. The landing zone's hubs and the colocation fabrics are the network team's own design; the store WAN belongs to the enterprise network.

<!-- standards -->

# Problem and Context {#sec-problem_and_context}

The landing zone gives each solution a spoke attached to a transit hub in each region [@trn-handbook-10-3]. What the solution builds inside differs from team to team unless it is written down, and the differences show only when a path is used for the first time: in a failover, or at a promotion. In years 1 and 2 every account of the retailer connected to the regional transit hub. Production and non-production used separate route tables, and central firewalls inspected traffic to colocation and the internet [@trn-handbook-10-2].

# Principles Applied {#sec-principles_applied}

- **Private by default.** Data services are reached through private endpoints; public access is off by guardrail [@trn-handbook-11-2].
- **One way in.** Public traffic reaches a solution only through the edge provider [@trn-handbook-13-4].
- **Every region alike.** What works in one region must resolve and route the same way in the other [@trn-handbook-11-6].
- **Prices and stock stay home.** The edge serves and shapes content; business data is decided in the solution [@trn-handbook-13-5].

# Architecture Overview {#sec-architecture_overview}

@fig-overview shows a solution's paths in one region.

```diagram
type: c4-container
id: fig-overview
title: "A solution's paths in one region"
orientation: landscape
alt: "Customers reach the edge provider, which applies web protection and caching and forwards to the solution's load balancer in its production spoke. The solution's services reach data services through private endpoints in the spoke, and key management and the model gateway through shared endpoints in the transit hub. The model gateway reaches the provider's models through a private endpoint. The hub connects the spoke to colocation through central firewalls."
relation_labels: technology
elements:
  - {id: cust, kind: person, label: "Customers", description: "Nine countries", at: [0, 0]}
  - {id: edge, kind: system, external: true, label: "Edge provider", description: "Firewall, DDoS, cache", at: [1, 0]}
  - {id: svc, kind: container, label: "Solution services", technology: "Production spoke", description: "Three zones", at: [1, 1]}
  - {id: pe, kind: database, label: "Data services", technology: "Private endpoints", description: "Public access off", at: [2, 1]}
  - {id: shared, kind: container, label: "Shared endpoints", technology: "Transit hub", description: "Keys, model gateway", at: [1, 2]}
  - {id: fw, kind: container, label: "Central firewalls", technology: "Transit hub", description: "Colocation, internet", at: [2, 2]}
  - {id: models, kind: system, external: true, label: "Model providers", description: "Private endpoint", at: [1, 3]}
boundaries:
  - {id: spoke, label: "Production spoke", contains: [svc, pe]}
  - {id: hub, label: "Transit hub", contains: [shared, fw]}
relations:
  - {from: cust, to: edge, label: "Requests", technology: "HTTPS"}
  - {from: edge, to: svc, label: "Origin", technology: "HTTPS, allow-list"}
  - {from: svc, to: pe, label: "Queries", technology: "Private link"}
  - {from: svc, to: shared, label: "Keys, models", technology: "Private link"}
  - {from: shared, to: models, label: "Inference", technology: "Private link"}
  - {from: svc, to: fw, label: "Colocation", technology: "Peering"}
```

## Names in both regions {#sec-names}

Each private endpoint has a private DNS zone that maps the service's name to the endpoint's address. The zone must be linked to the resolvers of **both** regions. A zone linked only to the first region's resolvers leaves the second region resolving the name to the service's public address, where public access is off [@trn-handbook-11-6]. The landing zone module that creates a private zone now links it to both regions, and resolution checks from each region join every failover drill (SBB-04).

Public names live in one public zone with steered records for the web shop and the APIs; internal services use a private zone per environment, created by the deployment pipeline [@trn-handbook-13-1].

## Private paths to model providers {#sec-models}

| Path | Design | DNS |
| :--- | :--- | :--- |
| Gateway to the primary provider's models | Private endpoint in each region's AI platform network; public access off | Private zone for the model service domain |
| Gateway to the external developer's service | Private connectivity offered by the developer through the primary provider; egress allow-list as fallback | Private zone for the developer's domain |
| Applications to the gateway | Shared private endpoint in each hub | Private zone for the gateway name |
| Agents to the gateway | Same shared endpoint, separate policy | Same zone |

: Private paths to model providers [@trn-handbook-11-6] {#tbl-models}

The model gateway runs in the AI platform account in both EU regions. Since the December quota event of year 2, its fallback route points to the private endpoint in the second region [@trn-handbook-11-6].

## Edge delivery {#sec-edge}

The web shop serves nine countries from one domain with country paths; the edge provider has locations in all nine [@trn-handbook-13-2]. Catalogue pages are cached for five minutes per country [@trn-handbook-13-3]. Edge functions select the country, add security headers and resize images; prices and stock stay in the order platform [@trn-handbook-13-5].

| Concern | Design |
| :--- | :--- |
| Origin | Object storage in the primary region, replicated to the second region; access only from the CDN |
| Shielding | Shield cache near the primary region |
| Sizes and formats | Resized at the edge on request, cached; modern formats where supported |
| Cache key | Path, size and format only |
| Lifetime | One year, with versioned file names on change |
| Failover | The CDN switches to the replica origin if the primary fails |

: Product image delivery [@trn-handbook-13-6] {#tbl-images}

# Architecture Building Blocks {#sec-architecture_building_blocks}

<!-- reference-abbs -->

# Solution Building Blocks {#sec-solution_building_blocks}

<!-- reference-sbbs -->

## ABB Coverage {#sec-abb_coverage}

<!-- reference-coverage -->

# Key Decisions {#sec-key_decisions}

| Decision | Choice | Reason |
| :--- | :--- | :--- |
| Data service access | Private endpoints per solution, not shared | Each solution's security groups and DNS stay its own [@trn-handbook-11-2] |
| Services every solution uses | Shared endpoints in the hub for keys and the model gateway | One endpoint per region instead of one per account [@trn-handbook-11-2] |
| Route separation | Three route tables per hub | A production spoke cannot reach non-production [@trn-handbook-11-1] |
| Image cache key | Path, size and format only | Tracking parameters created new cache objects for every email [@trn-handbook-13-6] |
| Image changes | Versioned names, one-year lifetime | No purges needed [@trn-handbook-13-6] |
| Remote users | Zero trust access; administrators on privileged access management from month 28 | No network-level access for users [@trn-handbook-11-4] |

: Key decisions {#tbl-decisions}

# Quality Attributes {#sec-quality_attributes}

| Attribute | Target | Result |
| :--- | :--- | :--- |
| Model failover | Under a minute | Under a minute in the second fallback test, February 2028 [@trn-handbook-11-6] |
| Image cache hit ratio | Above 90 % | 61 % at the spring promotion; 96 % after the change [@trn-handbook-13-6] |
| Origin load | Image storage below its request limit at the peak | Origin requests about 90 % lower after the change [@trn-handbook-13-6] |
| Public exposure | No data service with public access | Guardrail; no exception [@trn-handbook-11-2] |

: Quality attributes {#tbl-quality}

# Variations and Options {#sec-variations_and_options}

- **Small accounts.** A /23 per region instead of a /20, with the same tiers [@trn-handbook-10-5].
- **Model sources without private access.** An egress allow-list through the hub's firewalls, recorded as an exception [@trn-handbook-11-6].
- **Partners.** An API where the partner can call one; an exchange link otherwise; a temporary tunnel only until the exchange link is ready, as for the payment processor [@trn-handbook-11-3].

# Constraints {#sec-constraints}

- The landing zone's guardrails and route tables apply as built [@trn-handbook-10-3].
- Personal data in model traffic stays on private paths where the source offers one [@trn-handbook-11-6].
- Edge functions hold no prices, stock or personal data [@trn-handbook-13-5].

# Conformance {#sec-conformance}

A solution conforms when its data services have public access off, every private zone it creates is linked in both regions, its origins accept only the edge provider's ranges and secret header, and its cache rules pass the cache key check.

**What the spring promotion changed (version 1.1).** At the first spring promotion, marketing emails added tracking tags to image links, and the CDN rule included every query parameter in the cache key. Each email created new cache objects, the hit ratio fell to 61 % and image storage throttled [@trn-handbook-13-6]. The key was limited to path, size and format; the hit ratio rose to 96 % and origin requests fell by about 90 % [@trn-handbook-13-6]. A fitness function now warns when a rule adds parameters to the key [@trn-handbook-13-6].

**What the first model fallback test changed (version 1.2).** The December quota event of year 2 added a fallback route to the same model in the second region. In its first test, in January 2028, the gateway in the second region could not reach its models. The private zone of the model service was linked only to the first region's resolvers. The name resolved to the public address, and every call failed [@trn-handbook-11-6]. The zone was linked in both regions; the second test switched model traffic to the second region in under a minute [@trn-handbook-11-6].

# Governance {#sec-governance}

The network team lead owns this architecture; the design authority approves exceptions; each solution's architect shows conformance at the design review. The module that creates private zones and the cache key check are owned by the network team. The architecture is reviewed each September, before the peak season.
