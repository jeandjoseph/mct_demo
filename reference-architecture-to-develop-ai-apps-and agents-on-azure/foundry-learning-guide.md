# Microsoft Foundry: an end-to-end learning guide

**You will learn:** what Foundry is, which parts do what, and how to take an agent from idea to production.

**Running example:** an HR helpdesk agent that answers policy questions from company documents. It's made up, to make each stage concrete.

## The big idea

Microsoft Foundry is an Azure platform that brings **models, agents and tools** together, with shared access control, networking and policies.

An **agent** is a model, plus instructions, plus tools, that can reason over a request and act.

| Part | Think of it as | What it does |
|---|---|---|
| Foundry Models | The brain | Catalog of more than 10,000 models |
| Foundry Agent Service | The worker | Builds, runs and hosts agents |
| Foundry IQ | The library | Retrieves organizational knowledge for agents |
| Foundry Tools | The hands and senses | Speech, translation, language, document processing and more |
| Observability and evaluation | The report card | Traces, evaluates and monitors |
| Foundry Control Plane | The rulebook | Governs agents, tools and knowledge |
| Foundry Local | The offline option | Runs models on a device |

## The journey

```mermaid
flowchart LR
    A["1. Plan"] --> B["2. Create resource<br/>and project"]
    B --> C["3. Choose a model"]
    C --> D["4. Build an agent"]
    D --> E["5. Add knowledge<br/>and tools"]
    E --> F["6. Test and evaluate"]
    F --> G["7. Deploy and share"]
    G --> H["8. Monitor and govern"]
    H -. "improve" .-> D
```

---

## Stage 1: Plan

**Goal:** know what you need before you create anything. Start with what you need, then decide what's hard to change, then build.

### Step 1: Use case

What should the agent do, and how will you know it works? Write test questions with expected answers now, including some it should refuse.

**Example:** write 20 real HR questions.

### Step 2: Features

Do you need knowledge (Foundry IQ), memory (preview), Guardrails or voice? This affects which models you can use.

### Step 3: Agent type

```mermaid
flowchart TD
    A{"Do you need your own code<br/>or framework?"} -- No --> B["Prompt agent"]
    A -- Yes --> C["Hosted agent"]
    B --> D{"Spoken conversation?"}
    D -- Yes --> E["Voice-based prompt agent"]
    D -- No --> F["Text prompt agent"]
    C --> G{"Must it run on your<br/>own Kubernetes?"}
    G -- No --> H["Fully managed hosting"]
    G -- Yes --> I["Own AKS (preview)"]
```

Own AKS hosting is in preview. You confirm the hosting choice in Step 6.

### Step 4: Model

Which model fits, and where is it hosted? Stage 3 explains the options. If you need Foundry IQ, agent memory or Guardrails, deploy the model directly in Foundry, because connected models don't support them.

**Using a model hosted elsewhere? Ask two questions.**

1. Need token limits, governance or routing?
2. If not, what hosts it?

```mermaid
flowchart TD
    A{"Need token limits,<br/>governance or routing?"}
    A -- Yes --> B["AI Gateway"]
    A -- No --> C{"What hosts it?"}
    C -- "Another Foundry resource" --> D["Microsoft Foundry"]
    C -- "Azure OpenAI resource" --> E["Azure OpenAI"]
    C -- "OpenAI-compatible endpoint" --> F["OpenAI"]
    C -- "Serverless deployment" --> G["Serverless Model<br/>(preview, not for production)"]
```

The boxes at the ends are the connection types you pick in Foundry.

### Step 5: Security and data

Who gets access, and what rules apply to your data?

**Do teams need strict isolation of Speech or Language outputs?**

This matters if you use your own storage. Anyone with access to the resource can see those outputs, even across projects.

```mermaid
flowchart TD
    A{"Do teams need strict isolation<br/>of Speech or Language outputs?"}
    A -- Yes --> B["Separate Foundry resources<br/>and storage accounts"]
    A -- No --> C["One Foundry resource,<br/>multiple projects"]
```

### Step 6: Choices made at creation

Settle these before creating the resource:

- Hosted agents on fully managed hosting, or on your own AKS cluster (preview)?
- If you use Speech or Language, must their data be in your own storage? This needs Bicep, ARM or Terraform and can't be changed later.

### Step 7: Cost and region

Are your models and features available in your region, and within budget? Check the live pricing and region pages. This guide doesn't cover quotas, regional availability or detailed pricing.

---

## Stage 2: Create the resource and project

**Goal:** a project you can work in.

