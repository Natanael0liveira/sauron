# Sauron — Network Intelligence Ecosystem

Sauron is a network intelligence ecosystem built by me as part of Azion's
Network Engineering team. It brings information from multiple sources together
to transform distributed data into operational context and support engineering
decisions.

More than monitoring availability, Sauron helps answer questions such as:

- What happened?
- When did it happen?
- Which network path was used?
- Is the event related to traffic, routing, DDoS protection, or the control plane?
- How are network devices behaving?
- Which direct information from the devices confirms the diagnosis?
- Is the issue in the data plane or the control plane?
- How does the rest of the Internet see our prefixes?
- How do users and regions experience our services?

All data displayed in the screenshots is simulated and does not represent the
actual production environment.

## Why Sauron Exists

Operating a distributed network does not only mean collecting metrics. The
challenge is to connect different perspectives and transform isolated signals
into knowledge:

- global BGP routing visibility;
- traffic behavior;
- routing security and Internet exposure;
- DDoS detection and analysis;
- SD-WAN path quality;
- device events and control-plane statistics;
- external DNS and HTTP observability;
- global failures and service outages;
- interactive topologies and geographic proximity.

The goal is to reduce investigation time and provide a more contextual view of
network behavior.

## Core Capabilities

| Area | What the platform enables teams to observe |
|---|---|
| **BGP Path Analysis** | AS-PATH changes, announcements, withdrawals, collector perspectives, and historical routing behavior. |
| **Traffic Flows** | Traffic distribution by ASN, prefix, carrier, PoP, interface, and time period. |
| **DDoS Protection** | Detection and mitigation timelines, attack signatures, top talkers, historical patterns, and proximity to thresholds. |
| **Network Radar** | Hijacks, route leaks, RPKI-invalid announcements, amplifiers, exposed services, and reputation events. |
| **Internet / Service Outages** | Global failures and service interruptions integrated through IODA and Downdetector. |
| **Network Topology** | Interactive representation of switches, servers, transit providers, peerings, IXs, scrubbing, and redundancy. |
| **NetOps Troubleshooting** | Direct queries to network devices to support investigation, diagnosis, and operational validation. |
| **Global View** | External DNS and HTTP measurements, regional comparisons, latency, and response-time breakdowns. |
| **SD-WAN / IDPF** | Path quality, packet loss, latency, jitter, SLA, and decision history. |
| **Syslog & CoPP** | Device events, control changes, BGP, links, LAGs, and control-plane activity. |
| **Routing & Proximity** | Relationship between location, traffic, the PoP serving the traffic, and observed latency. |

## A Unified Operational View

```mermaid
flowchart LR
    A[Routing & BGP] --> E[Operational context]
    B[Traffic & flows] --> E
    C[DDoS & security] --> E
    D[Topology & control plane] --> E
    F[External DNS & HTTP] --> E
    E --> G[Faster investigation]
    E --> H[Engineering decisions]
    E --> I[Comparison across perspectives]
```

Sauron is designed to let an investigation start from one perspective and move
across other sources without losing context. For example, an unexpected traffic
change can be analyzed alongside BGP routing, device events, and DDoS protection
information.

Events occurring at the same time are not automatically treated as cause and
effect. The value is in making the perspectives needed to investigate their
relationship available.

## Typical Uses

### Incident Investigation

Correlate traffic, BGP, Syslog, control-plane, and DDoS signals to understand
what happened and in which order.

### Device Troubleshooting

Query network devices directly to validate states, interfaces, sessions, routes,
and other relevant information during an investigation.

### Traffic Engineering

Analyze traffic distribution, transit providers, PoPs, global paths, and
geographic proximity to evaluate peering and network expansion strategies.

### Routing Security

Investigate hijacks, route leaks, RPKI-invalid announcements, and unexpected
prefix changes.

### DDoS Protection

Understand behavior before, during, and after attacks, and evaluate events that
approached thresholds without triggering mitigation.

### External Observability

Understand how services are perceived by users across regions, carriers, and
connectivity environments.

### Topology and Redundancy

