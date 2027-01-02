# Business Case: Halving the Order Platform's Transfer Charges

*Full business case for changing the three data flows that cause most of EUR 41,000 a month in transfer and processing charges*

2028-05-12
<a id="sec-executive_summary"></a>

# Executive Summary

The order platform and the data platform pay about **EUR 41,000 a month** in data transfer and processing charges. That is the third-largest cost of the order platform, after cluster nodes and the managed database, and nobody could say which flows caused it [1] [2].

The architecture review of July 2027 raised it as a finding. The architect added volumes and charges to the main data flows in the network view. Five flows explain the whole amount, and three of them about 78 % of it [1]. This case recommends changing those three, and enabling compression on replication to the second region while leaving that replication otherwise as recovery needs it [1]. The changes cost about EUR 60,000 of engineering effort once and about EUR 1,000 a month in nodes; they are expected to bring the charges to about EUR 20,000 a month, a saving of about EUR 250,000 a year [3].

This document follows [HM Treasury, Guidance on developing business cases: the Five Case Model (2026)](https://www.gov.uk/government/publications/guidance-on-developing-business-cases/guidance-on-developing-business-cases-for-projects-and-programmes) and [HM Treasury, The Green Book: appraisal and evaluation in central government (2026)](https://www.gov.uk/government/publications/the-green-book--2/the-green-book-2026). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-strategic_case"></a>

# Strategic Case

The order platform's unit cost is cost per order. Tagging and account rules allocate about 95 % of its costs to it, and shared hub costs are split by traffic [4]. Transfer charges were allocated, but not explained: they arrive on the bill as charges per zone, per region and per gigabyte processed, and no single resource shows them [5].

<a id="tbl-flows"></a>**Table 1.** Transfer and processing charges by flow, June 2027, in EUR [1]

| Flow | Path | Monthly charges | Change proposed |
| :--- | :--- | ---: | :--- |
| Data platform reading order archives | Object storage through NAT gateways, paying processing on every gigabyte | About 14,000 | Gateway endpoint for object storage |
| Event broker replication and consumers | Replicas and consumers in other zones | About 11,000 | Consumers read from replicas in their own zone |
| Service calls across zones | Calls spread evenly across three zones | About 7,000 | Topology-aware routing, balanced instances per zone |
| Replication to the second region | Database and storage replication | About 6,000 | Compression enabled; unchanged otherwise |
| Other | Telemetry, partner APIs, internet egress | About 3,000 | No change |
| **Total** | | **About 41,000** | |

<a id="fig-flows"></a>

![The order services in three zones send events to the event broker, whose replicas and consumers in other zones cost about 11,000 euros a month, and call each other across zones for about 7,000. The data platform reads order archives from object storage through NAT gateways for about 14,000. Replication to the second region costs about 6,000. Other traffic costs about 3,000.](draft_files/diagram-1.svg)

Figure 1. Container diagram: The five flows and their monthly charges before the changes

The figure is the network view as the architect redrew it: the same components as before, with a volume and a charge on each main flow. A network view without volumes hides the cost; with them, transfer charges become part of the review [5].

<a id="tbl-spending-objectives"></a>**Table 2.** SMART spending objectives

| ID | Spending objective | Measure | Target | By |
| :--- | :--- | :--- | :--- | :--- |
| SO-1 | Cut transfer and processing charges of the order and data platforms | Monthly transfer and processing charges | About EUR 20,000 or less | 2028-04-30 |
| SO-2 | Know which flows cause the charges | Share of monthly charges assigned to a named flow in the network view | At least 90% | 2027-10-31 |
| SO-3 | Keep recovery as designed | Replication lag to the second region at the December peak | Within the 5-minute recovery point | 2028-12-31 |
| SO-4 | Keep the saving | Pull requests adding storage traffic through NAT without a warning | None | 2028-03-31 |

<a id="sec-economic_case"></a>

# Economic Case

<a id="tbl-critical-success-factors"></a>**Table 3.** Critical success factors

| ID | Critical success factor | Description |
| :--- | :--- | :--- |
| CSF-1 | **Strategic fit and business needs** | Lowers cost per order without weakening the recovery objectives of the order platform |
| CSF-2 | **Potential value for money** | Highest net present value of monthly savings over three years after the cost of the changes |
| CSF-3 | **Supplier capacity and capability** | Uses features the primary provider and the managed services already offer; no new supplier |
| CSF-4 | **Potential affordability** | Engineering effort fits the platform team's plan for the second and third quarters |
| CSF-5 | **Potential achievability** | Each change can be made and reverted on its own, outside the peak season |

<a id="tbl-options-longlist"></a>**Table 4.** Long list of options

| Option | Kind | CSFs met | Outcome |
| :--- | :--- | :--- | :--- |
| **O-1** No change | Business as usual | CSF-3, CSF-4, CSF-5 | Shortlisted |
| **O-2** Gateway endpoint only | Do minimum | CSF-1, CSF-3, CSF-4, CSF-5 | Shortlisted |
| **O-3** The three largest flows | Preferred way forward | All | Shortlisted |
| **O-4** Three largest flows and less replication | More ambitious | CSF-2, CSF-3 | Discarded: Fails strategic fit: weakens the recovery point the continuity plan promises for order data and the second region's warm standby |

**How benefits and costs are counted.** No change is the baseline, with no cost or benefit of its own. Benefits are the expected monthly savings against June 2027, counted from the first year after the changes: about EUR 12,000 a month for the gateway endpoint alone and about EUR 21,000 a month for the three flows with compression [3]. Costs are the engineering effort in year 0, about EUR 10,000 for the gateway endpoint alone and about EUR 60,000 for the full change, and about EUR 1,000 a month of nodes for balanced and minimum pods per zone [3]. Growth in order volume would raise every option's savings alike and is left out.

<a id="tbl-economic-appraisal"></a>**Table 5.** Economic appraisal of the short list (discounted at 8%, costs include optimism bias)

| Shortlisted option | PV costs (EUR thousand) | PV benefits (EUR thousand) | NPSV (EUR thousand) | BCR |
| :--- | ---: | ---: | ---: | ---: |
| **O-3 The three largest flows** | 105 | 649 | 545 | 6.21 |
| O-2 Gateway endpoint only | 11 | 371 | 360 | 33.74 |
| O-1 No change | 0 | 0 | 0 | — |

**Why the gateway endpoint alone is not enough.** It is the cheapest change and the largest single saving: traffic to object storage through a NAT gateway pays processing on every gigabyte, and a gateway endpoint for storage removes that charge [5]. But it leaves the cross-zone flows untouched, about EUR 18,000 a month, and those grow with every order [1].

**Why less replication left the short list.** Replication to the second region is the fourth flow, about EUR 6,000 a month. Replicating only tier 1 data and rebuilding the rest from backups would save more, but the order platform's recovery point of 5 minutes and its warm standby depend on that replication. The decision is not a cost decision, and recovery replication stays as it is, apart from compression [1].

<a id="sec-sensitivity"></a>

## What would change the answer

<a id="tbl-sensitivity"></a>**Table 6.** Sensitivity of the savings [3]

| Case | Gateway endpoint only | Three flows | What it means |
| :--- | :--- | :--- | :--- |
| As appraised | About EUR 12,000 a month saved | About EUR 21,000 a month saved | Three flows |
| Cross-zone savings half the estimate | Unchanged | About EUR 17,000 a month saved | Three flows still ahead |
| Topology-aware routing withdrawn after an incident | Unchanged | About EUR 18,000 a month saved | Three flows, but less margin |
| Order volume up 10 % | Savings grow slightly | Savings grow more, because cross-zone flows follow orders | Three flows |

**Resilience is the open question, not money.** Preferring the same zone keeps resilience and cuts most cross-zone charges, provided each zone holds enough instances [5]. Routing that keeps traffic in a zone with too few pods sends it to pods that cannot carry it. The design therefore asks for balanced instances per zone, and the management case watches it [5].

<a id="sec-benefits_map"></a>

## How the benefits arise

<a id="tbl-benefits"></a>**Table 7.** Benefits map [5] [1]

| Enabler | Change | Benefit | Measure |
| :--- | :--- | :--- | :--- |
| Gateway endpoint for object storage | Archive reads leave the NAT path | No processing charge on archive reads | Gigabytes processed by NAT gateways |
| Zone-local replica reads | Consumers read the broker replica in their own zone | Less broker traffic across zones | Cross-zone gigabytes of the broker |
| Topology-aware routing | Services prefer pods in the same zone | Less call traffic across zones | Cross-zone gigabytes of service calls |
| Compression on replication | Fewer bytes to the second region | Lower cross-region charges | Replicated gigabytes per order |
| Flow volumes in the network view | Charges visible in design reviews | New costly flows seen before the bill | Flows with a volume and a charge |

<a id="sec-commercial_case"></a>

# Commercial Case

No purchase is needed. Every change uses a feature the primary provider, the managed broker or the shared clusters already offer: gateway endpoints for object storage, reads from the nearest replica, topology-aware routing and compression [5]. The discounts of the provider commitment apply to the remaining charges as to any other; the commitment's minimums are unaffected by a saving of this size [3].

<a id="sec-financial_case"></a>

# Financial Case

The engineering effort, about 14 person-weeks across the platform, data platform and order teams, comes from the platform team's plan for the second and third quarters [3]. The added nodes, about EUR 1,000 a month, fall below the EUR 2,000 a month above which an infrastructure change needs the solution architect's approval; they are approved here all the same, because they belong to this case [6]. Savings show in the order platform's cost per order from the month each change is complete [4].

<a id="sec-management_case"></a>

# Management Case

The cloud and network architect owns the case; the finance partner checks the savings on each month's bill; the platform team makes the changes one at a time, each with its own way back [3].

<a id="tbl-delivery"></a>**Table 8.** Delivery plan [3]

| Milestone | Date | Evidence |
| :--- | :--- | :--- |
| Gateway endpoint for archive reads | October 2027 | NAT processed gigabytes before and after |
| Zone-local reads from broker replicas | January 2028 | Broker cross-zone gigabytes |
| Topology-aware routing with balanced pods per zone | February 2028 | Cross-zone gigabytes of service calls; pods per zone |
| Compression on replication | March 2028 | Replicated gigabytes per order |
| Fitness function on storage traffic through NAT | March 2028 | A warning in a test pull request |
| Review on the bill | May 2028 | April's charges by flow |

The gateway endpoint goes in before the peak season of month 22, October 2027, because it changes one route for one reader. The routing changes wait until after the peak, so that none of them meets its first December untested [3].

<a id="sec-review"></a>

## Review after the changes, May 2028

The changes went in as planned: the gateway endpoint on 4 October 2027, zone-local reads on 17 January 2028, topology-aware routing on 7 February and compression on 6 March 2028 [3]. In April 2028, the first full month at the new level, transfer and processing charges were about **EUR 19,000**, against the EUR 20,000 the case expected [1] [3].

<a id="tbl-after"></a>**Table 9.** Charges by flow before and after, in EUR a month [1] [3]

| Flow | Before | April 2028 |
| :--- | ---: | ---: |
| Archive reads | About 14,000 | About 2,000 |
| Broker replication and consumers | About 11,000 | About 4,000 |
| Service calls across zones | About 7,000 | About 4,000 |
| Replication to the second region | About 6,000 | About 5,000 |
| Other | About 3,000 | About 4,000 |
| **Total** | **About 41,000** | **About 19,000** |

The saving had a price. On 21 February 2028, two weeks after topology-aware routing was enabled, a node replacement left one zone with fewer pods of the inventory service. Routing kept sending that zone's traffic to its own pods, which overloaded, and inventory latency in that zone rose to three seconds for 20 minutes [1] [3]. The service gained a minimum number of pods per zone, and routing now falls back to all zones when instances are unbalanced [1]. The fallback costs some of the cross-zone saving, which is why service calls ended at about EUR 4,000 rather than lower [3].

Two things now keep the saving. The flow volumes are part of the network view, and every design review sees them. A fitness function warns in any pull request that adds storage traffic through NAT [1] [6]. The review kept the case closed; the next look at transfer charges is part of the yearly cost review [3].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 18.6: Worked Example — A Design That Halved Transfer Charges*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch18-cost-aware-infrastructure.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 18.1: Cost Drivers in Cloud Designs*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch18-cost-aware-infrastructure.qmd
3. DocForge cloud and network architecture examples (2026). *Halving the transfer bill and getting through Black Friday, where the network hides its costs and limits: illustrative assumptions (cases/peak-and-transfer/assumptions.yaml)*.
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 18.2: Unit Costs per Request and per Order*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch18-cost-aware-infrastructure.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 18.3: Data Transfer and Network Charges*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch18-cost-aware-infrastructure.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 18.5: Cost as a Fitness Function*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch18-cost-aware-infrastructure.qmd