- A **Foundry resource** is the Azure container. **Projects** sit inside it and organize your work.
- You need an Azure subscription to build agents. Creating a resource needs a role such as Foundry Account Owner or Foundry Owner.
- Team members get the **Foundry User** role.
- Portal: [ai.azure.com](https://ai.azure.com).

**Example:** create an `hr-helpdesk` project and give the HR tech team access.

**Choose how you work:**

| Surface | Good for |
|---|---|
| Foundry portal | Exploring and building prompt agents without code |
| SDKs (Python, C#, JavaScript, Java) | Building applications |
| Azure Developer CLI (`azd`) | Hosted agent projects from the command line |
| Visual Studio Code | Building and debugging in the editor |
| Coding agents and MCP | Driving Foundry from tools such as GitHub Copilot or Claude Code |

## Stage 3: Choose a model

**Goal:** a model that fits the task, budget and compliance needs.

| Model category | What it means |
|---|---|
| Sold by Azure | Microsoft hosts, sells and supports them, with enterprise SLAs |
| Partners and community | Supported by their providers. Most of the catalog |

| Deployment option | How you pay | Note |
|---|---|---|
| Serverless | Usually per token, or reserved capacity | Microsoft hosts the model |
| Managed compute | Virtual machine core hours | Needs a hub-based project in the classic portal |
| Instant access (preview) | Check the pricing page | Call supported models by name, no deployment |

- Compare models with the catalog's benchmarks and your own data.
- Choose global, data zone or regional processing to match compliance needs.
- Models get retired, so plan for upgrades.
- To reuse a model hosted elsewhere, use a **connection**. Connected models don't support Foundry IQ, agent memory, Guardrails and some other features.

**Example:** the HR agent will use Foundry IQ, so deploy the model directly in the project.

## Stage 4: Build an agent

**Goal:** a working agent.

- **Prompt agent:** you give instructions, a model and tools. Foundry runs it.
- **Hosted agent:** you bring code, for example Microsoft Agent Framework, LangChain, LangGraph or Semantic Kernel.
- You can start with a prompt agent and move to code later.
- If you only need to send a prompt and get a reply, a model call is enough.

**Example:** start with a prompt agent: "Answer HR policy questions. Say so when you don't know."

## Stage 5: Add knowledge and tools

**Goal:** answers grounded in your data, and the ability to act.

**Foundry IQ (knowledge)**

- Builds reusable knowledge bases from sources such as SharePoint, Blob Storage, OneLake, the web and MCP servers.
- **Agentic retrieval** plans the queries, searches and iterates.
- Respects user permissions, including document-level access.
- Requires an **Azure AI Search** resource.

**Tools (actions)**

- A **Foundry Toolbox** is the recommended way to add tools to an agent.
- Connect business systems through Azure Logic Apps, your own APIs or MCP.
- **Memory** (preview) lets an agent keep information for later.

**Example:** connect the HR policy library through Foundry IQ, so employees only get answers from documents they may read.

## Stage 6: Test and evaluate

**Goal:** evidence that the agent is good enough.

- Try prompts in the playground.
- Run **evaluations** for qualities such as relevance, groundedness, coherence and safety.
- Read **traces** to see what the agent did at each step.

**Example:** run the 20 HR questions from Stage 1.

## Stage 7: Deploy and share

**Goal:** people can use it.

- Hosted agents get a managed endpoint, scaling and identity.
- Deploy them from source code or a container image. Own AKS supports container images only.
- Agents can be published to Microsoft Teams and Microsoft 365 Copilot.

**Example:** publish the HR agent to Teams.

## Stage 8: Monitor and govern

**Goal:** keep it safe, reliable and affordable.

- Monitor with dashboards (some in preview) and Azure Monitor.
- Control access with Microsoft Entra ID and role-based access.
- Apply content filters, network isolation and Azure Policy.
- Don't assume every model or API has content filtering on. Check yours.
- Pricing is consumption-based, and each service is billed its own way.

**Example:** review failed questions weekly, update instructions or documents, then evaluate again.

---

## Names that changed

Older tutorials may use the previous names.

| Previous | Current |
|---|---|
| Azure AI Studio / Azure AI Foundry | Microsoft Foundry |
| Azure AI Services | Foundry Tools |
| Assistants API | Responses API |
| Threads, Runs, Assistants | Conversations, Responses, Agent Versions |
| Hub-based setup | Foundry resource with projects |

## Check your understanding

<details><summary>1. What makes an agent different from a model?</summary>
It adds instructions and tools, so it can reason over a request and act.
</details>

<details><summary>2. When would you choose a hosted agent?</summary>
When you need to run your own code or framework.
</details>

<details><summary>3. What extra Azure resource do Foundry IQ knowledge bases need?</summary>
Azure AI Search.
</details>

<details><summary>4. Which storage choice can't be changed after the resource is created?</summary>
Your own storage account for Speech and Language.
</details>

<details><summary>5. Can a connected model use Foundry IQ?</summary>
No. Deploy the model directly in Foundry.
</details>

## Hands-on path

1. [Make your first model call](https://learn.microsoft.com/en-us/azure/foundry/quickstarts/get-started-code)
2. [Create a prompt agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/prompt-agent)
3. [Connect a knowledge base](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/foundry-iq-connect)
4. [Evaluate your agent](https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/evaluate-agent)
5. [Deploy a hosted agent](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/quickstart-hosted-agent)

## Sources

Read from saved copies (date in brackets). Features and preview status change, so check the live pages.

- [Microsoft Foundry product page](https://azure.microsoft.com/en-us/products/ai-foundry/) (October 26, 2026)
- [What is Microsoft Foundry?](https://learn.microsoft.com/en-us/azure/foundry/what-is-foundry) (December 24, 2026)
- [Foundry documentation hub](https://learn.microsoft.com/en-us/azure/foundry/) (October 27, 2026)
- [Foundry Models overview](https://learn.microsoft.com/en-us/azure/foundry/concepts/foundry-models-overview) (December 16, 2026)
- [Foundry IQ](https://azure.microsoft.com/en-us/products/ai-foundry/iq/) (October 26, 2026)
- [Connected models](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/connected-models) (November 22, 2026)
- [Create a project](https://learn.microsoft.com/en-us/azure/foundry/how-to/create-projects) (December 7, 2026)
- [Own storage for Speech and Language](https://learn.microsoft.com/en-us/azure/foundry/how-to/bring-your-own-azure-storage-speech-language-services) (December 15, 2026)
- [Hosted agent on own AKS](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agent-own-aks) and [its limitations](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agent-own-aks-feature-availability) (December 4, 2026)

The hands-on links come from those pages. I haven't tested the quickstarts.
