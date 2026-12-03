# Contoso Global Manufacturing: Reference Architecture
## One possible solution to the Agentic Enterprise 2030 business case

> **Share after learners submit their own designs.** This is not the only correct answer. A different design with sound justification can score just as well.
>
> **Product status checked December 2026** against the sources listed at the end. Features, licensing and regional availability change often, so verify them before reuse. Contoso, its figures and the budget split are fictional.

---

## Contents
1. [Architecture principles](#1-architecture-principles)
2. [Buy, extend or build decision flow](#2-buy-extend-or-build-decision-flow)
3. [Scenario decisions](#3-scenario-decisions)
4. [Enterprise reference architecture](#4-enterprise-reference-architecture)
5. [Hosting decisions](#5-hosting-decisions)
6. [Knowledge: RAG and embedding pipeline](#6-knowledge-rag-and-embedding-pipeline)
7. [Business ontology](#7-business-ontology)
8. [Multi-agent flow: critical equipment failure](#8-multi-agent-flow-critical-equipment-failure)
9. [Offline field diagnosis](#9-offline-field-diagnosis)
10. [Warranty review with human approval](#10-warranty-review-with-human-approval)
11. [Distributor agent collaboration](#11-distributor-agent-collaboration)
12. [Security, responsible AI and EU residency](#12-security-responsible-ai-and-eu-residency)
13. [Testing, ALM and monitoring](#13-testing-alm-and-monitoring)
14. [Roadmap and budget](#14-roadmap-and-budget)
15. [Assumptions, risks and alternatives](#15-assumptions-risks-and-alternatives)
16. [Sources](#16-sources)

---

## 1. Architecture principles

1. **Use the simplest option that works.** Rules and reports come before retrieval, and retrieval comes before agents.
2. **Buy before extending, and extend before building.** Custom code must prove a gap.
3. **Single agent by default.** Use multiple agents when work crosses security or compliance boundaries, involves several owning teams, or a single agent fails testing.
4. **Share knowledge and tools.** One governed knowledge layer and one tool catalog serve all agents.
5. **Deterministic control for consequential actions.** Workflows enforce approvals and limits. A prompt does not.
6. **Match the team.** With 15 makers and 4 professional developers, most solutions must be bought or low-code.

---

## 2. Buy, extend or build decision flow

```mermaid
flowchart TD
    A["Business need"] --> B{"Fixed rules and<br/>predictable steps?"}
    B -- Yes --> B1["No agent<br/>Power Automate, Power BI,<br/>standard Dynamics 365 feature"]
    B -- No --> C{"Only answering questions<br/>from knowledge?"}
    C -- Yes --> C1["RAG assistant<br/>Microsoft 365 Copilot or<br/>Copilot Studio"]
    C -- No --> D{"Does a prebuilt agent<br/>meet the need?"}
    D -- Yes --> D1["BUY<br/>Configure Dynamics 365 or<br/>Microsoft 365 Copilot agents"]
    D -- Partly --> E["EXTEND<br/>Add knowledge, actions and<br/>connectors in Copilot Studio"]
    D -- No --> F{"Can low-code meet the<br/>control and quality needs?"}
    F -- Yes --> G["BUILD low-code<br/>Copilot Studio"]
    F -- No --> H["BUILD pro-code<br/>Microsoft Foundry"]
    E --> I{"Crosses security boundaries<br/>or owning teams?"}
    G --> I
    H --> I
    I -- No --> J["Single agent<br/>Test it first"]
    I -- Yes --> K["Multi-agent with<br/>explicit orchestration"]
    J -- "Fails quality targets" --> K
```

---

## 3. Scenario decisions

| # | Scenario | Decision | Pattern | Why | Rejected alternative |
|---|---|---|---|---|---|
| 1 | Seller productivity | **Buy**: Sales agent in Microsoft 365 Copilot | Single, prebuilt | Dynamics 365 Sales is close to standard and value is needed this quarter | Custom Foundry sales agent: slower, duplicates product features |
| 2 | Triage and self-service | **Buy and extend**: Dynamics 365 Customer Service agents plus a Copilot Studio customer agent | Prebuilt plus one self-service agent | Triage is a product capability; self-service needs Contoso knowledge and 9 languages | One custom bot for everything |
| 3 | Offline field diagnosis | **Build**: custom app with on-device model | Single local agent, cloud expert when connected | Offline, multimodal and safety needs exceed the standard experience | Cloud-only assistant: fails without network |
| 4 | Critical equipment failure | **Build**: Foundry hosted orchestrator using Agent Framework | Multi-agent workflow | Spans service, SAP and field teams, with long-running steps and approvals | One agent with every permission |
| 5 | Distributor collaboration | **Build (thin)**: A2A endpoint behind an API gateway | Agent-to-agent | The partner has its own non-Microsoft agent | Giving the distributor direct Dataverse access |
| 6 | Executive insights | **Buy and extend**: Power BI Copilot and a Fabric data agent | Single data agent | The hard problem is KPI definitions, not agent logic | RAG over exported spreadsheets |
| 7 | Warranty claims | **Extend and build**: workflow, document extraction, rules and a review agent | Single agent inside a deterministic workflow | Money and fraud decisions need repeatable control | Autonomous agent approving claims |
| 8 | Weekly pipeline report | **No agent**: Power BI subscription | Scheduled report | Same output every Monday | An agent that rebuilds the report weekly |

> Confirm each prebuilt agent's release status and license before committing. Do not put preview features on a critical path without a fallback.

---

## 4. Enterprise reference architecture

```mermaid
flowchart TB
    subgraph USERS["Users and channels"]
        U1["Sellers<br/>Teams, Outlook, Dynamics 365"]
        U2["Service representatives<br/>Contact center workspace"]
        U3["Customers<br/>Web, chat, voice"]
        U4["Technicians<br/>Mobile and rugged laptop"]
        U5["Executives<br/>Power BI and Teams"]
        U6["Distributors<br/>Own CRM and agent"]
    end

    R1["No agent: Power BI<br/>weekly subscription"]
    WEB["Azure App Service<br/>partner support portal"]

    subgraph EXP["Agent layer"]
        subgraph BUY["Buy"]
            A1["Sales agent in<br/>Microsoft 365 Copilot"]
            A2["Dynamics 365<br/>service agents"]
            A3["Power BI Copilot and<br/>Fabric data agent"]
        end
        subgraph EXT["Extend: Copilot Studio"]
            A4["Customer self-service<br/>agent"]
            A5["Warranty review<br/>agent and flows"]
        end
        subgraph BLD["Build: Microsoft Foundry"]
            A6["Critical failure<br/>orchestrator<br/>Hosted agent"]
            A7["Technical expert agent<br/>Hosted agent"]
            A8["Field diagnosis app<br/>Foundry Local"]
        end
    end

    subgraph INT["Integration and tools"]
        GW["Azure API Management<br/>AI gateway, quotas, policies"]
        TB["Tool catalog<br/>MCP and OpenAPI"]
        ACA["Azure Container Apps<br/>SAP adapter, A2A endpoint,<br/>sync API, ingestion jobs"]
        PA["Power Automate<br/>workflows and approvals"]
    end

    subgraph KNOW["Knowledge and context"]
        FIQ["Foundry IQ<br/>permission-aware knowledge bases"]
        AIS["Azure AI Search<br/>hybrid and vector index"]
        ONT["Fabric IQ<br/>ontology and semantic models"]
        WIQ["Microsoft 365 context<br/>mail, meetings, files"]
    end

    subgraph DATA["Systems of record"]
        D1["Dynamics 365 and Dataverse"]
        D2["SAP ERP"]
        D3["SharePoint"]
        D4["Engineering repositories,<br/>PDF and legacy archives"]
        D5["Microsoft Fabric OneLake"]
    end

    subgraph GOV["Cross-cutting controls: apply to every layer"]
        G1["Microsoft Entra ID<br/>and Agent ID"]
        G2["Microsoft Agent 365<br/>registry and lifecycle"]
        G3["Microsoft Purview"]
        G4["Microsoft Defender"]
        G5["Content safety and<br/>guardrails"]
        G6["Azure Monitor,<br/>tracing and evaluations"]
    end

    U1 --> A1
    U2 --> A2
    U3 --> A4
    U4 --> A8
    U5 --> A3
    U6 --> GW
    GW --> ACA
    ACA --> A6
    A2 -- "critical failure event" --> A6
    A8 -- "when connected" --> A7
    A6 --> A7
    A1 --> WIQ
    A1 --> D1
    A2 --> FIQ
    A4 --> FIQ
    A5 --> PA
    A5 --> FIQ
    A7 --> FIQ
    A3 --> ONT
    A6 --> TB
    TB --> ACA
    TB --> PA
    ACA --> D2
    PA --> D1
    FIQ --> AIS
    FIQ --> ONT
    AIS --> D3
    AIS --> D4
    ONT --> D5
    D1 --> D5
    D2 --> D5
    D5 ~~~ G1
    D5 ~~~ G4
    G1 ~~~ G2
    G4 ~~~ G5
    G2 ~~~ G3
    G5 ~~~ G6
    U5 --> R1
    R1 --> D5
    U6 --> WEB
    WEB --> GW
```

---

## 5. Hosting decisions

```mermaid
flowchart TD
    A["Custom workload"] --> B{"Can a SaaS or<br/>low-code platform run it?"}
    B -- Yes --> B1["Copilot Studio or<br/>Dynamics 365"]
    B -- No --> C{"Is it agent code?"}
    C -- Yes --> D{"Does the managed agent<br/>runtime meet protocol and<br/>control needs?"}
    D -- Yes --> D1["Foundry hosted agents"]
    D -- No --> E["Azure Container Apps"]
    C -- No --> F{"Web front end only?"}
    F -- Yes --> F1["Azure App Service"]
    F -- No --> G{"Need Kubernetes control,<br/>operators or self-managed<br/>GPU clusters?"}
    G -- No --> E
    G -- Yes --> H["Azure Kubernetes Service"]
```

| Option | Used here? | Purpose and reasoning |
|---|---|---|
| Foundry prompt agents | Where enough | Simple grounded agents without custom orchestration |
| Foundry hosted agents | **Yes** | Orchestrator and technical expert: custom code, per-agent identity, managed scaling and sessions |
| Azure Container Apps | **Yes** | SAP adapter, ingestion jobs, technician sync API, and A2A endpoint for long-running partner tasks |
| Azure App Service | **Yes, limited** | Distributor and technician support web portal |
| Azure Kubernetes Service | **No** | No requirement justifies the operating burden for a team of 4 developers and no platform specialists assumed |

**Hosted agent design points** (verify current limits):
- Each endpoint serves one version at a time without traffic splitting, so run canary tests through a separate agent or gateway routing.
- Custom code is supported in Python and C#.
- The built-in A2A endpoint accepts single-turn requests and does not support task polling. This is why long-running partner exchanges terminate on Container Apps.

---

## 6. Knowledge: RAG and embedding pipeline

```mermaid
flowchart TB
    subgraph SRC["Sources"]
        S1["250K manuals"]
        S2["800K engineering docs"]
        S3["2.5M service records"]
        S4["Warranty and distributor<br/>repair documents"]
    end

    subgraph ING["Ingestion: Container Apps jobs"]
        I1["Connect and capture<br/>permissions"]
        I2["OCR and layout extraction<br/>Content Understanding or<br/>Document Intelligence"]
        I3["Classify, deduplicate,<br/>detect superseded versions"]
        I4{"Quality gate"}
        I5["Engineering expert<br/>review queue"]
        I6["Structure-aware chunking<br/>and metadata"]
        I7["Embeddings<br/>text and image"]
    end

    subgraph IDX["Index"]
        X1["Azure AI Search<br/>keyword, vector,<br/>semantic ranking"]
    end

    subgraph RET["Query time"]
        Q1["User question and identity"]
        Q2["Foundry IQ agentic retrieval<br/>plan, search, filter by permission"]
        Q3["Model generates<br/>grounded answer"]
        Q4{"Enough evidence and<br/>passes safety checks?"}
        Q5["Answer with citations"]
        Q6["Say so and escalate<br/>to a human expert"]
    end

    S1 --> I1
    S2 --> I1
    S3 --> I1
    S4 --> I1
    I1 --> I2 --> I3 --> I4
    I4 -- Pass --> I6
    I4 -- Doubtful --> I5
    I5 -- Approved --> I6
    I6 --> I7 --> X1
    Q1 --> Q2
    X1 --> Q2
    Q2 --> Q3 --> Q4
    Q4 -- Yes --> Q5
    Q4 -- No --> Q6
    Q5 -- "user feedback" --> I5
```

**Design choices**
- Do not index everything on day one. Start with current manuals for the highest-volume equipment families.
- Tag every chunk with equipment model, serial range, revision, language, region and access group.
- Exclude superseded safety procedures from answers.
- Treat email archives as a later, selective source because of privacy and noise.
- Use structured queries for live facts such as stock, price and entitlement. Do not embed them.
- Choose embedding and chunking settings through retrieval tests, including all 9 languages.

---

## 7. Business ontology

```mermaid
flowchart LR
    CUST["Customer"] -- owns --> SITE["Site"]
    SITE -- hosts --> ASSET["Asset"]
    ASSET -- "instance of" --> MODEL["Equipment model"]
    MODEL -- contains --> PART["Part"]
    MODEL -- "can exhibit" --> FAIL["Failure mode"]
    FAIL -- "resolved by" --> PROC["Repair procedure"]
    PROC -- requires --> PART
    PROC -- requires --> SKILL["Skill or certification"]
    ASSET -- "covered by" --> WAR["Warranty"]
    CASE["Case"] -- concerns --> ASSET
    CASE -- creates --> WO["Work order"]
    WO -- "assigned to" --> TECH["Technician"]
    TECH -- holds --> SKILL
    DIST["Distributor"] -- serves --> CUST
    DIST -- submits --> CASE
    PART -- "stocked in" --> INV["SAP inventory"]
```

The ontology gives agents one shared meaning for terms such as asset, failure and coverage. Fabric IQ ontology is a **preview** capability at the time of writing. Start with a small ontology for one equipment family, and keep Fabric semantic models and Dataverse relationships as the fallback.

---

## 8. Multi-agent flow: critical equipment failure

```mermaid
flowchart TD
    E["Failure reported<br/>sensor alert or customer"] --> O["Orchestrator<br/>Agent Framework workflow<br/>checkpointed"]
    O --> C["Create case<br/>deterministic tool"]
    C --> S{"Safety risk?"}
    S -- Yes --> H0["HUMAN: safety lead<br/>takes control"]
    H0 --> P
    S -- No --> P["Run in parallel"]
    P --> W["Warranty agent<br/>coverage and evidence"]
    P --> T["Technical expert agent<br/>likely cause and procedure"]
    P --> I["Parts tool<br/>SAP availability"]
    W --> M["Merge into action plan"]
    T --> M
    I --> M
    M --> K{"Low confidence,<br/>over $10K or<br/>missing data?"}
    K -- Yes --> H1["HUMAN: service manager<br/>approve, edit or reject"]
    K -- No --> D["Scheduling agent or<br/>schedule board proposes technician"]
    H1 -- Approved --> D
    H1 -- Rejected --> R["Return to expert<br/>with reason"]
    R --> M
    D --> H2["HUMAN: dispatcher confirms"]
    H2 --> N["Communication agent<br/>drafts customer update"]
    N --> F["Work order, notification<br/>and audit record"]
```

**Agent or tool?** Case creation and parts lookup are deterministic tools. Warranty interpretation, diagnosis and communication need reasoning. Calling every step an agent adds cost, delay and failure points.

| Domain expert | Owns | Allowed actions |
|---|---|---|
| Orchestrator | Sequence, state, escalation | Call tools and agents |
| Technical expert (per equipment family knowledge) | Diagnosis and procedure | Read only |
| Warranty expert | Coverage interpretation | Read and recommend |
| Communication | Customer wording and language | Draft; send after confirmation |

Add compensation steps so that a failed dispatch releases reserved parts, and retries never create duplicate cases or orders.

---

## 9. Offline field diagnosis

```mermaid
flowchart TD
    A["Before the visit<br/>sync work order, asset history,<br/>approved manuals for that model"] --> B["Technician captures<br/>photos, sensor readings, symptoms"]
    B --> C["On-device model and local index<br/>Foundry Local"]
    C --> D{"Confident, cited and<br/>safe to act?"}
    D -- Yes --> E["Technician reviews<br/>cited procedure and decides"]
    D -- No --> F{"Network available?"}
    F -- Yes --> G["Cloud technical expert agent<br/>larger multimodal model"]
    F -- No --> H["Stop and contact<br/>human expert"]
    G --> D2{"Resolved?"}
    D2 -- Yes --> E
    D2 -- No --> H
    E --> I["Record repair<br/>queued locally"]
    H --> I
    I --> J["Sync through Container Apps API<br/>to Dynamics 365 Field Service"]
    J --> K["Expert validates new fix<br/>before it enters knowledge"]
```

**Platform caution**
- Microsoft Learn lists Foundry Local for Windows, macOS and Linux. This design therefore assumes rugged Windows devices for offline AI. Treat mobile support as something to verify.
- The refreshed Dynamics 365 Field Service mobile experience does not support offline work. Plan on the experience that supports an offline profile.
- Test on-device accuracy for image diagnosis early. If it misses the target, limit offline use to guided procedures and search.

---

## 10. Warranty review with human approval

```mermaid
flowchart TD
    A["Claim submitted"] --> B["Extract fields<br/>from documents"]
    B --> C["Rules: coverage, dates,<br/>serial number, duplicates"]
    C --> D["Anomaly checks against<br/>claim history in Fabric"]
    D --> E["Review agent summarizes<br/>evidence and recommends"]
    E --> F{"Amount over $10K,<br/>suspicious or<br/>proposed rejection?"}
    F -- Yes --> G["HUMAN: warranty specialist"]
    F -- No --> H{"Passes all rules and<br/>confidence threshold?"}
    H -- Yes --> I["Auto-approve within<br/>delegated limit"]
    H -- No --> G
    G --> J["Decision and reason recorded"]
    I --> J
    J --> K["Post to SAP and notify"]
    J --> L["Sample audit and<br/>feedback to evaluations"]
```

Start with human review for **every** claim. Enable automatic approval only after measured accuracy supports it. An anomaly flag is a reason to review, not proof of fraud.

---

## 11. Distributor agent collaboration

```mermaid
flowchart LR
    A["Distributor agent<br/>non-Microsoft CRM"] -- "A2A request" --> B["API Management<br/>authenticate partner,<br/>rate limit, validate"]
    B --> C["A2A endpoint<br/>Azure Container Apps"]
    C --> D{"Record belongs to<br/>this distributor?"}
    D -- No --> X["Deny and log"]
    D -- Yes --> E["Repair status service<br/>minimum fields only"]
    E --> F["Dynamics 365 Field Service"]
    C -- "change request" --> G["HUMAN: Contoso<br/>service coordinator"]
    G --> F
```

Enforce record access in code and data policies, never in the prompt. Treat all partner messages and documents as untrusted input that may contain injected instructions. Use **MCP** to connect agents to tools and data, and **A2A** for agent-to-agent delegation.

---

## 12. Security, responsible AI and EU residency

```mermaid
flowchart TB
    U["User or partner"] --> ID["Entra ID sign-in<br/>and Conditional Access"]
    ID --> R{"Data region"}
    R -- EU --> EU["EU deployment<br/>EU Dataverse environment,<br/>EU Search and Foundry resources,<br/>EU Data Zone or regional models"]
    R -- "Other regions" --> NE["Regional deployment"]
    EU --> IN["Input guardrails<br/>prompt injection and content checks"]
    NE --> IN
    IN --> AG["Agent with own identity<br/>least privilege"]
    AG --> PR["On-behalf-of user access<br/>where a user is present"]
    PR --> OUT["Output checks<br/>groundedness, safety, data loss"]
    OUT --> HG{"High impact?"}
    HG -- Yes --> HU["Human approval"]
    HG -- No --> RESP["Response with<br/>sources and AI disclosure"]
    HU --> RESP
    RESP --> LOG["Audit, traces<br/>and retention"]
```

| Risk | Control |
|---|---|
| Unsafe repair guidance | Approved sources only, citations, refusal on weak evidence, human expert escalation |
| Oversharing | Fix SharePoint permissions before rollout; sensitivity labels and Purview policies |
| Data leaving the EU | EU data zone or regional model deployments; check every tool, web grounding feature and partner service |
| Agent sprawl | Register agents in Agent 365 with a sponsor, owner, review date and retirement path |
| Prompt injection | Input screening, allow-listed tools, approval for write actions |
| Regulatory | Complete a GDPR impact assessment and classify each AI use case under the EU AI Act |

**EU AI Act timing:** Transparency duties under Article 50 have applied since August 2026. The 2026 Digital Omnibus moved high-risk obligations to 2 December 2027 (Annex III) and 2 August 2028 (Annex I). Technician performance or work allocation features and AI tied to machinery safety need specific legal assessment.

---

## 13. Testing, ALM and monitoring

```mermaid
flowchart LR
    D["Development<br/>solutions and source control"] --> T["Automated evaluations<br/>quality, safety, tools"]
    T --> G1{"Thresholds met?"}
    G1 -- No --> D
    G1 -- Yes --> Q["Test<br/>UAT, multilingual,<br/>red team, load"]
    Q --> G2{"Business and risk<br/>sign-off"}
    G2 -- No --> D
    G2 -- Yes --> P["Production<br/>pilot group first"]
    P --> M["Monitor quality, adoption,<br/>cost, latency, outcomes"]
    M --> G3{"Within targets?"}
    G3 -- Yes --> S["Scale"]
    G3 -- No --> RB["Roll back, pause<br/>or retire"]
    RB --> D
    M -- "failed cases" --> T
```

| Illustrative release threshold | Target |
|---|---|
| Groundedness of technical answers | 95% or higher |
| Critical safety errors in the test set | Zero |
| Correct tool selection | 95% or higher |
| Case routing accuracy | 90% or higher |
| Access control tests passed | 100% |

- Use Power Platform solutions and pipelines for Copilot Studio and Dynamics 365.
- Use infrastructure as code and CI/CD pipelines for Foundry and Azure resources.
- Partners contribute through pull requests, without standing production access.
- Re-run evaluations whenever a model, prompt, tool or knowledge source changes.

---

## 14. Roadmap and budget

```mermaid
flowchart LR
    P0["Phase 0: Month 0-1<br/>Baselines, owners,<br/>permissions cleanup,<br/>landing zone"] --> P1["Phase 1: Month 1-6<br/>Seller agent pilot,<br/>weekly report, case triage,<br/>manual pipeline for one family"]
    P1 --> G1{"Value proven?"}
    G1 -- Yes --> P2["Phase 2: Month 6-12<br/>Self-service, warranty review,<br/>executive insights,<br/>offline pilot"]
    G1 -- No --> F1["Fix or stop"]
    P2 --> G2{"Quality and ROI<br/>gates met?"}
    G2 -- Yes --> P3["Phase 3: Month 12-24<br/>Critical failure orchestration,<br/>distributor A2A,<br/>field rollout"]
    G2 -- No --> F2["Fix or stop"]
    P3 --> P4["Month 24-36<br/>Optimize, expand,<br/>retire low-value agents"]
```

| Illustrative three-year allocation | Amount |
|---|---|
| Licenses | $3.4M |
| Model, search and Azure consumption | $1.8M |
| Data cleanup and knowledge foundation | $2.0M |
| Implementation and partners | $2.6M |
| Change management and training | $1.2M |
| Contingency | $1.0M |
| **Total** | **$12.0M** |

This split is a teaching placeholder, not a quote. Learners should price it from current licensing and expected usage, then calculate payback from the baseline measures. For ROI, count only benefits that can be realized, such as avoided repeat visits or reduced overtime. Saved minutes alone are not savings.

---

## 15. Assumptions, risks and alternatives

**Assumptions**
- Sellers in the first wave fit within the 1,500 Microsoft 365 Copilot licenses. Other licenses are checked and budgeted separately.
- Technicians can be issued suitable devices for offline AI.
- SAP exposes supported APIs.
- Partners supplement the 4 professional developers.

| Main risk | Response |
|---|---|
| Too much custom build for the team | Limit Phase 1 to bought and low-code solutions |
| Poor knowledge quality | Fund cleanup and name engineering content owners |
| Preview dependency | Keep a generally available fallback |
| Weak adoption | Involve users early and measure workflow outcomes |
| Consumption cost growth | Quotas, model routing, caching and cost per resolved case |

**Questions for class discussion**
1. Could Copilot Studio replace the Foundry orchestrator? What would be gained or lost?
2. At what point would AKS become justified?
3. Should the warranty and technical experts be separate agents or tools of one agent?
4. What would you cut if the budget fell to $7M?

---

## 16. Sources

- [AI agent adoption strategy (Cloud Adoption Framework)](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai-agents/)
- [AI adoption strategy (Cloud Adoption Framework)](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai/strategy)
- [Architect AI solutions for business productivity (training path)](https://learn.microsoft.com/en-us/training/paths/architect-agentic-ai-business-solutions/)
- [Hosted agents in Foundry Agent Service](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agents)
- [Hosting Agent Framework applications](https://learn.microsoft.com/en-us/agent-framework/hosting/)
- [What is Foundry IQ?](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/what-is-foundry-iq)
- [Agent integration options for ontology (preview)](https://learn.microsoft.com/en-us/fabric/iq/ontology/concepts-agent-integration)
- [What is Foundry Local?](https://learn.microsoft.com/en-us/azure/foundry-local/what-is-foundry-local)
- [Dynamics 365 Field Service mobile app overview](https://learn.microsoft.com/en-us/dynamics365/field-service/mobile/overview)
- [AI agents in Dynamics 365 Sales](https://learn.microsoft.com/en-us/dynamics365/sales/ai-agent-overview)
- [Foundry model deployment types](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types)
- [What is Microsoft Entra Agent ID?](https://learn.microsoft.com/en-us/entra/agent-id/what-is-microsoft-entra-agent-id)
- [EU AI Act timeline after the AI Omnibus (Future of Privacy Forum)](https://fpf.org/blog/the-ai-act-implementation-timeline-what-changes-under-the-ai-omnibus/)

---

## 17. Cost and latency optimization levers

**Does the matrix apply to Contoso? Yes, with adjustments.** The $12M budget, 9 languages, offline technicians and consumption growth risk make these levers relevant. Three cautions apply:

- They mainly apply to **custom and low-code workloads you control**. Bought agents expose fewer of these settings.
- "Very High" is a potential, not a promise. Impact depends on volume, repetition and task type.
- No lever may lower safety, access control or EU data residency to save money or time.

### 17.1 Optimization matrix for Contoso

Ratings are qualitative judgments for this case, not measurements or Microsoft benchmarks.

| Optimization Lever | Primary Goal | Cost Impact | Latency Impact |
|---|---|---|---|
| Model Routing | Use the right model for each task | High | Medium (routes to larger models can be slower) |
| SLM vs LLM | Avoid overpowered models | High for high-volume, narrow tasks | High |
| Local AI | Keep diagnosis working offline and reduce API calls | Low to Medium (adds device and support costs) | Medium (depends on device hardware) |
| Edge AI | Process equipment signals near the source and minimize round trips | Low to Medium (adds site hardware) | Very High for real-time signals |
| Fine-Tuning | Improve consistency on a narrow task | Uncertain (training and hosting costs come first) | Medium |
| Traditional ML and Rules | Avoid generative AI when unnecessary | Very High on suitable tasks | Very High on suitable tasks |
| Caching | Eliminate repeated inference | High where questions repeat | Very High on cache hits |
| RAG Optimization | Retrieve less but better context | High | High |

| Lever | Contoso verdict | Main scenarios | When | Guardrail |
|---|---|---|---|---|
| Traditional ML and Rules | **Use first** | 2, 7, 8 | Phase 1 | Explainable decisions; no data scientists, so prefer built-in or partner models |
| RAG Optimization | **Use first** | 2, 3, 4 | Phase 1 | Never trim safety warnings or citations |
| Caching | **Use selectively** | 2 | Phase 2 | Partition by language, region and permissions; expire on content change |
| Model Routing | **Use** | 2, 4, 7 | Phase 2 | EU data needs a Data Zone Standard router deployment, not Auto |
| SLM vs LLM | **Use after testing** | 2, 3 | Phase 2 | Test every language and safety case |
| Local AI | **Required for offline** | 3 | Phase 2 pilot | Justified by connectivity more than by cost |
| Edge AI | **Conditional** | 3, 4 | Phase 3 | Only where sites have sensors and a real-time need |
| Fine-Tuning | **Defer** | 2, 7 | Phase 3 or later | Needs a baseline, quality training data and an owner |

### 17.2 Recommended order of evaluation

```mermaid
flowchart TD
    A["Workload with a cost<br/>or latency problem"] --> B["Measure baseline<br/>quality, cost per task, latency"]
    B --> C["1. Can rules or<br/>traditional ML do it?"]
    C --> D["2. Can retrieval and<br/>prompts be tightened?"]
    D --> E["3. Can repeated work<br/>be cached?"]
    E --> F["4. Can a smaller or<br/>routed model do it?"]
    F --> G["5. Must it run<br/>locally or at the edge?"]
    G --> H["6. Is a gap left that<br/>fine-tuning can close?"]
    H --> I{"Quality and safety held,<br/>targets met?"}
    I -- Yes --> J["Release and monitor"]
    I -- No --> B
```

Offline need in scenario 3 is a hard requirement, so decide on local AI at design time.

### 17.3 Model routing

```mermaid
flowchart TD
    A["Custom workload<br/>calling a model"] --> B{"Do tasks vary widely<br/>in difficulty?"}
    B -- No --> C["Use one tested model"]
    B -- Yes --> D{"Must processing stay<br/>in the EU?"}
    D -- Yes --> E["Router deployment: Data Zone Standard<br/>with Data Zone model deployments"]
    D -- No --> F["Router deployment<br/>with an approved model subset"]
    E --> G{"Beats a single model on<br/>quality, cost and latency,<br/>including routing fee?"}
    F --> G
    G -- Yes --> H["Adopt and log<br/>which model answered"]
    G -- No --> C
```

### 17.4 SLM or LLM

```mermaid
flowchart TD
    A["Task"] --> B{"Narrow and repeatable?<br/>classify, extract, route"}
    B -- No --> L["Use an LLM"]
    B -- Yes --> C{"Does a small model pass<br/>quality tests in every<br/>required language?"}
    C -- No --> L
    C -- Yes --> D{"Safety-critical<br/>judgment?"}
    D -- Yes --> E["Small model assists only<br/>with escalation and human review"]
    D -- No --> S["Use the small model<br/>with fallback to an LLM"]
```

### 17.5 Local AI

```mermaid
flowchart TD
    A["AI on the technician device"] --> B{"Must it work<br/>without a network?"}
    B -- No --> C["Use cloud models"]
    B -- Yes --> D{"Can approved devices run<br/>the model acceptably?"}
    D -- No --> E["Offline search and<br/>guided procedures only"]
    D -- Yes --> F{"Passes diagnosis<br/>and safety tests?"}
    F -- No --> E
    F -- Yes --> G["Local model with<br/>cloud escalation when connected"]
```

### 17.6 Edge AI

```mermaid
flowchart TD
    A["Equipment sensor data"] --> B{"Response needed faster<br/>than a cloud round trip,<br/>or link unreliable?"}
    B -- No --> C["Process in the cloud"]
    B -- Yes --> D{"Can the site host and<br/>secure an edge device?"}
    D -- No --> E["Use device-built-in alarms<br/>and cloud analysis"]
    D -- Yes --> F{"Value exceeds hardware<br/>and support cost?"}
    F -- No --> E
    F -- Yes --> G["Detect at the edge,<br/>send events to the<br/>critical failure workflow"]
```

Edge AI runs near the equipment, for example on a site gateway. Local AI here means the technician's own device. Equipment safety shutdowns stay in certified control systems.

### 17.7 Fine-tuning

```mermaid
flowchart TD
    A["Quality or efficiency gap"] --> B{"Baseline measured and<br/>prompts optimized?"}
    B -- No --> C["Do that first"]
    B -- Yes --> D{"Is the gap missing or<br/>changing knowledge?"}
    D -- Yes --> E["Improve RAG"]
    D -- No --> F{"Enough quality, permitted<br/>training examples and an owner?"}
    F -- No --> G["Defer"]
    F -- Yes --> H{"Gain repays training, hosting<br/>and retesting?"}
    H -- No --> G
    H -- Yes --> I["Fine-tune and compare<br/>against the baseline"]
```

### 17.8 Traditional ML and rules

```mermaid
flowchart TD
    A["Task"] --> B{"Can fixed rules<br/>express it?"}
    B -- Yes --> C["Rules or workflow<br/>coverage, dates, limits"]
    B -- No --> D{"Prediction or scoring<br/>on structured history?"}
    D -- No --> E["Consider generative AI"]
    D -- Yes --> F{"Enough reliable<br/>labeled data and skills?"}
    F -- No --> G["Use built-in product features<br/>or partner help"]
    F -- Yes --> H["Traditional ML<br/>forecast, anomaly, failure risk"]
```

### 17.9 Caching

```mermaid
flowchart TD
    A["Model request"] --> B{"Do similar requests<br/>repeat often?"}
    B -- No --> N["Do not cache responses"]
    B -- Yes --> C{"Depends on live data,<br/>personal data or safety<br/>procedures?"}
    C -- Yes --> N
    C -- No --> D["Partition by language,<br/>region and access group"]
    D --> E["Semantic cache in<br/>API Management with<br/>Azure Managed Redis"]
    E --> F{"False matches within<br/>tolerance?"}
    F -- No --> G["Tighten threshold<br/>or disable"]
    F -- Yes --> H["Set expiry and<br/>invalidate on content change"]
```

### 17.10 RAG optimization

```mermaid
flowchart TD
    A["Grounded answer is<br/>costly, slow or weak"] --> B{"Is it a live fact?<br/>stock, price, entitlement"}
    B -- Yes --> C["Query the system of record"]
    B -- No --> D["Filter by model, revision,<br/>language and permission"]
    D --> E["Tune chunking, hybrid search,<br/>reranking and result count"]
    E --> F["Match retrieval reasoning<br/>effort to question complexity"]
    F --> G{"Recall, groundedness and<br/>citations maintained?"}
    G -- No --> E
    G -- Yes --> H["Release smaller context"]
```

### 17.11 How to prove the impact

Track these before and after each change: cost per resolved case, response time at the 95th percentile, tokens per request, cache hit rate, groundedness and critical safety errors. Change one lever at a time so the effect is clear.

### 17.12 Additional sources

- [Model router frequently asked questions](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-router-faq)
- [Semantic caching for LLM APIs in Azure API Management](https://learn.microsoft.com/en-us/azure/api-management/azure-openai-enable-semantic-caching)
- [Prompt engineering, RAG and fine-tuning](https://learn.microsoft.com/en-us/azure/ai-foundry/openai/concepts/customizing-llms)
