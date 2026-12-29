---
title: "Business Case: Halving the Order Platform's Transfer Charges"
doc_type: "business-case"
subtitle: "Full business case for changing the three data flows that cause most of EUR 41,000 a month in transfer and processing charges"
proposal: "Spend about EUR 60,000 of engineering effort once and about EUR 1,000 a month in nodes to change the three largest data flows of the order and data platforms, and enable compression on replication to the second region, so that transfer and processing charges fall from about EUR 41,000 to about EUR 20,000 a month"
stage: "fbc"
sponsor: "Head of digital commerce"
currency: "EUR thousand"
discount_rate: 8
version: "1.1.0"
status: "Approved"
owner: "Cloud and network architect, order platform"
language: "en"
date: "2028-05-12"
data:
  objectives: "data/objectives.yaml"
  csfs: "data/csfs.yaml"
  options: "data/options.csv"
  cashflows: "data/cashflows.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Cloud and network architect, order platform"
  reviewers:
    - "Finance partner"
    - "Platform team lead"
    - "Data platform lead"
  approvers:
    - "Design authority"
    - "Head of digital commerce"
  history:
    - version: "1.0.0"
      date: "2027-09-17"
      author: "Cloud and network architect, order platform"
      changes: "Flows with volumes and charges, four options, appraisal and recommendation; approved"
    - version: "1.1.0"
      date: "2028-05-12"
      author: "Cloud and network architect, order platform"
      changes: "Review after the changes: about EUR 19,000 a month in April 2028; the zone overload of 21 February and its fixes. The cases of version 1.0 are unchanged"
---

# Executive Summary {#sec-executive_summary}

The order platform and the data platform pay about **EUR 41,000 a month** in data transfer and processing charges. That is the third-largest cost of the order platform, after cluster nodes and the managed database, and nobody could say which flows caused it [@pt-handbook-18-6] [@pt-handbook-18-1].

The architecture review of July 2027 raised it as a finding. The architect added volumes and charges to the main data flows in the network view. Five flows explain the whole amount, and three of them about 78 % of it [@pt-handbook-18-6]. This case recommends changing those three, and enabling compression on replication to the second region while leaving that replication otherwise as recovery needs it [@pt-handbook-18-6]. The changes cost about EUR 60,000 of engineering effort once and about EUR 1,000 a month in nodes; they are expected to bring the charges to about EUR 20,000 a month, a saving of about EUR 250,000 a year [@pt-assumptions].

<!-- standards -->

# Strategic Case {#sec-strategic_case}

The order platform's unit cost is cost per order. Tagging and account rules allocate about 95 % of its costs to it, and shared hub costs are split by traffic [@pt-handbook-18-2]. Transfer charges were allocated, but not explained: they arrive on the bill as charges per zone, per region and per gigabyte processed, and no single resource shows them [@pt-handbook-18-3].

| Flow | Path | Monthly charges | Change proposed |
| :--- | :--- | ---: | :--- |
| Data platform reading order archives | Object storage through NAT gateways, paying processing on every gigabyte | About 14,000 | Gateway endpoint for object storage |
| Event broker replication and consumers | Replicas and consumers in other zones | About 11,000 | Consumers read from replicas in their own zone |
| Service calls across zones | Calls spread evenly across three zones | About 7,000 | Topology-aware routing, balanced instances per zone |
| Replication to the second region | Database and storage replication | About 6,000 | Compression enabled; unchanged otherwise |
| Other | Telemetry, partner APIs, internet egress | About 3,000 | No change |
| **Total** | | **About 41,000** | |

