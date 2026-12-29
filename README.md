# DocForge cloud and network architecture examples

Worked cloud and network architecture cases from the *Cloud and Network Architecture Handbook*,
each with the documents a cloud and network architect writes for it, built with
[DocForge](https://github.com/cesarcastrocuba/docforge) and its architecture pack.

Every case happens in the handbook's reference retailer, Quillmere Retail Group, the same
fictitious company as the
[enterprise architecture](https://github.com/cesarcastrocuba/docforge-enterprise-architecture),
[security architecture](https://github.com/cesarcastrocuba/docforge-security-architecture),
[data architecture](https://github.com/cesarcastrocuba/docforge-data-architecture) and
[enterprise cloud strategy](https://github.com/cesarcastrocuba/docforge-enterprise-cloud-strategy)
examples, so the documents of one case are the context of the next.

The library has a case site for each of its handbooks.
Architecture: [enterprise architecture](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/), [solutions architecture](https://cesarcastrocuba.github.io/docforge-solutions-architecture/) and [software architecture](https://cesarcastrocuba.github.io/docforge-software-architecture/).
Security: [security architecture](https://cesarcastrocuba.github.io/docforge-security-architecture/), [secure software delivery](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/) and [detection and response](https://cesarcastrocuba.github.io/docforge-detection-response/).
AI: [AI governance](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/), [AI systems architecture](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/) and [AI software engineering](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/).
Data: [data governance](https://cesarcastrocuba.github.io/docforge-data-governance/), [data architecture](https://cesarcastrocuba.github.io/docforge-data-architecture/) and [data engineering](https://cesarcastrocuba.github.io/docforge-data-engineering/).
Cloud and infrastructure: [enterprise cloud strategy](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/) and cloud and network architecture (this site).
The [library](https://cesarcastrocuba.github.io/handbooks-hub/) lists the handbooks and their cases.

## Cases

| Case | The question | Documents |
| --- | --- | --- |
| [The infrastructure design of the new order platform, and a sign-in that lived in one region](cases/order-platform-design/case.md) | What infrastructure lets the order platform take a December peak four times the average, recover from a database failure within an hour and from the loss of a region within its 4-hour tolerance, and stay cheap enough outside peak? | Solution architecture document, two decision records, quality scenarios, architecture review |
| [Six clusters for 180 services, five compute platforms, and a report that evicted checkout](cases/shared-clusters/case.md) | Which compute should each wave 3 application use, and how many Kubernetes clusters should six engineers run for fourteen teams, so that teams move quickly, the platform stays small and one team's workload cannot hurt another's? | Technology standards, decision record, postmortem |
| [A network for the order platform in two regions, private paths to models and an entry that moves checkout in steps](cases/two-region-network/case.md) | How should the order platform's network be laid out in each region, how should every solution reach private services and the internet's edge, and how should checkout traffic move between regions, so that the platform takes its peak, keeps data private and recovers within its tolerance? | Low-level design, reference architecture, decision record |
| [Finding the single zone in a multi-zone design, and rebuilding the order platform from the vault](cases/zone-and-region-recovery/case.md) | Does the order platform really survive the loss of a zone, of the region and of the production organization itself, and how is that shown before an incident shows otherwise? | Continuity plan, postmortem, gap analysis |
| [Mutual TLS for 38 services without a release freeze, and a night-time agent that may only do six things](cases/mesh-and-agents/case.md) | How do 38 services that release every week move from a flat cluster to strict mutual TLS before the peak, and how can an agent fix clusters at night without holding the rights to break them? | Migration plan, decision record, postmortem |
| [Halving the transfer bill and getting through Black Friday, where the network hides its costs and limits](cases/peak-and-transfer/case.md) | Where do the network's charges and limits hide in the order platform, and how are they found before the bill or the peak finds them? | Business case, readiness review, postmortem |

## Building

```bash
make check    # build every document of every case
make site     # build and check the whole site
```

Each case folder holds `case.md`, the brief, `assumptions.yaml`, the figures the handbook does not
give, and one folder per document named by its DocForge type. Sources cited with `[@id]` are in
[`resources/sources.yaml`](resources/sources.yaml).

## Licence

The cases and documents are licensed under CC BY-SA 4.0 ([`LICENSE`](LICENSE)); the build code under
MIT ([`LICENSE-CODE`](LICENSE-CODE)). See [`NOTICE.md`](NOTICE.md).
