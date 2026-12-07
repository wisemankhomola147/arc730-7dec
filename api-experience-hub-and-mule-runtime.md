# API Experience Hub

## What is / Description

Is a developer-portal product in Anypoint Platform for publishing APIs to an audience.
It is powered by Salesforce Experience Cloud: you link an Anypoint organization to a Salesforce
org, pick an out-of-the-box template, and get a branded, self-service catalog where developers
discover services, read docs, try them in an interactive console, and request access.

It is the successor to API Community Manager. Content is curated from Anypoint Exchange, and a
single portal can now publish REST, SOAP, AsyncAPI, GraphQL, gRPC, AI agents, LLMs, and MCP
servers side by side — including assets cataloged from external providers, not only from Anypoint.

Out of the box it ships with a home page with API carousel, a searchable/filterable API catalog,
per-API detail pages with versions and lifecycle state, access-request workflows, and usage and
engagement analytics. Portals are licensed and sized for external audiences (a minimum of 2000
External Identity licenses at the time of writing) and scale to thousands of APIs per portal.

![API Experience Hub — how the pieces connect](out/visual-1-api-experience-hub-how-the-pieces-connect.png)

## Why / Use-case

Because an API only creates value when someone finds and uses it. Without a front door, teams
email docs around, consumers hunt across gateways, and adoption stalls.

It is the layer for consumption and community, not for building:

- **External/partner ecosystems** — a bank exposing APIs to its partner banks, or a company
  onboarding third-party developers, without building a custom site from scratch.
- **Discovery at scale** — one curated catalog across many teams, gateways, and protocols,
  instead of a wiki page per API team.
- **Self-service onboarding** — registration, access requests, contracts, and API keys happen
  in the portal, so the platform team is not the bottleneck.
- **Branding and trust** — a polished, company-branded experience signals a supported product
  rather than an internal experiment.
- **Evidence for investment** — usage, request, and quality metrics show which APIs deserve
  more funding and which should be retired.

It also pairs naturally with API-led connectivity: Experience APIs are the ones you want to
publish, and the hub gives them an audience without exposing Process or System APIs.

Practical trade-offs: it requires a Salesforce organization to link to, Salesforce-side
permissions, and a license tier with external identities, so it fits organizations that already
run Salesforce or are willing to adopt it. For purely internal catalogs, Anypoint Exchange alone
is usually enough.

![API Experience Hub — the developer journey](out/visual-2-api-experience-hub-the-developer-journey.png)

---

# Mule Runtime Server (Mule Runtime Engine)

## What is / Description

Is the execution engine that runs Mule applications — the thing that actually moves and
transforms messages at runtime. It is a Java-based, event-driven engine that handles message
routing, data mapping, orchestration, reliability (transactions, retries, error handling), and
security between systems and applications.

It includes an embedded API Gateway, so HTTP-based APIs can get policies such as rate limiting,
OAuth, and IP allowlists without writing code. Connectivity comes from Anypoint Connectors
(Salesforce, SAP, databases, JMS, files, SaaS apps) or custom modules built with the Mule SDK.

It is not a single product but a runtime that can be hosted several ways:

- **CloudHub 2.0 / CloudHub 1.0** — fully managed, containerized iPaaS run by MuleSoft.
- **Anypoint Runtime Fabric** — Kubernetes-based, runs in your cluster or cloud account; a
  separate Mule runtime server per application, with automated failover and scaling.
- **Hybrid standalone** — Mule installed on your own server/VM/cloud instance, still managed
  through Runtime Manager via the agent.
- **On-premises standalone** — fully self-managed, optionally air-gapped, no control-plane
  dependency. Clustering and HA are Enterprise features.

The same engine is bundled inside Anypoint Studio and Design Center so an app can run while you
design it, but those are development-only environments.

![Mule runtime server — anatomy of a running app](out/visual-3-mule-runtime-server-anatomy-of-a-running-app.png)

## Why / Use-case

Because integration logic has to run somewhere, and a single universal engine means one skill
set and one deployment model for batch, real-time, event-driven, and microservice patterns.

It is the runtime plane — it executes; it does not design, govern, or publish:

- **API-led connectivity** — host Experience, Process, and System APIs as deployable
  applications instead of point-to-point glue code.
- **Any-system connectivity** — a connector for a packaged system or a Mule SDK module for a
  proprietary one, without hand-rolling protocol and transformation code.
- **Placement flexibility** — same artifact to CloudHub for speed, Runtime Fabric or hybrid when
  data must stay inside a trust boundary, on-premises when there is no internet path.
- **Reliability under load** — clustering, failover, transactions, and queueing for traffic that
  a script or a cron job cannot survive.
- **Elastic capacity** — scale replicas or container size with transaction volume rather than
  buying for peak.

Practical trade-offs: the runtime is only as good as what you deploy to it, so governance and
environment strategy matter. On-premises and hybrid models shift patching, sizing, clustering,
and HA onto your team; CloudHub and Runtime Fabric shift more of that to MuleSoft. An Enterprise
license is required for production clustering and premium connectors, and development in Studio
uses an embedded server that is not meant for production uptime.

![Mule runtime server — where apps can run](out/visual-4-mule-runtime-server-where-apps-can-run.png)

---

## How the two fit together

They sit on opposite sides of the platform:

| | API Experience Hub | Mule Runtime Server |
| --- | --- | --- |
| Plane | Consumption / experience | Runtime / execution |
| Question it answers | "How do developers find and use our APIs?" | "Where and how does the integration logic run?" |
| Primary users | API product managers, external developers, partners | Integration developers, platform/ops teams |
| Depends on | Anypoint Exchange catalog, Salesforce Experience Cloud | Mule applications, connectors, a hosting option |
| Fails visibly as | Low adoption, shadow integrations, support tickets | Outages, latency, failed transactions |

A typical path: design the spec, build and deploy the app on a Mule runtime (CloudHub,
Runtime Fabric, or hybrid), publish the asset to Exchange, then curate that asset into an API
Experience Hub portal for consumers.

![End to end — build, run, publish, consume](out/visual-5-end-to-end-build-run-publish-consume.png)

## Sources

- MuleSoft — Anypoint API Experience Hub product page and FAQ: https://www.mulesoft.com/platform/api/experience-hub
- MuleSoft Docs — API Experience Hub overview and getting started: https://docs.mulesoft.com/api-experience-hub
- MuleSoft Docs — Using the API Console: https://docs.mulesoft.com/api-experience-hub/using-the-api-console
- MuleSoft Blog — What's new in API Experience Hub (May 2026): https://blogs.mulesoft.com/news/api-experience-hub
- Salesforce — API Experience Hub announcement: https://www.salesforce.com/news/stories/anypoint-api-experience-hub
- MuleSoft Docs — Mule Runtime Engine overview: https://docs.mulesoft.com/mule-runtime/latest/
- MuleSoft — Mule runtime engine product page and FAQ: https://www.mulesoft.com/platform/mule
- MuleSoft Docs — Anypoint Platform hosting overview (runtime plane options): https://docs.mulesoft.com/hosting-home
- MuleSoft Docs — On-premises runtimes and HA clusters: https://docs.mulesoft.com/on-premises/latest