Visualize network architecture, paths, redundancy, and areas of attention
interactively.

## Presented Integrations

The ecosystem is designed to combine public initiatives and internal sources,
including:

- RIPE RIS and RIPE Atlas;
- RouteViews;
- PeeringDB;
- BGPalerter;
- Shadowserver;
- Globalping;
- ISPTools;
- Akvorado;
- FastNetMon;
- Loki;
- IODA;
- Downdetector;
- Prometheus;
- Metabase;
- internally developed solutions.

The public presentation does not include implementation details, queries,
credentials, endpoints, operational rules, or internal mechanisms.

## Gallery

### Sauron Entry

![Sauron entry](assets/screenshots/sauron-entry.jpeg)

### Overview

![Sauron dashboard](assets/screenshots/g1-dashboard.png)

### Global BGP Analysis

![BGP graph legend and context](assets/screenshots/b1-bgp-legenda.png)

![IX interconnection details in the BGP graph](assets/screenshots/b2-bgp-hover-ix.png)

![BGP Path Analysis](assets/screenshots/b3-bgp-monitor.png)

### Traffic Flows

![Traffic Flows](assets/screenshots/f1-traffic-flows.png)

### DDoS Protection

![DDoS Protection](assets/screenshots/d1-ddos-mitigacao.png)

### Network Topology

![Network Topology](assets/screenshots/t1-topologia-mia.png)

### Syslog

![Syslog](assets/screenshots/y1-syslog.png)

### External Observability

![DNS](assets/screenshots/n1-dns.png)

![HTTP](assets/screenshots/n2-http.png)

### SD-WAN

![SD-WAN Path](assets/screenshots/s1-sdwan-path.png)

### Network Radar

![Network Radar](assets/screenshots/r4-exposicoes.png)

### CoPP

![CoPP](assets/screenshots/c1-copp.png)

### Routing & Proximity

![Routing & Proximity](assets/screenshots/e1-edge-routing.png)

## Next Step: Network Insights

The data foundation and consolidated perspectives create the path for the next
stage of Sauron: Network Insights.

The direction is to explore:

- event correlation;
- pattern recognition;
- contextual analysis;
- support for engineering decisions.

## LinkedIn Series

The post series presents Sauron components with a focus on value, user
experience, and engineering challenges:

- [Sauron — Building a Network Intelligence Ecosystem](https://www.linkedin.com/feed/update/urn:li:activity:7539758299605311488/)
- [Sauron — SD-WAN & Inter-Datacenter Path Fabric](https://www.linkedin.com/feed/update/urn:li:activity:7539771360718450688/)
- [Sauron — Routing & Proximity](https://www.linkedin.com/feed/update/urn:li:activity:7539826838013964288/)
- [Sauron — Understanding How the Internet Sees Us](https://www.linkedin.com/feed/update/urn:li:activity:7540053325141127169/)
- [Sauron — Observability Beyond Our Network](https://www.linkedin.com/feed/update/urn:li:activity:7540128822633840640/)
- [Sauron — Network Radar](https://www.linkedin.com/feed/update/urn:li:activity:7540385521861074944/)
- [Sauron — Bringing Network Topologies to Life](https://www.linkedin.com/feed/update/urn:li:activity:7540487442018152448/)
- [Sauron — Understanding DDoS Beyond Mitigation](https://www.linkedin.com/feed/update/urn:li:activity:7540732901005545472/)
- [Sauron — Making Sense of Network Traffic](https://www.linkedin.com/feed/update/urn:li:activity:7540870449904304128/)
- [Sauron — Syslog through Loki](https://www.linkedin.com/feed/update/urn:li:activity:7541095309548937216/)
- [Sauron — Looking Beyond the Data Plane](https://www.linkedin.com/feed/update/urn:li:activity:7541209772386152449/)

## Repository Scope

This repository exists to present the project and its excellence. It
intentionally does not contain:

- Sauron source code;
- production configurations;
- credentials or tokens;
- internal endpoints;
- operational queries, rules, or algorithms;
- deployment documentation;
- real production data.

The internal project remains private and under Azion's responsibility.
