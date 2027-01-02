# Customer Sign-in Runs in Both EU Regions before the Order Platform Goes Live

2026-04-14
<a id="sec-context"></a>

# Context and Problem Statement

Decision record 0001 gives the order platform a warm standby in the second EU region. When the resilience view was drawn in the fifth week of the design, it showed that the platform signs customers in through the customer identity service, and that this service runs only in the primary region [1]. A regional failure would leave the second region unable to accept logins: the order services would be running, and no customer could reach an account or a saved basket.

The identity service belongs to the digital identity team, not to the order platform, and nobody had listed it as a dependency of the platform's recovery. Should the order platform go live with this dependency, and if not, what must change?

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-drivers"></a>

# Decision Drivers

- Recovery within the 4-hour tolerance means recovery of what customers do, which starts with signing in [1].
- A dependency that runs in one region cancels the second region of everything that depends on it [2].
- The web shop and checkout move to the platform in October 2026, before the peak; any change must be ready by then [3].
- The identity service holds the most sensitive customer data, whose keys are held in the retailer's own key service, outside the provider [3].

<a id="sec-options"></a>

# Considered Options

- Accept the dependency and fail over identity by rebuilding it in the second region
- Deploy the identity service in the second region before go-live
- Let customers check out as guests during a regional failover

<a id="sec-outcome"></a>

# Decision Outcome

Chosen option: "Deploy the identity service in the second region before go-live", because sign-in is part of the important business service, and only a running deployment in the second region recovers it within the tolerance. The design authority made it the first of three conditions for go-live.

- **What runs where.** The identity service runs in both regions; its user store replicates to the second region; tokens issued in one region are accepted in the other [3].
- **Who does it.** The digital identity team, with the order platform's architect, on the identity team's roadmap for September 2026 [3].
- **The other conditions.** A regional failover test within six months of go-live, and a load test at the planned Black Friday volume before go-live [1].

<a id="sec-consequences"></a>

## Consequences

- Good, because a regional failure no longer leaves customers unable to sign in.
- Good, because the resilience view now lists every service the platform calls, with its regions; the list starts the next dependency review [2].
- Bad, because the identity team runs a second deployment and its replication, at a cost the order platform does not see.
- Bad, because sessions in the cache are lost on failover, and customers sign in again.
- Neutral, because the identity service's keys are held in the retailer's own key service, which both regions already reach.

<a id="sec-confirmation"></a>

## Confirmation

- A synthetic sign-in from the second region runs every five minutes.
- The staging rehearsal before go-live includes sign-in from the second region.
- The resilience view is reviewed against the platform's calls at every design review.

<a id="sec-pros-cons"></a>

# Pros and Cons of the Options

<a id="sec-option-rebuild"></a>

## Accept the dependency and rebuild identity on failover

- Good, because nothing changes before go-live.
- Bad, because rebuilding the identity service and its store in another region takes longer than the tolerance, and nobody has tried it.

<a id="sec-option-deploy"></a>

## Deploy the identity service in the second region

- Good, because sign-in recovers with the rest of the platform.
- Bad, because it costs the identity team work and money, and it must be ready before go-live.

<a id="sec-option-guest"></a>

## Guest checkout during a failover

- Good, because new orders could still be placed.
- Bad, because accounts, saved baskets, partner APIs and returns would not work, and guest checkout needs its own fraud rules.

<a id="sec-more"></a>

# More Information

Appended on 20 October 2026: the identity service runs in both regions since 21 September 2026. The staging rehearsal of 6 October 2026 signed customers in from the second region after the replica was promoted [3].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 1.6: Worked Example — The Infrastructure Design of the New Order Platform*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch01-cloud-and-network-architecture-foundations.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Cloud and Network Architecture Handbook, Section 15.3: Hidden Dependencies*. https://github.com/cesarcastrocuba/handbook-cloud-network-architecture/blob/main/manuscript/chapters/ch15-availability-and-multi-zone.qmd
3. DocForge cloud and network architecture examples (2026). *The infrastructure design of the new order platform, and a sign-in that lived in one region: illustrative assumptions (cases/order-platform-design/assumptions.yaml)*.
