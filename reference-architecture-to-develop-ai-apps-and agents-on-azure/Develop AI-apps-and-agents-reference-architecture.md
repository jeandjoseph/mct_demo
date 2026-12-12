# AI-103 Reference Architecture: Northwind Mutual "ClaimPilot"

A business-first walkthrough of **Course AI-103T00-A: Develop AI apps and agents on Azure**. One realistic use case is built up across the four learning paths, so each diagram shows *why* a service is chosen, not just *what* it does.

> **Naming note.** Azure AI Foundry is now branded **Microsoft Foundry**; this document uses both names interchangeably. Azure AI Speech and Azure AI Translator are added to your requested list because learning path 3 teaches them.
>
> **Source note.** The learning-path structure below (4 paths, 30 modules) follows the published AI-103T00 syllabus. Verify module titles against the [course page](https://learn.microsoft.com/en-us/training/courses/ai-103t00) before publishing, since Microsoft occasionally renames modules.

---

## Table of contents

1. [The business use case](#1-the-business-use-case)
2. [How to read the diagrams](#2-how-to-read-the-diagrams)
3. [Learning path 1: Develop generative AI apps](#3-learning-path-1-develop-generative-ai-apps-in-azure)
4. [Learning path 2: Develop AI agents](#4-learning-path-2-develop-ai-agents-on-azure)
5. [Learning path 3: Develop natural language solutions](#5-learning-path-3-develop-natural-language-solutions)
6. [Learning path 4: Extract insights from visual data](#6-learning-path-4-extract-insights-from-visual-data)
7. [End-to-end reference architecture](#7-end-to-end-reference-architecture)
8. [Exam domain cross-reference](#8-exam-domain-cross-reference)

---

## 1. The business use case

**Company:** Northwind Mutual, a mid-sized property and auto insurer.

**Problem:** Claims take 11 days on average to reach first adjuster contact. Customers submit photos, PDFs, voice calls and emails in several languages. Adjusters spend about 40% of their time re-keying data and searching policy documents.

**Solution: ClaimPilot**, a governed multi-agent assistant that:

| Business goal | Capability | Learning path |
|---|---|---|
| Give advisers fast, grounded answers about policies and claims | Chat app with function calling, evaluated models, safety filters | 1 |
| Automate the claim lifecycle across systems | Orchestrated agents with tools, MCP, knowledge, approvals | 2 |
| Handle calls and emails in any language, redact PII | Speech, Language, Translator, Voice Live agent | 3 |
| Turn photos, videos and documents into structured claim data | Content Understanding, Document Intelligence, Vision, AI Search | 4 |

**Non-negotiables (drive every security and governance choice):**

- Customer PII never reaches logs or prompts unredacted.
- No credentials in code; least-privilege access everywhere.
- Every AI answer about coverage is grounded in the policy documents.
- Payouts above a threshold require a human decision.

---

## 2. How to read the diagrams

Each diagram uses the same colour language so you can trace one concern across all four paths.

| Colour | Meaning |
|---|---|
| Blue | User interaction and channels |
| Green | Data and storage |
| Purple | AI processing |
| Teal | Agent orchestration |
| Red | Security controls |
| Amber | Governance controls |

Solid arrows are the runtime flow. Dotted arrows are control or configuration relationships (identity, config, policy, monitoring).

---

## 3. Learning path 1: Develop generative AI apps in Azure

**Modules covered:** Plan and prepare to develop AI solutions; Select, deploy and evaluate Foundry models; Develop a generative AI chat app; Develop apps that use tools; Optimize model performance; Implement a responsible generative AI solution.

### Business requirement

Claims advisers ask policy and claim-status questions all day. They need a chat assistant that gives accurate, safe answers, can look up live claim data, and costs little to run. Before any AI is built, the team must decide which model to use, how the app authenticates, and where configuration and secrets live.

### Why these services

| Service | Why it is needed here |
|---|---|
| **Microsoft Foundry** (project) | Single workspace for model catalog, deployments, evaluations and tracing; the governance boundary for the solution. |
| **Azure OpenAI Service** | Hosts the chat model deployments. A small, low-cost model handles triage; a larger model handles complex reasoning. |
| **Azure AI Content Safety** | Filters harmful input and output, blocks prompt injection (Prompt Shields) and checks groundedness. |
| **Microsoft Entra ID** | Authenticates advisers (SSO) and issues tokens the app uses. |
| **Azure RBAC** | Grants engineers and the app only the Foundry roles they need. |
| **Managed Identity** | Lets the app call Foundry and Key Vault with no API keys in code. |
| **Azure Key Vault** | Stores the one secret that cannot use identity: the legacy claims API key. |
| **Azure App Configuration** | Holds model deployment name, prompt version and feature flags so you can switch models or roll back prompts without redeploying. |

### Flowchart

```mermaid
flowchart TB
    subgraph BIZ["Business need"]
        B1["Advisers need fast, grounded answers on policies and claims"]
        B2["Constraint: no PII leaks, no unsafe or ungrounded advice, low cost"]
    end

    U1["Claims adviser<br/>web chat app"]

    subgraph SECP["Security controls"]
        EID["Microsoft Entra ID<br/>SSO sign-in, group claims"]
        RBAC["Azure RBAC<br/>Azure AI User for the app<br/>Azure AI Developer for engineers"]
        MI["Managed Identity<br/>app to Foundry and Key Vault<br/>no keys in code"]
        KV["Azure Key Vault<br/>claims API secret only"]
    end

    subgraph GOVP["Governance controls"]
        CFG["Azure App Configuration<br/>deployment name, prompt version,<br/>feature flags, safety thresholds"]
        EVAL["Evaluations<br/>groundedness, relevance, safety,<br/>cost and latency"]
        TRACE["Tracing and monitoring<br/>token use, errors, filter hits"]
    end

    subgraph FND["Microsoft Foundry project"]
        CAT["Model catalog<br/>compare candidate models"]
        DEP["Deploy via Azure OpenAI<br/>small model for triage<br/>larger model for reasoning"]
        GATE{"Meets quality and<br/>cost thresholds?"}
        CS1["Content Safety input check<br/>Prompt Shields, harm categories"]
        LLM["Azure OpenAI chat completion<br/>system prompt plus history"]
        NEED{"Needs live data?"}
        CS2["Content Safety output check<br/>harm filters, groundedness"]
    end

    subgraph TOOLS["Tool calling"]
        FUNC["Function tools<br/>getClaimStatus, getCoverage"]
        CAPI["Claims API"]
    end

    subgraph OPT["Optimization loop"]
        O1["Prompt engineering"]
        O2["Ground with retrieved context"]
        O3["Fine-tune or distill if needed"]
    end

    B1 --> U1
    B2 -.-> CS1
    U1 -->|"signs in"| EID
    EID -->|"access token"| APP["Chat app backend"]
    APP -.->|"authenticates with"| MI
    MI -.->|"role check"| RBAC
    APP -->|"reads settings"| CFG
    MI -->|"fetches secret"| KV

    CAT --> DEP --> EVAL --> GATE
    GATE -->|"no, pick another model"| CAT
    GATE -->|"yes, promote"| CFG

    APP -->|"user question"| CS1
    CS1 -->|"safe"| LLM
    CS1 -->|"blocked"| APP
    LLM --> NEED
    NEED -->|"yes, function call"| FUNC
    FUNC --> CAPI
    KV -.->|"API secret"| FUNC
    CAPI -->|"result"| LLM
    NEED -->|"no"| CS2
    CS2 -->|"answer"| APP
    APP --> U1

    EVAL --> O1 --> O2 --> O3
    O3 -.->|"new version flagged in"| CFG
    LLM -.-> TRACE
    TRACE -.-> EVAL

    classDef user fill:#E3F2FD,stroke:#1565C0,color:#111
    classDef data fill:#E8F5E9,stroke:#2E7D32,color:#111
    classDef ai fill:#F3E5F5,stroke:#6A1B9A,color:#111
    classDef sec fill:#FFEBEE,stroke:#C62828,color:#111
    classDef gov fill:#FFF8E1,stroke:#F9A825,color:#111
    class U1,APP,B1,B2 user
    class CAPI data
    class CAT,DEP,LLM,FUNC,O1,O2,O3,GATE,NEED ai
    class EID,RBAC,MI,KV,CS1,CS2 sec
    class CFG,EVAL,TRACE gov
```

### Key AI-103 exam concepts

- Plan and secure a Foundry resource: projects, endpoints, **keyless auth** with Entra ID and managed identity, RBAC role selection.
- Model selection: compare by task fit, quality, latency and cost; deployment types and quotas.
- Evaluation: built-in evaluators (groundedness, relevance, coherence, safety) and when to gate a release on them.
- Function calling: the model *requests* a tool call; your code executes it and returns the result.
- Optimization order: prompt engineering, then retrieval grounding, then fine-tuning or distillation.
- Responsible AI: content filters, Prompt Shields, groundedness detection, red-teaming.
- Configuration vs secrets: App Configuration for settings, Key Vault for secrets.

### Learner takeaways

- Start with **identity and configuration**, not the model. Security decisions made on day one are cheap; retrofitting them is not.
- Evaluate before you promote. A model that is "good enough" is a measured claim, not a feeling.
- Function calling is how a chat app becomes useful: the model decides *when* to call, your code controls *what* runs.
- Safety checks wrap the model on **both** input and output.

---

## 4. Learning path 2: Develop AI agents on Azure

**Modules covered:** Develop AI agents with Foundry and VS Code; Integrate custom tools; Integrate MCP tools; Build knowledge-enhanced agents with Foundry IQ; Integrate with Microsoft 365; Build agent-driven workflows; Develop an agent with Microsoft Agent Framework; Orchestrate a multi-agent solution; Discover agents with A2A.

### Business requirement

A chat answer is not a finished claim. ClaimPilot must *act*: open a claim, check coverage against policy wording, flag suspicious patterns, email the adjuster, and pause for human approval when a payout is large. It must also collaborate with a repair-network partner's agent that Northwind does not own.

### Why these services

| Service | Why it is needed here |
|---|---|
| **Azure AI Agent Service (Foundry Agent Service)** | Managed runtime for agents: threads, tool execution, built-in tracing. |
| **Microsoft Agent Framework** | Code-first orchestration of several agents and workflows with a human-in-the-loop step. |
| **Azure OpenAI Service** | Reasoning model behind each agent. |
| **Azure AI Search (via Foundry IQ)** | Gives the Coverage agent grounded retrieval over policy documents, with citations. |
| **MCP tools and custom function tools** | MCP exposes the claims system in a reusable, standard way; custom tools cover logic unique to Northwind. |
| **Microsoft 365 integration** | Agent notifies adjusters in Teams and Outlook where they already work. |
| **A2A (agent-to-agent)** | Discover and call the partner's repair-estimate agent without custom integration code. |
| **Entra ID, RBAC, Managed Identity** | Each agent gets its own identity and only the tool permissions it needs. |
| **Key Vault, App Configuration** | MCP server secrets; agent instructions, approval threshold and feature flags. |
| **Content Safety** | Screens agent inputs and outputs, including tool results that may carry injected instructions. |

### Flowchart

```mermaid
flowchart TB
    U["Adviser or customer<br/>Teams or web app"]

    subgraph SECP["Security controls"]
        EID["Microsoft Entra ID<br/>user identity and delegated access"]
        MI["Managed Identity<br/>one identity per agent"]
        RBAC["Azure RBAC<br/>least-privilege tool and data roles"]
        KV["Azure Key Vault<br/>MCP server and partner secrets"]
        CS["Azure AI Content Safety<br/>agent input, output, tool results"]
    end

    subgraph GOVP["Governance controls"]
        CFG["Azure App Configuration<br/>agent instructions version,<br/>approval threshold, feature flags"]
        TRACE["Foundry tracing<br/>every tool call and handoff"]
        HITL{"Payout above<br/>threshold?"}
        HUMAN["Human adjuster approval"]
    end

    subgraph ORCH["Agent orchestration: Microsoft Agent Framework on Foundry Agent Service"]
        ORC["Claims Orchestrator agent<br/>plans, routes, aggregates"]
        A1["Intake agent<br/>opens claim, validates fields"]
        A2["Coverage agent<br/>checks policy wording"]
        A3["Risk signals agent<br/>flags unusual patterns"]
        A4["Communications agent<br/>drafts adjuster and customer messages"]
    end

    subgraph KNOW["Knowledge"]
        IQ["Foundry IQ knowledge base"]
        SRCH["Azure AI Search index<br/>policy documents"]
    end

    subgraph TOOLS["Tools"]
        MCP["MCP server<br/>claims system"]
        FN["Custom function tool<br/>risk scoring rules"]
        M365["Microsoft 365<br/>Outlook and Teams"]
    end

    subgraph EXT["Partner system"]
        A2A["A2A agent card discovery"]
        REP["Repair network agent<br/>estimates and availability"]
    end

    LLM["Azure OpenAI<br/>reasoning model for each agent"]

    U -->|"signs in"| EID
    EID --> ORC
    ORC -->|"reads instructions"| CFG
    ORC -->|"delegates"| A1
    ORC -->|"delegates"| A2
    ORC -->|"delegates"| A3
    ORC -->|"delegates"| A4

    A1 -->|"create claim"| MCP
    A2 -->|"retrieve with citations"| IQ
    IQ --> SRCH
    A3 --> FN
    A4 --> M365
    ORC -->|"needs repair estimate"| A2A
    A2A --> REP

    A1 & A2 & A3 & A4 & ORC --> LLM
    LLM -.-> CS

    ORC --> HITL
    HITL -->|"yes"| HUMAN
    HITL -->|"no"| A4
    HUMAN -->|"approve or reject"| ORC

    MI -.->|"agent identity"| ORC
    MI -.-> RBAC
    RBAC -.->|"scopes tool and data access"| MCP
    RBAC -.-> SRCH
    KV -.->|"secrets"| MCP
    KV -.->|"secrets"| A2A
    ORC -.-> TRACE

    classDef user fill:#E3F2FD,stroke:#1565C0,color:#111
    classDef data fill:#E8F5E9,stroke:#2E7D32,color:#111
    classDef ai fill:#F3E5F5,stroke:#6A1B9A,color:#111
    classDef sec fill:#FFEBEE,stroke:#C62828,color:#111
    classDef gov fill:#FFF8E1,stroke:#F9A825,color:#111
    classDef agent fill:#E0F7FA,stroke:#00838F,color:#111
    class U user
    class SRCH,IQ data
    class LLM,FN,MCP,M365,REP,A2A ai
    class EID,MI,RBAC,KV,CS sec
    class CFG,TRACE,HITL,HUMAN gov
    class ORC,A1,A2,A3,A4 agent
```

### Key AI-103 exam concepts

- **Agent anatomy:** model + instructions + tools + knowledge + threads/state.
- Tool types: function tools, MCP tools, knowledge/retrieval tools, Microsoft 365 connections.
- **Foundry IQ** and Azure AI Search for grounded, cited retrieval.
- Workflows: sequential, parallel and conditional steps, with human-in-the-loop.
- **Agent Framework** orchestration patterns: orchestrator-worker, handoff, group collaboration.
- **A2A**: agent cards advertise capabilities so agents from different owners can interoperate.
- Identity for agents: managed identity and RBAC scope what each agent can touch.
- Defend against prompt injection in tool results, not only user input.

### Learner takeaways

- An agent is a **model with a job description, tools and boundaries**. The boundaries (RBAC, thresholds, approvals) are as important as the prompt.
- Prefer MCP when many agents will reuse a tool; prefer a function tool for one-off, app-specific logic.
- Split agents by responsibility so each has a small tool set and a small permission set.
- Human approval is a first-class workflow step, not an afterthought.

---

## 5. Learning path 3: Develop natural language solutions

**Modules covered:** Analyze text with Azure Language; Text analysis agent with the Language MCP server; Speech-capable generative AI app; Speech-enabled apps with Azure Speech; Speech agent with the Speech MCP server; Azure Speech Voice Live agent; Translate text and speech.

### Business requirement

40% of first notices of loss arrive by phone or email, in English, Spanish and Portuguese. Callers describe accidents, give names and addresses, and are often upset. ClaimPilot must answer calls naturally, understand intent and sentiment, **redact PII before storage**, translate for English-speaking adjusters, and hand a clean structured summary to the Intake agent.

### Why these services

| Service | Why it is needed here |
|---|---|
| **Azure AI Speech** (Voice Live) | Real-time speech-to-speech conversation with low latency: speech recognition, model reasoning and synthesized voice in one session. |
| **Azure AI Language** | PII detection and redaction, sentiment, key phrases, entity recognition and intent classification. |
| **Azure AI Translator** | Text and speech translation so adjusters work in one language. |
| **Language and Speech MCP servers** | Expose these capabilities to agents as standard tools instead of custom SDK wrappers. |
| **Azure OpenAI Service** | Summarization and conversational reasoning in the voice agent. |
| **Azure AI Agent Service / Agent Framework** | Hosts the Voice agent and hands the structured result to the Intake agent from path 2. |
| **Content Safety** | Moderates what the voice agent hears and says. |
| **Entra ID, Managed Identity, RBAC** | Keyless access to Speech, Language and Translator. |
| **Key Vault, App Configuration** | Custom-model secrets if used; supported languages, voice name and redaction categories as settings. |

### Flowchart

```mermaid
flowchart TB
    CALLER["Customer<br/>phone call or email<br/>English, Spanish, Portuguese"]

    subgraph SECP["Security controls"]
        EID["Microsoft Entra ID<br/>caller-facing app identity<br/>adjuster sign-in"]
        MI["Managed Identity<br/>keyless access to Speech,<br/>Language, Translator"]
        RBAC["Azure RBAC<br/>Speech User, Language reader roles"]
        KV["Azure Key Vault<br/>secrets for custom models"]
        CS["Azure AI Content Safety<br/>moderate caller audio transcript<br/>and agent replies"]
    end

    subgraph GOVP["Governance controls"]
        CFG["Azure App Configuration<br/>language list, voice name,<br/>PII categories to redact"]
        AUDIT["Audit and retention<br/>store redacted text only"]
    end

    subgraph VOICE["Voice agent: Foundry Agent Service"]
        VL["Azure AI Speech Voice Live<br/>speech recognition, synthesis,<br/>interruption handling"]
        VA["Voice intake agent<br/>Azure OpenAI reasoning"]
        SMCP["Speech MCP server<br/>tools for the agent"]
    end

    subgraph LANG["Azure AI Language processing"]
        PII["PII detection and redaction"]
        SENT["Sentiment and key phrases"]
        ENT["Entities and intent<br/>claim type, date, location"]
        LMCP["Language MCP server<br/>text analysis agent tools"]
    end

    TR["Azure AI Translator<br/>text and speech to English"]
    SUM["Structured claim summary<br/>JSON with confidence"]
    STORE[("Storage<br/>redacted transcripts")]
    INTAKE["Intake agent<br/>from learning path 2"]
    ESC{"Negative sentiment<br/>or distress?"}
    HUMAN["Route to human adjuster"]

    CALLER -->|"speaks or writes"| VL
    CALLER -.->|"email text"| PII
    VL --> VA
    VA -.-> SMCP
    VL -.->|"moderation"| CS

    VA -->|"transcript"| LMCP
    LMCP --> PII
    PII --> SENT
    SENT --> ENT
    ENT --> ESC
    ESC -->|"yes"| HUMAN
    ESC -->|"no"| TR

    TR --> SUM
    SUM -->|"redacted"| STORE
    SUM --> INTAKE
    STORE -.-> AUDIT

    VA -->|"replies in caller language"| VL
    VL -->|"voice response"| CALLER

    EID -.-> VA
    MI -.-> VL
    MI -.-> PII
    MI -.-> TR
    RBAC -.-> MI
    KV -.-> LMCP
    CFG -.->|"settings"| VL
    CFG -.->|"redaction policy"| PII

    classDef user fill:#E3F2FD,stroke:#1565C0,color:#111
    classDef data fill:#E8F5E9,stroke:#2E7D32,color:#111
    classDef ai fill:#F3E5F5,stroke:#6A1B9A,color:#111
    classDef sec fill:#FFEBEE,stroke:#C62828,color:#111
    classDef gov fill:#FFF8E1,stroke:#F9A825,color:#111
    classDef agent fill:#E0F7FA,stroke:#00838F,color:#111
    class CALLER,HUMAN user
    class STORE,SUM data
    class VL,PII,SENT,ENT,TR,LMCP,SMCP,ESC ai
    class EID,MI,RBAC,KV,CS sec
    class CFG,AUDIT gov
    class VA,INTAKE agent
```

### Key AI-103 exam concepts

- Azure Language features: **PII detection**, sentiment analysis, key phrase extraction, named entity recognition, conversational language understanding.
- Speech: speech-to-text, text-to-speech, SSML, **Voice Live** for real-time voice agents.
- Translation: text vs speech translation, language detection, custom terminology.
- **MCP servers for Language and Speech** let an agent use these services as tools.
- Process order matters: **redact PII before storage and before downstream prompts**.
- Responsible handling of audio and transcripts: consent, retention, moderation.
- Keyless authentication to AI services through managed identity.

### Learner takeaways

- Pre-built AI services (Language, Speech, Translator) are often **cheaper, faster and more predictable** than asking an LLM to do the same job. Use the LLM for reasoning and conversation, the service for deterministic extraction.
- Put PII redaction early in the pipeline so every later component, including logs, sees only safe text.
- Voice Live collapses the speech-recognition, LLM and speech-synthesis chain into one low-latency session.
- Exposing services through MCP makes them reusable by any agent.

---

## 6. Learning path 4: Extract insights from visual data

**Modules covered:** Vision-enabled generative AI app; Generate images; Generate videos with Foundry; Analyze images with Content Understanding; Multimodal analysis with Azure Content Understanding; Content Understanding client app; Extract data with Azure Document Intelligence; Knowledge mining with Azure AI Search.

### Business requirement

Customers upload vehicle damage photos, a property walkthrough video, a repair estimate PDF and a police report. Adjusters currently read each by hand. ClaimPilot must extract structured data from all of them, estimate damage severity from images, compare the repair estimate against the policy, and make the whole evidence pack searchable. It should also produce short customer-education visuals ("what to photograph after an accident").

### Why these services

| Service | Why it is needed here |
|---|---|
| **Azure AI Content Understanding** | One analyzer framework for documents, images, video and audio: define the fields you want (damage area, severity, vehicle part) and get structured output with confidence scores. |
| **Azure AI Document Intelligence** | High-accuracy extraction from forms: repair estimates, invoices, ID documents, police reports, with prebuilt and custom models. |
| **Azure AI Vision** | Deterministic image analysis (tags, captions, OCR, object detection) where a repeatable, non-generative result is preferred. |
| **Azure OpenAI Service** (vision, image and video generation) | Multimodal reasoning over photos; generates customer-education images and short explainer clips. |
| **Azure AI Search** | Indexes extracted content with vectors and semantic ranking so agents and adjusters can find evidence; powers Foundry IQ. |
| **Content Safety** | Screens uploads and **generated** media before display. |
| **Entra ID, RBAC, Managed Identity** | Storage and AI services accessed by identity; adjusters see only their own claims. |
| **Key Vault, App Configuration** | Custom model secrets; confidence thresholds and analyzer IDs as settings. |

### Flowchart

```mermaid
flowchart TB
    CUST["Customer or adjuster<br/>uploads photos, video, PDFs"]

    subgraph SECP["Security controls"]
        EID["Microsoft Entra ID<br/>customer and adjuster identity"]
        RBAC["Azure RBAC<br/>Storage Blob Data Reader for Search<br/>claim-level access for adjusters"]
        MI["Managed Identity<br/>services to storage, Search to AI"]
        KV["Azure Key Vault<br/>custom model secrets"]
        CS["Azure AI Content Safety<br/>screen uploads and generated media"]
    end

    subgraph GOVP["Governance controls"]
        CFG["Azure App Configuration<br/>analyzer IDs, confidence thresholds"]
        REVIEW{"Confidence above<br/>threshold?"}
        HUMAN["Human review queue"]
        LABEL["Label generated media<br/>never use as claim evidence"]
    end

    subgraph INGEST["Ingest and classify"]
        BLOB[("Blob Storage<br/>evidence container")]
        ROUTE{"File type"}
    end

    subgraph EXTRACT["AI extraction"]
        VIS["Azure AI Vision<br/>OCR, tags, object detection"]
        CU_IMG["Content Understanding<br/>image analyzer: damage area,<br/>severity, vehicle part"]
        CU_VID["Content Understanding<br/>video analyzer: room-by-room<br/>property walkthrough"]
        DI["Document Intelligence<br/>repair estimate, invoice,<br/>police report fields"]
        VLM["Azure OpenAI vision model<br/>reasoning over photos"]
    end

    subgraph KM["Knowledge mining"]
        SKILL["AI Search indexer and skillset<br/>OCR, chunking, embeddings"]
        IDX[("Azure AI Search index<br/>vector plus semantic")]
        IQ["Foundry IQ knowledge base"]
    end

    subgraph GEN["Customer education"]
        IMG["Generate image<br/>what to photograph"]
        VID["Generate short video<br/>claim process explainer"]
    end

    AGENT["Evidence agent<br/>Foundry Agent Service"]
    OUT["Structured evidence pack<br/>JSON plus citations"]

    CUST -->|"signs in"| EID
    EID --> CS
    CS -->|"safe upload"| BLOB
    BLOB --> ROUTE
    ROUTE -->|"photo"| CU_IMG
    ROUTE -->|"photo, OCR need"| VIS
    ROUTE -->|"video"| CU_VID
    ROUTE -->|"PDF form"| DI
    CU_IMG --> VLM

    CU_IMG --> REVIEW
    CU_VID --> REVIEW
    DI --> REVIEW
    VLM --> REVIEW
    VIS --> REVIEW
    CFG -.->|"thresholds"| REVIEW
    REVIEW -->|"no"| HUMAN
    REVIEW -->|"yes"| OUT
    HUMAN --> OUT

    BLOB --> SKILL
    OUT --> SKILL
    SKILL --> IDX
    IDX --> IQ
    IQ --> AGENT
    AGENT -->|"compare estimate to policy"| OUT

    AGENT --> IMG
    AGENT --> VID
    IMG --> CS
    VID --> CS
    CS -->|"approved"| LABEL
    LABEL --> CUST

    MI -.-> BLOB
    MI -.-> SKILL
    RBAC -.-> MI
    KV -.-> DI

    classDef user fill:#E3F2FD,stroke:#1565C0,color:#111
    classDef data fill:#E8F5E9,stroke:#2E7D32,color:#111
    classDef ai fill:#F3E5F5,stroke:#6A1B9A,color:#111
    classDef sec fill:#FFEBEE,stroke:#C62828,color:#111
    classDef gov fill:#FFF8E1,stroke:#F9A825,color:#111
    classDef agent fill:#E0F7FA,stroke:#00838F,color:#111
    class CUST,HUMAN user
    class BLOB,IDX,OUT data
    class VIS,CU_IMG,CU_VID,DI,VLM,SKILL,IQ,IMG,VID,ROUTE ai
    class EID,RBAC,MI,KV,CS sec
    class CFG,REVIEW,LABEL gov
    class AGENT agent
```

### Key AI-103 exam concepts

- **Content Understanding**: analyzers, field schemas, multimodal input (document, image, video, audio), confidence scores and grounding.
- **Document Intelligence**: prebuilt vs custom models, when each applies.
- Choosing between Vision (fixed, deterministic features), Content Understanding (custom schema across modalities) and a vision-enabled LLM (open-ended reasoning).
- Image and video generation in Foundry, and the safety checks they require.
- **Knowledge mining** with Azure AI Search: indexer, skillset, chunking, embeddings, vector and semantic ranking.
- Confidence thresholds and human review for extraction results.
- Search-to-storage access with managed identity and the correct data-plane role.

### Learner takeaways

- Match the tool to the shape of the problem: **form** → Document Intelligence; **mixed media with a custom schema** → Content Understanding; **reasoning** → vision-enabled LLM.
- Confidence scores are a governance control. Route low-confidence results to people instead of trusting them.
- Generated media is for education, never evidence. Label it and moderate it.
- Indexing extracted output makes everything you built in paths 1 to 3 smarter, because agents can now retrieve it.

---

## 7. End-to-end reference architecture

All four paths combine into one governed platform. Tags such as **[P2]** show which learning path introduces each element.

```mermaid
flowchart TB
    subgraph CH["Channels"]
        WEB["Adviser web chat [P1]"]
        VOICE["Phone and voice [P3]"]
        UPL["Photo, video, PDF upload [P4]"]
        TEAMS["Teams and Outlook [P2]"]
    end

    subgraph IDG["Identity, security and governance plane"]
        EID["Microsoft Entra ID<br/>users and apps [P1]"]
        RBAC["Azure RBAC<br/>least privilege [P1]"]
        MI["Managed Identity<br/>keyless service access [P1]"]
        KV["Azure Key Vault<br/>secrets [P1]"]
        CFG["Azure App Configuration<br/>prompts, thresholds, flags [P1]"]
        CS["Azure AI Content Safety<br/>input, output, media [P1]"]
        OBS["Foundry evaluations<br/>and tracing [P1 P2]"]
        HITL["Human-in-the-loop<br/>approval and review [P2 P4]"]
    end

    subgraph ORCH["Agent orchestration: Foundry Agent Service and Microsoft Agent Framework [P2]"]
        ORC["Claims Orchestrator agent"]
        AIN["Intake agent"]
        ACV["Coverage agent"]
        AEV["Evidence agent [P4]"]
        ARK["Risk signals agent"]
        ACM["Communications agent"]
        AVO["Voice intake agent [P3]"]
    end

    subgraph AIS["AI capabilities"]
        LLM["Azure OpenAI Service<br/>reasoning, vision, generation [P1 P4]"]
        LANG["Azure AI Language<br/>PII, sentiment, intent [P3]"]
        SPCH["Azure AI Speech and Translator<br/>Voice Live, translation [P3]"]
        VIS["Azure AI Vision [P4]"]
        CU["Azure AI Content Understanding<br/>image, video, document [P4]"]
        DI["Azure AI Document Intelligence [P4]"]
    end

    subgraph KNOW["Knowledge layer"]
        STG[("Blob Storage<br/>redacted transcripts, evidence")]
        IDX[("Azure AI Search<br/>policy and evidence index [P4]")]
        IQ["Foundry IQ knowledge base [P2]"]
    end

    subgraph SYS["Business systems and partners"]
        MCP["Claims system via MCP [P2]"]
        M365["Microsoft 365 [P2]"]
        PART["Repair network agent via A2A [P2]"]
    end

    WEB --> EID
    VOICE --> EID
    UPL --> EID
    TEAMS --> EID
    EID --> CS
    CS --> ORC

    ORC --> AIN
    ORC --> ACV
    ORC --> AEV
    ORC --> ARK
    ORC --> ACM
    ORC --> AVO

    AVO --> SPCH
    AVO --> LANG
    AEV --> CU
    AEV --> DI
    AEV --> VIS
    ACV --> IQ
    AEV --> IQ
    IQ --> IDX
    CU --> STG
    DI --> STG
    LANG -->|"redacted text only"| STG
    STG --> IDX

    AIN --> MCP
    ACM --> M365
    ORC --> PART

    ORC & AIN & ACV & AEV & ARK & ACM & AVO --> LLM

    ORC --> HITL
    CU --> HITL

    MI -.->|"agent and service identity"| ORCH
    MI -.-> AIS
    RBAC -.-> MI
    KV -.-> MCP
    CFG -.->|"settings"| ORCH
    OBS -.->|"traces and evals"| ORCH

    classDef user fill:#E3F2FD,stroke:#1565C0,color:#111
    classDef data fill:#E8F5E9,stroke:#2E7D32,color:#111
    classDef ai fill:#F3E5F5,stroke:#6A1B9A,color:#111
    classDef sec fill:#FFEBEE,stroke:#C62828,color:#111
    classDef gov fill:#FFF8E1,stroke:#F9A825,color:#111
    classDef agent fill:#E0F7FA,stroke:#00838F,color:#111
    class WEB,VOICE,UPL,TEAMS user
    class STG,IDX,IQ,MCP,M365,PART data
    class LLM,LANG,SPCH,VIS,CU,DI ai
    class EID,RBAC,MI,KV,CS sec
    class CFG,OBS,HITL gov
    class ORC,AIN,ACV,AEV,ARK,ACM,AVO agent
```

### How the paths build on each other

| Step | Added by | What it makes possible |
|---|---|---|
| Secure foundation: identity, config, safety, evaluation | Path 1 | Every later component inherits keyless auth, central settings and safety filters. |
| Agents, tools, knowledge, approvals | Path 2 | The system *acts*, not just answers, within defined permissions. |
| Voice and language understanding | Path 3 | New input channel and multilingual handling, with PII removed early. |
| Visual and document extraction, search | Path 4 | Unstructured evidence becomes structured, searchable knowledge that the agents from path 2 use. |

### Service-to-decision summary

| Service | Use it when | Do not use it for |
|---|---|---|
| Azure OpenAI Service | Reasoning, summarization, conversation, multimodal understanding | Deterministic extraction that a dedicated service does better and cheaper |
| Agent Service / Agent Framework | The task needs tools, multiple steps, state or several cooperating agents | Single-turn Q&A |
| Azure AI Language | PII redaction, sentiment, entities, intent at scale | Open-ended generation |
| Azure AI Vision | Repeatable tags, OCR, object detection | Custom domain schemas |
| Content Understanding | Custom structured output from documents, images, video, audio | Highly standardized forms where a prebuilt model exists |
| Document Intelligence | Forms, invoices, IDs with prebuilt or custom models | Free-form video or audio |
| Azure AI Search | Retrieval over your own content, grounding agents | Storing the system of record |
| Content Safety | Screening every input and output, including generated media | Replacing access control |
| Entra ID, RBAC, Managed Identity | Always: who is calling, what they may do, no keys in code | Storing secrets |
| Key Vault | Secrets and certificates that cannot be replaced by identity | Non-secret settings |
| App Configuration | Prompt versions, thresholds, feature flags, model names | Secrets |

---

## 8. Exam domain cross-reference

| AI-103 skills measured area | Primary learning path | Where it appears in this architecture |
|---|---|---|
| Plan and manage an Azure AI solution | 1 (and every path's security plane) | Foundry project, RBAC, managed identity, Key Vault, App Configuration, evaluation, responsible AI |
| Implement generative AI and agentic solutions | 1 and 2 | Chat app, function calling, agents, MCP, Foundry IQ, workflows, multi-agent orchestration, A2A |
| Implement text analysis solutions | 3 | Language, Speech, Translator, Voice Live, Language and Speech MCP servers |
| Implement computer vision solutions | 4 | Vision-enabled LLM, Azure AI Vision, image and video generation, Content Understanding for images and video |
| Implement information extraction solutions | 4 | Content Understanding, Document Intelligence, AI Search knowledge mining |

---

### Suggested repository layout

```text
/
├── README.md                          # this file
├── diagrams/
│   ├── lp1-generative-ai-apps.mmd
│   ├── lp2-ai-agents.mmd
│   ├── lp3-natural-language.mmd
│   ├── lp4-visual-data.mmd
│   └── end-to-end.mmd
└── labs/                              # your hands-on exercises, mapped to the 30 modules
```

*Northwind Mutual and ClaimPilot are fictional and used for teaching only. Model names are intentionally generic (small versus larger model) because model catalogs change frequently.*