: Transfer and processing charges by flow, June 2027, in EUR [@pt-handbook-18-6] {#tbl-flows}

```diagram
type: c4-container
id: fig-flows
title: "The five flows and their monthly charges before the changes"
alt: "The order services in three zones send events to the event broker, whose replicas and consumers in other zones cost about 11,000 euros a month, and call each other across zones for about 7,000. The data platform reads order archives from object storage through NAT gateways for about 14,000. Replication to the second region costs about 6,000. Other traffic costs about 3,000."
elements:
  - {id: svc, kind: container, label: "Order services", technology: "Shared cluster, three zones", description: "Calls across zones about 7,000", at: [0, 0]}
  - {id: broker, kind: container, label: "Event broker", technology: "Managed broker", description: "Replicas in three zones", at: [0, 1]}
  - {id: dp, kind: system, external: true, label: "Data platform", description: "Consumers and archive readers", at: [0, 2]}
  - {id: nat, kind: container, label: "NAT gateways", technology: "One per zone", description: "Processing per gigabyte", at: [1, 2]}
  - {id: arch, kind: container, label: "Order archives", technology: "Object storage", description: "Daily order files", at: [1, 1]}
  - {id: r2, kind: system, external: true, label: "Second EU region", description: "Recovery replicas", at: [1, 0]}
relations:
  - {from: svc, to: broker, label: "Events", technology: "Across zones"}
  - {from: broker, to: dp, label: "About 11,000", technology: "Cross-zone reads"}
  - {from: dp, to: nat, label: "About 14,000", technology: "Archive reads"}
  - {from: nat, to: arch, label: "Storage API", technology: "HTTPS"}
  - {from: svc, to: r2, label: "About 6,000", technology: "Replication"}
```

The figure is the network view as the architect redrew it: the same components as before, with a volume and a charge on each main flow. A network view without volumes hides the cost; with them, transfer charges become part of the review [@pt-handbook-18-3].

<!-- spending-objectives -->

# Economic Case {#sec-economic_case}

<!-- critical-success-factors -->

<!-- options-longlist -->

**How benefits and costs are counted.** No change is the baseline, with no cost or benefit of its own. Benefits are the expected monthly savings against June 2027, counted from the first year after the changes: about EUR 12,000 a month for the gateway endpoint alone and about EUR 21,000 a month for the three flows with compression [@pt-assumptions]. Costs are the engineering effort in year 0, about EUR 10,000 for the gateway endpoint alone and about EUR 60,000 for the full change, and about EUR 1,000 a month of nodes for balanced and minimum pods per zone [@pt-assumptions]. Growth in order volume would raise every option's savings alike and is left out.

<!-- economic-appraisal -->

**Why the gateway endpoint alone is not enough.** It is the cheapest change and the largest single saving: traffic to object storage through a NAT gateway pays processing on every gigabyte, and a gateway endpoint for storage removes that charge [@pt-handbook-18-3]. But it leaves the cross-zone flows untouched, about EUR 18,000 a month, and those grow with every order [@pt-handbook-18-6].

**Why less replication left the short list.** Replication to the second region is the fourth flow, about EUR 6,000 a month. Replicating only tier 1 data and rebuilding the rest from backups would save more, but the order platform's recovery point of 5 minutes and its warm standby depend on that replication. The decision is not a cost decision, and recovery replication stays as it is, apart from compression [@pt-handbook-18-6].

## What would change the answer {#sec-sensitivity}

| Case | Gateway endpoint only | Three flows | What it means |
| :--- | :--- | :--- | :--- |
| As appraised | About EUR 12,000 a month saved | About EUR 21,000 a month saved | Three flows |
| Cross-zone savings half the estimate | Unchanged | About EUR 17,000 a month saved | Three flows still ahead |
| Topology-aware routing withdrawn after an incident | Unchanged | About EUR 18,000 a month saved | Three flows, but less margin |
| Order volume up 10 % | Savings grow slightly | Savings grow more, because cross-zone flows follow orders | Three flows |

: Sensitivity of the savings [@pt-assumptions] {#tbl-sensitivity}

**Resilience is the open question, not money.** Preferring the same zone keeps resilience and cuts most cross-zone charges, provided each zone holds enough instances [@pt-handbook-18-3]. Routing that keeps traffic in a zone with too few pods sends it to pods that cannot carry it. The design therefore asks for balanced instances per zone, and the management case watches it [@pt-handbook-18-3].

## How the benefits arise {#sec-benefits_map}

| Enabler | Change | Benefit | Measure |
| :--- | :--- | :--- | :--- |
| Gateway endpoint for object storage | Archive reads leave the NAT path | No processing charge on archive reads | Gigabytes processed by NAT gateways |
| Zone-local replica reads | Consumers read the broker replica in their own zone | Less broker traffic across zones | Cross-zone gigabytes of the broker |
| Topology-aware routing | Services prefer pods in the same zone | Less call traffic across zones | Cross-zone gigabytes of service calls |
| Compression on replication | Fewer bytes to the second region | Lower cross-region charges | Replicated gigabytes per order |
| Flow volumes in the network view | Charges visible in design reviews | New costly flows seen before the bill | Flows with a volume and a charge |

: Benefits map [@pt-handbook-18-3] [@pt-handbook-18-6] {#tbl-benefits}

# Commercial Case {#sec-commercial_case}

No purchase is needed. Every change uses a feature the primary provider, the managed broker or the shared clusters already offer: gateway endpoints for object storage, reads from the nearest replica, topology-aware routing and compression [@pt-handbook-18-3]. The discounts of the provider commitment apply to the remaining charges as to any other; the commitment's minimums are unaffected by a saving of this size [@pt-assumptions].

# Financial Case {#sec-financial_case}

The engineering effort, about 14 person-weeks across the platform, data platform and order teams, comes from the platform team's plan for the second and third quarters [@pt-assumptions]. The added nodes, about EUR 1,000 a month, fall below the EUR 2,000 a month above which an infrastructure change needs the solution architect's approval; they are approved here all the same, because they belong to this case [@pt-handbook-18-5]. Savings show in the order platform's cost per order from the month each change is complete [@pt-handbook-18-2].

# Management Case {#sec-management_case}

The cloud and network architect owns the case; the finance partner checks the savings on each month's bill; the platform team makes the changes one at a time, each with its own way back [@pt-assumptions].

| Milestone | Date | Evidence |
| :--- | :--- | :--- |
| Gateway endpoint for archive reads | October 2027 | NAT processed gigabytes before and after |
| Zone-local reads from broker replicas | January 2028 | Broker cross-zone gigabytes |
| Topology-aware routing with balanced pods per zone | February 2028 | Cross-zone gigabytes of service calls; pods per zone |
| Compression on replication | March 2028 | Replicated gigabytes per order |
| Fitness function on storage traffic through NAT | March 2028 | A warning in a test pull request |
| Review on the bill | May 2028 | April's charges by flow |

: Delivery plan [@pt-assumptions] {#tbl-delivery}

The gateway endpoint goes in before the peak season of month 22, October 2027, because it changes one route for one reader. The routing changes wait until after the peak, so that none of them meets its first December untested [@pt-assumptions].

## Review after the changes, May 2028 {#sec-review}

The changes went in as planned: the gateway endpoint on 4 October 2027, zone-local reads on 17 January 2028, topology-aware routing on 7 February and compression on 6 March 2028 [@pt-assumptions]. In April 2028, the first full month at the new level, transfer and processing charges were about **EUR 19,000**, against the EUR 20,000 the case expected [@pt-handbook-18-6] [@pt-assumptions].

| Flow | Before | April 2028 |
| :--- | ---: | ---: |
| Archive reads | About 14,000 | About 2,000 |
| Broker replication and consumers | About 11,000 | About 4,000 |
| Service calls across zones | About 7,000 | About 4,000 |
| Replication to the second region | About 6,000 | About 5,000 |
| Other | About 3,000 | About 4,000 |
| **Total** | **About 41,000** | **About 19,000** |

: Charges by flow before and after, in EUR a month [@pt-handbook-18-6] [@pt-assumptions] {#tbl-after}

The saving had a price. On 21 February 2028, two weeks after topology-aware routing was enabled, a node replacement left one zone with fewer pods of the inventory service. Routing kept sending that zone's traffic to its own pods, which overloaded, and inventory latency in that zone rose to three seconds for 20 minutes [@pt-handbook-18-6] [@pt-assumptions]. The service gained a minimum number of pods per zone, and routing now falls back to all zones when instances are unbalanced [@pt-handbook-18-6]. The fallback costs some of the cross-zone saving, which is why service calls ended at about EUR 4,000 rather than lower [@pt-assumptions].

Two things now keep the saving. The flow volumes are part of the network view, and every design review sees them. A fitness function warns in any pull request that adds storage traffic through NAT [@pt-handbook-18-6] [@pt-handbook-18-5]. The review kept the case closed; the next look at transfer charges is part of the yearly cost review [@pt-assumptions].
