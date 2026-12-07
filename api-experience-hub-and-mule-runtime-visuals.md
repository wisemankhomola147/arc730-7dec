# Visuals — API Experience Hub & Mule Runtime Server

Companion diagrams for `api-experience-hub-and-mule-runtime.md`. Each diagram is small
enough to read on one screen, and answers one question.

---

## Visual 1: API Experience Hub — how the pieces connect

Who owns what, and where content comes from.

```mermaid
flowchart TB
    subgraph SF["Salesforce Experience Cloud — the portal surface"]
        P["Branded portal<br/>templates, pages, theming"]
        ID["External identity<br/>self-registration, login, SSO"]
        CM["Community features<br/>forums, support, FAQs"]
    end

    subgraph AP["Anypoint Platform"]
        EX["Anypoint Exchange<br/>catalog of assets & specs"]
        CAT["Catalog Management<br/>curate services, set visibility"]
        AN["Engagement analytics<br/>usage, requests, quality"]
    end

    DEV["Developers &amp; partners"]
    API["APIs on any gateway<br/>Anypoint or third-party"]

    API -.->|spec, versions, instances| EX
    EX --> CAT --> P
    DEV -->|sign up, browse| P
    P --> ID
    P --> CM
    P -->|access request| CAT
    P --> AN
    CAT -.->|approval + contract| DEV
```

Read it as: **Exchange is the warehouse, Catalog Management is the shelf, the portal is the
shopfront, Salesforce is the building it stands in.** Analytics closes the loop back into
which APIs deserve investment.

---

## Visual 2: API Experience Hub — the developer journey

What a consumer actually experiences, end to end.

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer / Partner
    participant Portal as API Experience Hub
    participant Admin as Portal Admin
    participant Exch as Anypoint Exchange
    participant GW as API Gateway

    Dev->>Portal: Visit branded portal, self-register
    Portal-->>Dev: Account created (external identity)
    Dev->>Portal: Search catalog, filter by category/tag
    Portal->>Exch: Fetch metadata, docs, specs
    Exch-->>Portal: Versions, lifecycle state, instances
    Portal-->>Dev: Service details + interactive API console
    Dev->>Portal: Download spec / try a request
    Dev->>Portal: Request access to an API instance
    Portal->>Admin: Access request raised

    alt Approved
        Admin->>Portal: Approve, set tier/SLA
        Portal-->>Dev: Contract + client credentials
        Dev->>GW: Call the API
        GW-->>Dev: 200 OK
        Portal->>Portal: Record usage & engagement metrics
    else Rejected or still pending
        Portal-->>Dev: Status update with reason
    end
```

The point of the diagram: **the platform team is not in the path.** Registration, discovery,
and access all happen without a ticket to an integration developer.

---

## Visual 3: Mule runtime server — anatomy of a running app

What the engine actually executes once an app is deployed.

```mermaid
flowchart LR
    CL["Client / API consumer"]

    subgraph MULE["Mule runtime server (one JVM)"]
        GW["Embedded API gateway<br/>OAuth, rate limit, IP allowlist"]

        subgraph APP["Mule application"]
            L["HTTP listener<br/>inbound endpoint"]
            F["Flow: validate &amp; transform<br/>DataWeave"]
            R["Choice / scatter-gather<br/>routing &amp; orchestration"]
            EH["Error handler<br/>propagate / continue / retry"]
            OS[("Object Store<br/>state &amp; idempotency")]
            Q[("VM queue<br/>async buffering")]
        end

        C1["Salesforce connector"]
        C2["Database connector"]
        C3["JMS / Anypoint MQ connector"]
    end

    S1["SaaS / CRM"]
    S2["System of record"]
    S3["Messaging backbone"]

    CL -->|HTTPS| GW --> L --> F --> R
    R --> C1 --> S1
    R --> C2 --> S2
    R --> C3 --> S3
    R -.-> OS
    R -.-> Q
    F -.-> EH
```

Three things to notice:

1. **Policies run before your code** — the embedded gateway enforces security and throttling.
2. **Connectors are the only way out** — no raw protocol plumbing in the flow.
3. **State and retries are engine features** — Object Store and VM queues, not hand-built.

---

## Visual 4: Mule runtime server — where apps can run

Same application artifact, five runtime planes, one control plane.

```mermaid
flowchart TB
    subgraph CP["Control plane — design, govern, manage"]
        DC["Design Center / Code Builder"]
        EX["Anypoint Exchange"]
        AM["API Manager<br/>policies & governance"]
        RM["Runtime Manager<br/>deploy, monitor, alert"]
    end

    ART["Mule application artifact<br/>JAR built from Studio or Code Builder"]

    subgraph RP["Runtime plane — where the app executes"]
        CH2["CloudHub 2.0<br/>managed containers, many regions"]
        CH1["CloudHub 1.0<br/>managed, HA + clustering"]
        RTF["Runtime Fabric<br/>Kubernetes in your cloud"]
        HYB["Hybrid standalone<br/>your server/VM + agent"]
        ONP["On-premises<br/>fully self-managed, can be air-gapped"]
    end

    DC --> ART
    ART --> CH2
    ART --> CH1
    ART --> RTF
    ART --> HYB
    ART --> ONP

    RM --> CH2
    RM --> CH1
    RM --> RTF
    RM --> HYB
    RM -.->|no managed connection| ONP

    AM -.->|policies pulled at runtime| CH2
    AM -.-> RTF
    AM -.-> HYB
```

The trade-off axis is **who operates what**. Moving down the list buys control and data
residency, and costs you patching, sizing, clustering, and HA.

---

## Visual 5: End to end — build, run, publish, consume

How the two capabilities meet in one lifecycle.

```mermaid
flowchart LR
    subgraph BUILD["1 · Design & build"]
        SPEC["API spec<br/>RAML / OAS in Design Center"]
        APP["Mule app<br/>Experience, Process, System APIs"]
    end

    subgraph RUN["2 · Run"]
        RT["Mule runtime server<br/>CloudHub 2.0 / Runtime Fabric / hybrid"]
    end

    subgraph PUB["3 · Publish & govern"]
        EX["Exchange asset<br/>docs + spec + version"]
        GOV["API Manager policies<br/>rate limit, OAuth, SLA"]
    end

    subgraph USE["4 · Consume"]
        HUB["API Experience Hub<br/>branded portal"]
        DEV["Developers &amp; partners"]
    end

    SPEC --> APP --> RT
    RT --> EX
    EX --> HUB
    EX --> GOV
    GOV -.->|enforced at| RT
    HUB --> DEV
    DEV -->|API calls| RT
```

Left to right: **spec first, code second, runtime third, catalog fourth, community last.**
Governance is a loop back into the runtime, not a one-time gate.
