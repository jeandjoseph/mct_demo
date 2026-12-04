# Contoso: Using Sensitive Data Safely with AI
## Five capabilities applied to every architecture layer

> **Inspired by** the IBM Technology video [Can Your AI Use Sensitive Data Safely? 5 Capabilities You Need](https://www.youtube.com/watch?v=jnP9AgtX0qo). The video and its transcript could not be accessed while preparing this file. The five capabilities come from third-party summaries of it (see [Sources](#sources)). **The layer mapping, flowcharts, pros, cons and Microsoft recommendations are this document's own extension, not claims made in the video.**
>
> Contoso is fictional. Product details were checked in December 2026 and can change. This is training material, not legal advice.

Companion files: `Contoso-Agentic-AI-Business-Case.md` and `Contoso-Reference-Architecture.md`.

---

## 1. The five capabilities

| # | Capability | Question it answers | Microsoft options to evaluate |
|---|---|---|---|
| C1 | **Visibility** | Where is regulated data, and where does it move? | Purview Data Map and Data Security Posture Management (DSPM) |
| C2 | **Classification** | How sensitive is it? | Purview classifiers and sensitivity labels |
| C3 | **Residency, sovereignty and localization** | Where may it be stored and processed, and whose laws apply? | Regional environments, Data Zone or regional model deployments, Azure Policy |
| C4 | **Access control** (administration, authentication, authorization, audit) | Who or what may do which action? | Entra ID, Agent ID, role-based and document-level access |
| C5 | **Audit evidence** | Can we prove what happened? | Purview Audit, Azure Monitor, immutable storage |

- **Residency:** where data is physically stored.
- **Sovereignty:** which laws and authorities have power over it. A US company storing data in Germany may face German and EU law as well as obligations at home.
- **Localization:** a legal requirement to keep data in a particular place.

```mermaid
flowchart LR
    C1["C1 Visibility<br/>find it"] --> C2["C2 Classification<br/>label it"]
    C2 --> C3["C3 Jurisdiction<br/>place it"]
    C3 --> C4["C4 Access control<br/>limit it"]
    C4 --> C5["C5 Audit evidence<br/>prove it"]
    C5 -- "findings improve coverage" --> C1
```

---

## 2. Can the AI use this data? Master decision flow

```mermaid
flowchart TD
    A["AI use case requests data"] --> B{"C1: Source known,<br/>owned and mapped?"}
    B -- No --> B1["Block: discover and<br/>assign an owner"]
    B -- Yes --> C{"C2: Classified?"}
    C -- No --> C1["Block: treat as restricted<br/>until classified"]
    C -- Yes --> D{"Purpose lawful and<br/>data necessary?"}
    D -- No --> D1["Do not use, minimize<br/>or anonymize"]
    D -- Yes --> E{"C3: Storage, processing and<br/>every tool allowed in<br/>this jurisdiction?"}
    E -- No --> E1["Use a compliant region<br/>or remove that component"]
    E -- Yes --> F{"C4: User AND agent<br/>both authorized?"}
    F -- No --> F1["Deny and log"]
    F -- Yes --> G{"C5: Can the interaction<br/>be evidenced?"}
    G -- No --> G1["Do not release<br/>to production"]
    G -- Yes --> H{"High-impact action?"}
    H -- Yes --> I["Human approval"]
    H -- No --> J["Allow with monitoring"]
    I -- Approved --> J
    I -- Rejected --> F1
```

"Purpose lawful and data necessary" is an added gate. The five capabilities do not replace a legal basis, data minimization or an impact assessment.

---

## 3. Layered view

```mermaid
flowchart TB
    L1["Layer 1: Users and channels"] --> L2["Layer 2: Agents<br/>buy, extend, build"]
    L2 --> L3["Layer 3: Integration and tools<br/>APIs, MCP, A2A, workflows"]
    L2 --> L4["Layer 4: Knowledge<br/>RAG, embeddings, ontology"]
    L3 --> L5["Layer 5: Systems of record<br/>Dynamics 365, SAP, SharePoint, Fabric"]
    L4 --> L5
    L2 --> L6["Layer 6: Models and hosting"]
    L1 --> L7["Layer 7: Offline and edge devices"]
    L7 -- "sync" --> L3
    X["C1 to C5 apply at every layer"] ~~~ L1
```

---

## 4. Layer 1: Users and channels

```mermaid
flowchart TD
    A["Seller, representative, technician,<br/>executive, customer or distributor"] --> B["Authenticate<br/>MFA or passkey where possible"]
    B --> C{"Device and context<br/>trusted?"}
    C -- No --> D["Block or limit"]
    C -- Yes --> E["Screen prompt and uploads<br/>for sensitive data"]
    E --> F{"Allowed in this channel?"}
    F -- No --> G["Warn, redact or block"]
    F -- Yes --> H["Disclose AI use, send to agent,<br/>log the interaction"]
```

| Capability | Consider | Pros | Cons |
|---|---|---|---|
| **C1 Visibility** | Inventory channels, uploads and unapproved AI apps | Reveals shadow AI | Monitoring raises employee privacy questions |
| **C2 Classification** | Detect sensitive data in prompts, photos and files | Stops leaks at entry | False positives frustrate users; images and voice are harder |
| **C3 Jurisdiction** | Know where chat, voice and transcripts are processed | Prevents hidden cross-border flows | Regional channels add cost and complexity |
| **C4 Access** | Conditional access; separate customer and partner identities | Strong first barrier | Sign-in friction, especially for field and partner users |
| **C5 Evidence** | Record user, channel, time and AI disclosure | Supports complaints and investigations | Transcripts become sensitive data too |

---

## 5. Layer 2: Agents

```mermaid
flowchart TD
    A["Agent receives request"] --> B{"Registered, with owner<br/>and own identity?"}
    B -- No --> C["Do not run"]
    B -- Yes --> D{"Acting for a user?"}
    D -- Yes --> E["Permissions = user rights<br/>AND agent scope"]
    D -- No --> F["Narrow agent-only scope"]
    E --> G["Retrieve minimum data"]
    F --> G
    G --> H["Check output for leakage"]
    H --> I{"Write or high-impact<br/>action?"}
    I -- Yes --> J["Human approval"]
    I -- No --> K["Respond and log"]
    J --> K
```

| Capability | Consider | Pros | Cons |
|---|---|---|---|
| **C1 Visibility** | Registry of bought, extended and built agents and their data | Controls sprawl | Needs upkeep; unregistered tools can be missed |
| **C2 Classification** | Carry source sensitivity into answers and generated files | Protection follows the content | Inheritance is not automatic everywhere |
| **C3 Jurisdiction** | Check each agent product, model provider and optional feature | Avoids assuming one setting covers all | Some features or models may be unavailable in-region |
| **C4 Access** | Own identity, least privilege, on-behalf-of access | Limits blast radius | Harder design; autonomous runs need separate rules |
| **C5 Evidence** | Log prompts, responses, tool calls, agent version and model | Explains agent behavior | High volume, cost and retention duties |

| Agent approach | Pros for sensitive data | Cons for sensitive data |
|---|---|---|
| **Buy** | Built-in permission and compliance integration | Less control over processing and logging detail |
| **Extend** | Reuses platform controls, quick to deliver | Each connector and knowledge source widens exposure |
| **Build** | Full control of filtering, routing and evidence | You own every control, test and failure |
| **Multi-agent** | Separates duties and permissions | More handoffs where data can leak or traces can break |

**Check:** Microsoft states that Agent 365 created content does not inherit sensitivity labels from its source. Plan labeling of generated output.

---

## 6. Layer 3: Integration and tools

```mermaid
flowchart TD
    A["Agent calls a tool, API<br/>or partner agent"] --> B["API Management<br/>authenticate and rate limit"]
    B --> C{"Tool on allow list?"}
    C -- No --> X["Deny and log"]
    C -- Yes --> D{"Caller owns or may<br/>access this record?"}
    D -- No --> X
    D -- Yes --> E{"Crosses a border or<br/>leaves the company?"}
    E -- Yes --> F{"Transfer permitted?"}
    F -- No --> X
    F -- Yes --> G["Send minimum fields"]
    E -- No --> G
    G --> H["Validate response as<br/>untrusted input, then log"]
```

| Capability | Consider | Pros | Cons |
|---|---|---|---|
| **C1 Visibility** | Map every connector, MCP server, A2A partner and flow | Exposes data movement | Hard to see inside third-party services |
| **C2 Classification** | Tag API fields by sensitivity; mask what is not needed | Enables field-level minimization | Schemas drift and need maintenance |
| **C3 Jurisdiction** | Check gateway, cache, logs and partner locations | Catches indirect transfers | Regional duplicates of infrastructure |
| **C4 Access** | Scoped tokens, record-level checks, no shared admin accounts | Enforced in code, not prompts | SAP and legacy identity mapping can be difficult |
| **C5 Evidence** | One correlation ID across agent, gateway and system | End-to-end tracing | Legacy and partner systems may not pass it on |

---

## 7. Layer 4: Knowledge: RAG, embeddings and ontology

```mermaid
flowchart TD
    A["Document source"] --> B["Capture permissions<br/>and labels"]
    B --> C["Classify before indexing"]
    C --> D{"Too sensitive or<br/>no lawful purpose?"}
    D -- Yes --> E["Exclude"]
    D -- No --> F["Chunk with permissions<br/>on every chunk"]
    F --> G["Embed and index<br/>in an approved region"]
    G --> H["Query with user identity"]
    H --> I["Filter BEFORE content<br/>reaches the model"]
    I --> J["Cited answer and log"]
    A -- "permission change or deletion" --> K["Resync or remove"]
    K --> G
```

| Capability | Consider | Pros | Cons |
|---|---|---|---|
| **C1 Visibility** | Inventory sources, indexes, embeddings and caches | Shows every copy of the data | 30 years of archives take significant effort |
| **C2 Classification** | Label at ingestion and keep labels on chunks | Enables filtering and exclusion | About 30% of manuals are scanned, duplicated or outdated |
| **C3 Jurisdiction** | Keep EU indexes and embedding calls in approved locations | Clear residency boundary | Split indexes reduce cross-region knowledge reuse |
| **C4 Access** | Document-level trimming at query time | Reduces oversharing | Copied permissions can lag the source |
| **C5 Evidence** | Record documents, versions and labels used per answer | Makes answers defensible | Needs version retention and storage |

| Azure AI Search permission option | Status checked | Trade-off |
|---|---|---|
| Security filters | Generally available | Flexible, but your application builds and enforces the filter |
| Native ACL and role scopes, including SharePoint ACLs | Generally available in REST 2026-10-01 | Less custom code; supports only a subset of permission models |
| Purview sensitivity label enforcement | **Preview** | Policy-aware; single-tenant, with indexing and query limitations |

Permission refresh is not immediate revocation. Set a resync target and test it.

**Embeddings and ontology are sensitive too.** Protect vectors like the source text, and restrict ontology relationships that reveal customer or employee facts.

---

## 8. Layer 5: Systems of record

```mermaid
flowchart LR
    A["Dynamics 365, SAP,<br/>SharePoint, archives, email"] --> B["Scan and map"]
    B --> C["Classify and label"]
    C --> D["Fix oversharing and<br/>set retention"]
    D --> E["Expose through<br/>governed interfaces"]
    E --> F["Log access and changes"]
    F -- "rescan" --> B
```

| Capability | Consider | Pros | Cons |
|---|---|---|---|
| **C1 Visibility** | Scan structured and unstructured stores and follow lineage | Foundation for all other controls | Legacy repositories may lack scanners |
| **C2 Classification** | Common scheme: Public, Internal, Confidential, Restricted | Consistent decisions | Automated labels can be wrong; owners must sample |
| **C3 Jurisdiction** | Record storage, backup, support access and replication regions | Evidence for regulators | Multiple ERP and CRM systems differ |
| **C4 Access** | Role reviews and removal of stale or broad access | Benefits security beyond AI | Cleanup is slow and politically sensitive |
| **C5 Evidence** | System audit trails with defined retention | Authoritative change history | Inconsistent formats across systems |

---

## 9. Layer 6: Models and hosting

```mermaid
flowchart TD
    A["Choose model and runtime"] --> B{"EU restricted data?"}
    B -- Yes --> C["EU regional or Data Zone<br/>deployment; verify provider"]
    B -- No --> D["Approved deployment<br/>for that region"]
    C --> E{"Features, tools and<br/>fallbacks also compliant?"}
    E -- No --> F["Disable or replace"]
    F --> E
    E -- Yes --> G["Private networking,<br/>encryption, managed identity"]
    D --> G
    G --> H["Log model, version<br/>and deployment"]
```

| Capability | Consider | Pros | Cons |
|---|---|---|---|
| **C1 Visibility** | Inventory models, deployments, fine-tunes and evaluation sets | No hidden copies in test data | Frequent model changes |
| **C2 Classification** | Match allowed models to sensitivity levels | Simple routing rule | May exclude the strongest or cheapest model |
| **C3 Jurisdiction** | Check inference location separately from storage | Closes a common gap | Global options may offer more capacity but fail residency needs |
| **C4 Access** | Restrict who deploys, tunes and calls models | Prevents unauthorized use | More platform administration |
| **C5 Evidence** | Keep model version, configuration and evaluation results | Reproducible reviews | Retired models limit exact replay |

**Verify for Microsoft Copilot:** Microsoft documents that Anthropic models are excluded from the EU Data Boundary, and that web search sends generated queries to Bing. Review model provider, web search and LLM routing settings.

**Model router:** for EU data, use a Data Zone Standard deployment. The automatic option processes data as Global Standard.

---

## 10. Layer 7: Offline and edge devices

```mermaid
flowchart TD
    A["Before visit: sync only<br/>assigned, permitted data"] --> B["Encrypted managed device"]
    B --> C["Local model and index"]
    C --> D["Queue actions and logs<br/>in protected storage"]
    D --> E{"Reconnected?"}
    E -- No --> F{"Offline period expired?"}
    F -- No --> C
    F -- Yes --> G["Lock cached data"]
    E -- Yes --> H["Recheck identity and permissions,<br/>sync, purge unneeded data"]
    I["Lost or stolen"] --> J["Remote wipe when reachable"]
```

| Capability | Consider | Pros | Cons |
|---|---|---|---|
| **C1 Visibility** | Know which device holds which customer data | Faster incident response | No live view while offline |
| **C2 Classification** | Keep labels in local packages; exclude restricted content | Limits exposure | Technicians may lack information they need |
| **C3 Jurisdiction** | Consider travel across borders with cached data | Local processing reduces transfers | A moving device can itself be a transfer |
| **C4 Access** | Device compliance, local authentication, expiry | Protects data without network | Revocation is delayed until reconnection or expiry |
| **C5 Evidence** | Tamper-evident local queue uploaded later | Keeps the evidence chain | Logs can be lost with the device |

---

## 11. Audit evidence chain

```mermaid
flowchart LR
    A["Capture automatically<br/>user, agent, data, label,<br/>tool, model, decision"] --> B["Central collection with<br/>correlation ID"]
    B --> C["Immutable retention<br/>for required records"]
    C --> D["Analyze and alert"]
    D --> E["Evidence pack<br/>for auditors"]
    D --> F["Incident response"]
    F --> G["Fix controls"]
    G --> A
```

- A searchable audit log is not automatically immutable. Export required records to write-once storage with a retention policy.
- Immutability can conflict with deletion duties. Keep personal content out of permanent logs where an identifier or hash is enough.
- Microsoft documents that Agent 365 prompts and responses are captured in the unified audit log. Copilot interaction records should not be assumed to contain prompt text; check the schema.
- Logs for non-Microsoft AI apps need pay-as-you-go billing and are retained for 180 days. Budget separately if you need longer.

---

## 12. Overall pros and cons

| Capability | Main benefit | Main drawback | Effort | Phase |
|---|---|---|---|---|
| C1 Visibility | You can protect what you can find | Never fully complete | High | 0, then continuous |
| C2 Classification | Policies can be automated | Mislabeling creates false confidence or blocks work | High | 0 to 1 |
| C3 Jurisdiction | Lowers legal and contractual risk | Duplicated resources and fewer choices | Medium to High | 0 design |
| C4 Access control | Direct reduction of exposure | Complex across agents and legacy systems | High | 1 onward |
| C5 Audit evidence | Proof and faster investigations | Cost, volume and privacy of logs | Medium | 1 onward |

Effort and phase are judgments for Contoso. Phases follow the roadmap in the reference architecture.

---

## 13. Apply it to the Contoso scenarios

| Scenario | Key data risk | Priority capabilities | Release test |
|---|---|---|---|
| Seller productivity | Overshared files and mail | C2, C4 | A seller cannot surface another team's restricted deal |
| Triage and self-service | Customer sees another customer's data | C4, C5 | Cross-customer requests are all denied |
| Field diagnosis | Lost device | C3, C4 | Expired or wiped device exposes nothing |
| Critical equipment failure | Data spread across agents | C4, C5 | One trace reconstructs the whole event |
| Distributor collaboration | Partner over-access and injection | C3, C4 | Only that distributor's minimum fields return |
| Executive insights | Aggregates reveal individuals | C2, C4 | Row and column restrictions hold |
| Warranty claims | Personal and financial data in decisions | C4, C5 | Each decision shows evidence and approver |
| Weekly pipeline report | Wide distribution | C2, C4 | Recipients see only permitted data |

---

## 14. Learner exercise

1. Pick one scenario and trace one sensitive record through all seven layers.
2. Name the weakest of the five capabilities on that path.
3. Propose a control and state one benefit and one drawback.
4. Show the evidence you would hand an auditor.

---

## Sources

**Summaries of the video (third party)**
- [daily.dev summary](https://daily.dev/posts/can-your-ai-use-sensitive-data-safely-5-capabilities-you-need-txqhemduj)
- [we-make.ai article (German)](https://we-make.ai/blog/sensible-daten-ki-fuenf-kontrollen/)
- [uptodatewebdesign.com article (Dutch)](https://www.uptodatewebdesign.com/2026/11/gevoelige-data-veilig-ai-pijlers-ibm.html)

**Microsoft Learn**
- [Purview for Agent 365](https://learn.microsoft.com/en-us/purview/ai-agent-365)
- [Audit logs for Copilot and AI applications](https://learn.microsoft.com/en-us/purview/audit-copilot)
- [Document-level access control in Azure AI Search](https://learn.microsoft.com/en-us/azure/search/search-document-level-access-overview)
- [Sensitivity label ingestion in Azure AI Search (preview)](https://learn.microsoft.com/en-us/azure/search/search-indexer-sensitivity-labels)
- [Data, privacy and security for Microsoft Copilot](https://learn.microsoft.com/en-us/copilot/plan/microsoft-365-copilot-privacy)
- [Model router FAQ](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-router-faq)
