<p align="center">
  <img src="https://img.shields.io/badge/Cisco-049FD9?style=for-the-badge&logo=cisco&logoColor=white" alt="Cisco"/>
  <img src="https://img.shields.io/badge/Splunk-000000?style=for-the-badge&logo=splunk&logoColor=white" alt="Splunk"/>
  <img src="https://img.shields.io/badge/AppDynamics-2C2255?style=for-the-badge&logo=appdynamics&logoColor=white" alt="AppDynamics"/>
</p>

<h1 align="center">Cisco Data Flow Diagrams</h1>

<p align="center">
  <strong>Interactive, documentation-sourced data flow diagrams covering Cisco's Observability and Security Operations architectures.</strong>
</p>

<p align="center">
  <a href="https://pandeyaby.github.io/AbhiDFD/"><img src="https://img.shields.io/badge/Live_Site-View_Diagrams-0284c7?style=for-the-badge" alt="View Live"/></a>
</p>

---

## Overview

This project contains two intermediate-to-sophisticated **Data Flow Diagrams (DFDs)** that map how telemetry, metrics, logs, and security events move through the Cisco ecosystem — from source instrumentation all the way to operator dashboards and automated response.

Both diagrams are rendered as interactive [Mermaid.js](https://mermaid.js.org/) flowcharts inside a single self-contained HTML page with color-coded legends, architecture notes, and linked public documentation sources.

| # | Diagram | Scope |
|:-:|---------|-------|
| **1** | **APM & Observability Data Flow** | AppDynamics agents, Controller, Splunk Observability Cloud, ThousandEyes, Cisco Data Fabric |
| **2** | **Security Operations & XDR Data Flow** | Cisco XDR (6 telemetry domains), Splunk Enterprise Security (SIEM), Talos Intel, Data Fabric |

---

## Diagram 1 — APM & Observability

> End-to-end telemetry pipeline from instrumented applications through AppDynamics agents, the Controller, Splunk Observability Cloud, and ThousandEyes — terminating at operator dashboards, AI-driven alerts, and Business iQ analytics.

### Architecture Layers

```
Data Sources ➜ Agent & Collector Layer ➜ Transport ➜ AppDynamics Controller ➜ Splunk Observability ➜ Data Fabric ➜ Consumption
```

<details>
<summary><strong>Data Sources</strong></summary>

- Java / .NET / Node.js application servers
- Databases (Oracle, MySQL, Postgres, SQL Server, MongoDB)
- Infrastructure (VMs, bare-metal hosts, containers)
- End-user browsers and mobile devices
- Kubernetes clusters
- External SaaS and APIs
</details>

<details>
<summary><strong>Agent & Collector Layer</strong></summary>

| Agent | Deployed On | Collects |
|-------|-------------|----------|
| App Server Agent | Per JVM / CLR / runtime | Business transaction traces, code-level diagnostics |
| Database Agent + Collectors | Central or per-environment | Query stats, wait states, execution plans |
| Machine Agent + Server Visibility | Same host or pod | CPU, memory, disk, network I/O |
| Browser / Mobile EUM Agent | JS snippet in page | Page load times, Ajax calls, JS errors, sessions |
| Cluster Agent | Kubernetes cluster | Pod/container metrics, distributed traces via OTel |
| Synthetic Server | Private and public PoPs | Synthetic test results, latency, availability |
</details>

<details>
<summary><strong>Data Collectors (Snapshot Enrichment)</strong></summary>

- **HTTP Data Collector** — captures HTTP parameters, cookies, headers, request attributes, and session keys
- **Method Invocation Data Collector (MIDC)** — captures method arguments, return values, and variables

Both attach payload context to business transaction snapshots so operators can determine whether a specific request payload is causing issues.
</details>

<details>
<summary><strong>Transport & Processing</strong></summary>

- **Analytics Agent** — aggregates data from multiple App Agents, buffers, and forwards to the Events Service (reduces Controller load)
- **Events Service** — stores analytics, database, and network visibility data
- **AppDynamics Controller** — correlation engine, dynamic baseline computation, alert evaluation, application/tier flow maps, Business iQ
</details>

<details>
<summary><strong>Splunk Observability Cloud</strong></summary>

| Product | Role |
|---------|------|
| Splunk APM | Distributed traces (OTLP export from Controller) |
| Splunk Infrastructure Monitoring | Infrastructure metrics + ThousandEyes network path overlay |
| Splunk RUM | Real User Monitoring beacons from browser agents |
| Splunk Log Observer Connect | Log and event streams from the Events Service |
</details>

<details>
<summary><strong>ThousandEyes & Data Fabric</strong></summary>

- **Cisco ThousandEyes** feeds Internet/WAN path visibility, BGP, and ISP health data into Splunk Infra Monitoring and overlays it on AppDynamics flow maps.
- **Cisco Data Fabric** provides a federated query layer that virtualises data across Splunk, AppDynamics, and ThousandEyes — no ETL or data movement required.
</details>

<details>
<summary><strong>Consumption</strong></summary>

- Unified dashboards and flow maps
- AI-driven alerts and root-cause analysis
- Cisco AI Canvas — AgenticOps collaborative workspace (available 2026)
</details>

---

## Diagram 2 — Security Operations & XDR

> Six native telemetry domains flow through Cisco security products and the XDR Connector into the Cisco XDR correlation engine, with Splunk Enterprise Security as the SIEM layer — all unified by the Cisco Data Fabric.

### Architecture Layers

```
6 Telemetry Domains ➜ Security Products ➜ Cisco XDR Engine ⟷ Splunk ES (SIEM) ➜ Data Fabric ➜ SecOps Consumption
```

<details>
<summary><strong>Six Native Telemetry Domains</strong></summary>

| Domain | Cisco Product | Key Data |
|--------|---------------|----------|
| Endpoint | Cisco Secure Endpoint (EDR) | Process, file, and network events; IOC verdicts |
| Network | XDR Connector (formerly ONA) | NetFlow, IPFIX, SPAN/mirror port traffic |
| Firewall | Cisco Secure Firewall (FTD/ASA) | Zeek-style advanced logs, Snort IPS events |
| Email | Cisco Secure Email | Anti-phishing verdicts, malware analysis, URL reputation |
| Identity | Cisco Duo | Auth logs, device trust posture, MFA challenge results |
| DNS | Cisco Umbrella | DNS-layer security, proxy logs, IP intelligence |
</details>

<details>
<summary><strong>Additional Telemetry Sources</strong></summary>

- **Network Visibility Module (NVM)** on Cisco Secure Client — continuous endpoint flow logs with user, application, device, and location context (on- and off-premises)
- **Cloud environments** — agentless API ingestion from AWS, Azure, and GCP (VPC flow logs, cloud audit logs)
- **Third-party vendors** — turnkey integrations with CrowdStrike, Palo Alto, Microsoft Defender, and others
</details>

<details>
<summary><strong>Cisco XDR Correlation Engine</strong></summary>

- Cross-domain detection and attack-chain stitching across all six telemetry pillars
- Risk-based incident prioritisation (not just aggregation)
- **Attack Graph** — visual timeline plotting multi-stage attack activity
- **Automated Response Playbooks** — containment, isolation, and block actions
- Enriched by **Cisco Talos** threat intelligence (IOCs, vulnerability research, reputation feeds)
</details>

<details>
<summary><strong>Splunk Enterprise Security (SIEM)</strong></summary>

| Component | Role |
|-----------|------|
| Universal & Heavy Forwarders | Log collection from security products |
| Ingest Processor | Edge routing, filtering, PII masking before indexing |
| Indexer Cluster | Event processing, CIM normalisation, schema-on-read storage |
| Search Head Cluster | Correlation searches, notable events, threat hunting |

**Bidirectional XDR ↔ Splunk ES link**: XDR pushes high-fidelity correlated incidents into ES; ES feeds notable events and enriched context back into XDR for cross-domain correlation.
</details>

<details>
<summary><strong>SecOps Consumption</strong></summary>

- SOC analyst dashboard (unified incidents)
- Threat hunting workbench (ad-hoc SPL and XDR queries)
- Cisco AI Canvas (agentic investigation and response workflows)
- Executive risk reporting (MTTD / MTTR metrics)
</details>

---

## Key Architectural Concept — Cisco Data Fabric

Both diagrams converge on the **Cisco Data Fabric**, an architectural layer powered by Splunk Platform that:

- **Virtualises data** across AppDynamics, Splunk, ThousandEyes, and XDR — no central repository needed
- **Eliminates data movement** — federated queries run where the data lives, cutting cost and complexity
- **Self-healing pipelines** detect format drift and auto-extract fields without manual regex tuning
- **AI Canvas integration** provides a collaborative, AI-driven workspace for both ITOps and SecOps teams

---

## Tech Stack

| Component | Purpose |
|-----------|---------|
| [Mermaid.js v11](https://mermaid.js.org/) | Interactive flowchart rendering |
| Single-file HTML | Zero dependencies, no build step |
| GitHub Pages | Static hosting |

---

## Local Development

```bash
# Clone
git clone https://github.com/pandeyaby/AbhiDFD.git
cd AbhiDFD

# Serve locally (any static server works)
npx serve .
# or
python3 -m http.server 8080

# Open http://localhost:8080
```

---

## Public Documentation Sources

| Source | Link |
|--------|------|
| Cisco Community — Splunk & AppDynamics Integrations | [community.cisco.com](https://community.cisco.com/t5/data-center-and-cloud-knowledge-base/exploring-cisco-splunk-and-appdynamics-integrations/ta-p/5339265) |
| Splunk Docs — On-Premises Deployment Architecture | [help.splunk.com](https://help.splunk.com/en/appdynamics-on-premises/plan-your-deployment/plan-your-deployment/on-premises-deployment-architecture) |
| Splunk Docs — Synthetic Server Deployment Architecture | [help.splunk.com](https://help.splunk.com/en/appdynamics-on-premises/synthetic-server-deployment/synthetic-server-deployment/synthetic-server-deployment-architecture) |
| AppDynamics Docs — Cisco AppDynamics Concepts | [docs.appdynamics.com](https://docs.appdynamics.com/appd/24.x/24.7/en/cisco-appdynamics-essentials/cisco-appdynamics-concepts) |
| Splunk Docs — Analytics Agent Components | [help.splunk.com](https://help.splunk.com/en/appdynamics-saas/analytics/26.1.0/analytics/deploy-analytics-with-the-analytics-agent/analytics-agent-components) |
| Cisco — XDR Data Sheet | [cisco.com](https://www.cisco.com/c/en/us/products/collateral/security/xdr/xdr-ds.html) |
| Cisco Community — NVM Endpoint Telemetry for XDR | [community.cisco.com](https://community.cisco.com/t5/security-knowledge-base/cisco-secure-client-nvm-endpoint-telemetry-for-cisco-xdr/ta-p/5378494) |
| Cisco XDR — Integrations & Capabilities | [docs.xdr.security.cisco.com](https://docs.xdr.security.cisco.com/Content/Administration/cisco-third-party-integrations-and-capabilities.htm) |
| Cisco — Security and Splunk SIEM | [cisco.com](https://www.cisco.com/site/us/en/products/security/technical-alliance-partners/splunk-siem.html) |
| Splunk Architecture Guide | [expanso.io](https://expanso.io/blog/splunk-architecture-guide/) |
| Splunk Docs — Ingest Processor Architecture | [help.splunk.com](https://help.splunk.com/en/data-management/transform-and-route-data/process-data-at-ingest-time/how-the-ingest-processor-solution-works/system-architecture-of-the-ingest-processor-solution) |
| TechTarget — Cisco-Splunk Data Fabric Strategy | [techtarget.com](https://www.techtarget.com/searchitoperations/news/366630300/Cisco-Splunk-strategy-shift-unveiled-with-Data-Fabric) |
| Network World — AI-Driven Data Fabric | [networkworld.com](https://www.networkworld.com/article/4053209/cisco-launches-ai-driven-data-fabric-powered-by-splunk.html) |
| Cisco Blog — Splunk & Secure Firewall | [blogs.cisco.com](https://blogs.cisco.com/security/splunk-cisco-secure-firewall-better-together-at-cisco-liveamsterdam-2026) |

---

<p align="center"><sub>Built from publicly available Cisco, Splunk, and AppDynamics documentation. Diagrams are illustrative architectural representations, not official Cisco product diagrams.</sub></p>
