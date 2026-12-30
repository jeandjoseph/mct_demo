# Microsoft Foundry: an end-to-end learning guide

**You will learn:** the Foundry architecture, the design decisions that matter, and the lifecycle of an agent from plan to production.

**How to read it:** each stage starts with its goal and ends with an **exit check**. Don't move on until you can tick it.

**Running example:** an HR helpdesk agent that answers policy questions from company documents. It's made up, to make each stage concrete.

## Contents

- [Architecture](#architecture)
- [Agent fundamentals](#agent-fundamentals)
- [Lifecycle](#lifecycle)
- Stages: [1 Plan](#stage-1-plan) · [2 Provision](#stage-2-provision-the-resource-and-project) · [3 Model](#stage-3-choose-a-model) · [4 Build](#stage-4-build-an-agent) · [5 Ground and act](#stage-5-add-knowledge-and-tools) · [6 Evaluate](#stage-6-test-and-evaluate) · [7 Deploy](#stage-7-deploy-and-share) · [8 Operate](#stage-8-monitor-and-govern) · [9 Scale](#stage-9-roll-out-across-your-organization)
- [Reference](#names-that-changed)

## Architecture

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

### Resource hierarchy

```mermaid
flowchart TD
    S["Azure subscription"] --> RG["Resource group"]
    RG --> R["Foundry resource<br/>Microsoft.CognitiveServices/accounts"]
    R --> D["Model deployments"]
    R --> P1["Default project<br/>accounts/projects"]
    R --> P2["Additional projects"]
    P1 --> A["Agents, files, evaluations"]
```

- **Resource level:** networking, encryption, deployments and shared connections.
- **Project level:** the development boundary, with its own access control, agents and connections.

## Agent fundamentals

### Why an AI agent?

Because traditional AI helps you find answers, while an AI agent can help you achieve goals.

The real value of an AI agent is its ability to move beyond generating responses toward reasoning, planning, using tools, taking actions, and evaluating results.

| You need | Use | Example |
|---|---|---|
| Fixed rules that never change | Ordinary code or a workflow | Calculate leave balance |
| One answer to one prompt | A model call | Summarize a policy |
| To decide the steps, use tools and act | An agent | Check the policy, look up the balance, file the request |

Start with the simplest one that does the job.

### Anatomy of an AI agent

```mermaid
flowchart LR
    U["User request"] --> M["Model<br/>(the brain)"]
    I["Instructions<br/>(the job description)"] --> M
    K["Knowledge<br/>(Foundry IQ)"] <--> M
    T["Tools<br/>(the hands)"] <--> M
    Mem["Memory<br/>(what it remembers)"] <--> M
    M --> R["Answer or action"]
    G["Guardrails and identity<br/>(the limits)"] -.- M
```

### The agent loop

```mermaid
sequenceDiagram
    participant U as User
    participant A as Agent runtime
    participant M as Model
    participant T as Tools and knowledge
    U->>A: Request
    A->>M: Instructions, history, tool definitions
    loop Until the model can answer
        M-->>A: Tool call
        A->>T: Run tool or retrieve
        T-->>A: Result
        A->>M: Add result to context
    end
    M-->>A: Final answer
    A-->>U: Response
```

With **function calling**, your application runs the tool and returns the result.

## Lifecycle

```mermaid
flowchart LR
    A["1. Plan"] --> B["2. Create resource<br/>and project"]
    B --> C["3. Choose a model"]
    C --> D["4. Build an agent"]
    D --> E["5. Add knowledge<br/>and tools"]
    E --> F["6. Test and evaluate"]
    F --> G["7. Deploy and share"]
    G --> H["8. Monitor and govern"]
    H --> I["9. Roll out"]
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

Record these before provisioning. Details are in [Creation options](#creation-options-plan-before-you-select-create).

| Decision | Options |
|---|---|
| Hosted agent compute | Foundry managed, or your AKS cluster (preview) |
| Agent network | No outbound networking, or custom VNet |
| Agent state | Microsoft-managed, or your Cosmos DB, Foundry IQ and Storage |
| Speech and Language storage | On the Foundry resource, or your storage account |

### Step 7: Cost and region

Are your models and features available in your region, and within budget? Check the live pricing and region pages. This guide doesn't cover quotas, regional availability or detailed pricing.

---

**Exit check**

- [ ] You have recorded every creation-time decision
- [ ] Your use case, agent type and model choice are written down
- [ ] Test questions exist, including ones to refuse

## Stage 2: Provision the resource and project

**Goal:** a project you can work in.

- A **Foundry resource** is the Azure container. **Projects** sit inside it and organize your work.
- You need an Azure subscription to build agents. Creating a resource needs a role such as Foundry Account Owner or Foundry Owner.
- Team members get the **Foundry User** role.
- Portal: [ai.azure.com](https://ai.azure.com).

### Creation options: plan before you select Create

These are the settings in the Azure portal's **Create a Foundry resource** screens. The portal changes, so check what you see.

**Note:** the portal screens offer a Speech and Language storage account, but the Microsoft Learn page says the portal can't set it and to use Bicep, ARM or Terraform. Confirm it was applied, because you can't add it later.

```mermaid
flowchart TD
    A{"Real or sensitive data,<br/>or production?"} -- No --> B["Default settings"]
    A -- Yes --> C{"Must you control where data<br/>is stored or how it travels?"}
    C -- No --> D["Defaults, plus tighter<br/>access and monitoring"]
    C -- Yes --> E["Custom settings,<br/>usually by template"]
```

| Choose | When it makes sense |
|---|---|
| **Default** | Learning, demos and proofs of concept. Quick, with less to run and pay for |
| **Custom** | Policy or regulation requires your own storage, keys or network |

**Plan these first**

| Setting | Can you change it later? |
|---|---|
| Agent network (custom VNet) | Not for hosted agents: set it at creation |
| Speech and Language storage | No |
| Agent data stores (Cosmos DB, Foundry IQ, Storage) | Not updated in place. You delete and recreate the setup, and data isn't moved |
| Customer-managed key | You can turn it on later, but not back off |
| Key Vault | Yes, but with manual rework |
| Region and resource name | Treat as fixed |

**Basics**

| Option | Default | What to decide |
|---|---|---|
| Subscription and resource group | None for the group | Who pays, and who manages it |
| Name | Blank | Follow your naming rules |
| Region | East US in this example | Model and feature availability, data residency |
| Application Insights | None | Connect it for traces, evaluations and cost tracking. Recommended beyond a quick try |
| Default project name | `proj` | Use a meaningful name. This project has more capabilities than later ones |

Read the **Content Review Policy** notice on this tab: flagged content may be reviewed by Microsoft. Check that this suits your data.

**Connections**

| Option | Default | Use your own when |
|---|---|---|
| Key Vault | Microsoft-managed vault | You must manage and audit your own secrets. One per resource, and deleting the vault breaks the resource |
| Agent service: Cosmos DB, Foundry IQ, Storage | Microsoft-managed | Conversations, files and search data must stay in your subscription |
| Agent service: model deployments | Deploy in this resource | You want to use deployments and quota in an existing Foundry or Azure OpenAI resource |
| Speech and Language storage | Stored on the Foundry resource | Their files and outputs must be in your storage |
| Agent hosting (preview), for hosted agents only | Foundry managed | Choose your AKS cluster if agents must run under your Kubernetes rules |

For your own agent data stores:

- Choose all three of Cosmos DB, Foundry IQ and Storage. Mixing isn't supported.
- Register the `Microsoft.App` resource provider on the subscription first.
- Cosmos DB must be NoSQL, with a throughput limit of at least 3000 RU/s.
- You need permission on each resource, and permission to assign roles.
- These become the default for the resource's projects. Templates can override them per project.

**Networking**

| Inbound access (who can reach Foundry) | Use it when |
|---|---|
| All networks (default) | Learning, or public access is acceptable |
| Selected networks | Only known networks or IP addresses should connect |
| Disabled | Access must be through private endpoints only |

| Outbound (where agents can reach) | Use it when |
|---|---|
| No outbound networking (default) | Agents don't need your private network |
| Custom VNet | Agents must reach private resources, or you must control data leaving |

The portal screen offers no managed virtual network option, although Stage 9 mentions that approach. It needs a different setup path, so check the docs.

A custom VNet needs a subnet delegated to `Microsoft.App/environments`, `/27` or larger, in the same region and subscription, and not shared with another Foundry resource.

**Identity and authentication**

| Option | Default | Guidance |
|---|---|---|
| Allow API key authentication | On | Fine for quick tests. Turn off in production to require Microsoft Entra ID |
| Managed identity: system assigned | Selected | Simplest. It's tied to this resource |
| Managed identity: user assigned | Off | You want to grant permissions before creation, or reuse one identity |

Give developers **Foundry User**. The portal suggests **Azure AI Project Manager** for people who also manage project settings.

**Encryption, tags and review**

| Option | Default | Use it when |
|---|---|---|
| Customer-managed key | Off (Microsoft-managed keys) | You must control the key. Needs a key vault in the same region with soft delete and purge protection |
| Tags | None | You track cost, owner or environment |
| Review + create | | Check every tab before you create |

**Three starting points**

| Setting | Learning | Team development | Regulated production |
|---|---|---|---|
| Application Insights | Optional | Connect | Connect |
| Data stores and Key Vault | Default | Default unless required | Your own, as required |
| Inbound | All networks | Selected networks | Disabled, with private endpoints |
| Outbound | None | As needed | Custom VNet |
| API keys | On | Off | Off |
| Encryption key | Microsoft | Microsoft | Yours, if required |

These profiles are suggestions, not Microsoft requirements. **Example:** the HR agent handles employee information, so agree its settings with your security team before creating anything.

**Two types of project**

| | Foundry project | Hub-based project |
|---|---|---|
| Built on | A Foundry resource | A hub |
| Portal | Foundry (new) | Foundry (classic) |
| Status | Where new investment goes | Older type, still accessible |
| Choose it when | Building agents or working with models (the usual choice) | You need a feature that Foundry projects don't have |

```mermaid
flowchart TD
    A{"Need models on managed compute,<br/>or your own ML training?"}
    A -- No --> B["Foundry project"]
    A -- Yes --> C["Hub-based project<br/>(classic portal)"]
```

Custom ML training (building your own model) is Azure Machine Learning work, reached through a hub-based project. A Foundry project covers **fine-tuning** of existing models.

**Prompt flow is deprecated.** It retires on **April 20, 2027** and isn't recommended for new work. Use Microsoft Agent Framework, and move existing flows before that date.

**Is a hub about compliance?** Not specifically. A hub passes its security settings, such as network access, customer-managed keys and policy, down to its projects. But the reason to pick a hub-based project is a missing feature. Projects on a Foundry resource also share network security and can use Azure Policy. Check your own compliance requirements against the live docs.

**Example:** create an `hr-helpdesk` Foundry project and give the HR tech team access.

**Choose how you work:**

| Surface | Good for |
|---|---|
| Foundry portal | Exploring and building prompt agents without code |
| SDKs (Python, C#, JavaScript, Java) | Building applications |
| Azure Developer CLI (`azd`) | Hosted agent projects from the command line |
| Visual Studio Code | Building and debugging in the editor |
| Coding agents and MCP | Driving Foundry from tools such as GitHub Copilot or Claude Code |

**Exit check**

- [ ] The resource and project exist, and settings match your decisions
- [ ] Developers have the Foundry User role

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

### Fine-tuning, not training from scratch

Fine-tuning adapts an existing model with your examples. Foundry's fine-tuning doesn't build a model from scratch.

| Option | How it works |
|---|---|
| Managed Training | You give data and settings, and Foundry runs the job |
| Programmed Training (preview) | You write the Python training loop, and Foundry runs it. Needs approval |

**Training methods (Managed Training)**

| Method | What you give it | Use it when |
|---|---|---|
| Supervised fine-tuning (SFT) | Prompts and the answers you want | You can show good examples |
| Direct preference optimization (DPO) | Preferred and rejected answers | It's easier to say which of two is better |
| Reinforcement fine-tuning (RFT) | Prompts and a grader that scores answers | You can score quality, often for reasoning tasks |

Not every model supports every method.

**Where does LoRA fit?**

Foundry supports **LoRA (low-rank adaptation)**, but you won't find it in the **Customization method** list. That list is SFT, DPO and reinforcement: *how the model learns*. LoRA is about *which weights change*: a small set of added weights, called an **adapter**, while the base model's original weights stay as they are.

| Where you meet LoRA | What happens |
|---|---|
| Programmed Training (preview) | Your training loop updates a LoRA adapter |
| Managed compute deployment (preview) | You serve a base model with one or more adapters |

- An adapter only works with a compatible base model.
- Only adapters fine-tuned in Foundry can be deployed this way, and they must be registered in the project.
- One base deployment supports up to 8 adapter deployments.
- Adapter serving is in preview, so it isn't recommended for production.
- Managed compute has no built-in content filtering. Add your own safety checks.

See [LoRA adapter deployment](https://learn.microsoft.com/en-us/azure/foundry/how-to/deploy-lora-managed-compute) and [Programmed Training concepts](https://learn.microsoft.com/en-us/azure/foundry/fine-tuning/interactive-post-training/concepts).

**Example datasets (HR agent)**

The files are JSONL: one example per line. The HR facts below are made up.

**SFT:** a prompt and the answer you want.

```json
{"messages": [{"role": "system", "content": "You are an HR helpdesk assistant."}, {"role": "user", "content": "How many days of annual leave do I get?"}, {"role": "assistant", "content": "Full-time employees get 20 days of annual leave a year."}]}
```

**DPO:** one prompt, a preferred answer and a rejected answer.

```json
{"input": {"messages": [{"role": "system", "content": "You are an HR helpdesk assistant."}, {"role": "user", "content": "Can I carry over unused leave?"}]}, "preferred_output": [{"role": "assistant", "content": "Yes, up to 5 days. Use them by 31 March."}], "non_preferred_output": [{"role": "assistant", "content": "Probably. Ask around your team."}]}
```

**RFT:** a prompt that ends with the user's message, plus the fields the grader needs. There is no assistant answer.

```json
{"messages": [{"role": "user", "content": "An employee has 20 days of leave and has used 12. How many are left? Reply with the number only."}], "reference_answer": "8"}
```

The grader is set up separately. This one scores 1 for an exact match and 0 otherwise:

```json
{"name": "leave_answer_grader", "type": "string_check", "input": "{{item.reference_answer}}", "reference": "{{sample.output_text}}", "operation": "eq"}
```

- Each block shows one example. A real dataset needs many, so check your model's minimum.
- Keep training and validation examples in separate files.
- Remove real employee data unless you're allowed to use it.

**Training job settings (Train a model screen)**

The fields shown depend on the method and model, and so do the allowed ranges. **Start with the defaults**, compare validation results, then change one setting at a time.

| Common setting | What it controls | When to change it |
|---|---|---|
| Display name | The name of your job or model | Always use a meaningful name, such as `hr-leave-sft-v1` |
| Seed | Randomness in training | Set it to make runs easier to compare |
| Batch size | Examples processed per training step | Larger means fewer, steadier updates |
| Number of epochs | Full passes through the data | More if underfitting, fewer if overfitting |
| Learning rate multiplier | How big each weight update is | Lower it if the model overfits |

| Method-specific setting | What it controls |
|---|---|
| Beta (DPO) | How closely the model stays to its starting behavior. Higher is more conservative |
| Samples for evaluation (reinforcement) | How many outputs are generated and graded for each validation item |
| Evaluation interval (reinforcement) | How often, in training steps, validation runs |
| Reasoning format | The form of the model's reasoning, for example unstructured text |
| Tools | Tools the model can call during training |
| Max. episode steps | A limit on the steps in one training attempt, such as repeated tool calls |

**Automatically deploy after training** (shown for some jobs)

| Deployment type | Use it for |
|---|---|
| Developer | Cheap testing. Lasts 24 hours, can be interrupted and has no SLA |
| Global Standard | Ongoing use, if processing data outside your region is acceptable |

Leave it off if you want to check results before anything is deployed. Deployments can cost money, so delete ones you don't use.

**Graders (reinforcement only)**

| Grader in the portal | How it scores | Use it when |
|---|---|---|
| String check | Exact, negated or substring match | There is one right answer, like a number or label |
| Text similarity | BLEU, ROUGE, METEOR or fuzzy match | Wording can differ a little from a reference |
| Score model | A judge model gives a score in your range | Quality needs judgement, like tone or completeness |
| Python | Your function, run in a sandbox | You can check the answer with rules or calculation |
| Custom | Your grader definition in JSON | You need to combine graders or go beyond the forms |

```mermaid
flowchart TD
    A{"One exact right answer?"} -- Yes --> B["String check"]
    A -- No --> C{"Can code check it?"}
    C -- Yes --> D["Python"]
    C -- No --> E{"Close to a reference text?"}
    E -- Yes --> F["Text similarity"]
    E -- No --> G["Score model"]
```

Try better instructions and knowledge (Foundry IQ) first. Fine-tune when those aren't enough.

### LLM, SLM or decision model?

| Type | What it does | Use it when |
|---|---|---|
| LLM (large language model) | Generates text, reasons, explains | The task is open-ended or complex |
| SLM (small language model) | Same kind of work, smaller and usually cheaper and faster | The task is narrow, or must run on a device |
| Decision model ("System One") | Picks from options you define, with a confidence score. No prose | You make the same kind of choice many times |

```mermaid
flowchart TD
    A{"Are the possible answers<br/>a fixed list?"} -- Yes --> B["Decision model"]
    A -- No --> C{"Narrow, simple task or<br/>on-device?"}
    C -- Yes --> D["SLM"]
    C -- No --> E["LLM"]
```

**Decision models: Jev and Microsoft-Decision**

- **Jev** is from TypeSafe AI, which calls it a "System One" model, after fast, intuitive thinking. It returns a **choice**, a **score** or a yes/no probability, through TypeSafe's hosted API.
- **Microsoft-Decision-1.1** is Microsoft's decision model, generally available in Foundry. It offers **Choice** (pick one option) and **Noul** (probability of "yes").
- Good for routing, classification, prioritizing, verifying and picking the next tool.
- Keep the LLM for writing and explaining. Keep arithmetic and exact rules in code.
- Test on your own data and set your own confidence thresholds.

**Example:** a decision model routes each HR question to "leave", "payroll" or "send to a person". The LLM writes the answer.

### Language and Speech, or an LLM?

| Need | Consider |
|---|---|
| Repeatable text tasks, such as finding personal data or detecting language | Azure Language |
| Speech to text, text to speech, speech translation | Azure Speech |
| A real-time spoken conversation with an agent | Voice Live, or a voice-based prompt agent |
| Open-ended writing or reasoning | An LLM |

These can work together: Speech handles the audio and an LLM handles the thinking.

### Chat Completions API or Responses API?

| | Chat Completions | Responses |
|---|---|---|
| Conversation history | You send it each time | Can be kept by the service (30 days by default) |
| Built-in tools and MCP | Function calling, but not the built-in MCP tool | Yes |
| Long background tasks | No | Yes |
| Use it when | You have existing code or need a simple exchange | Starting something new, especially agents |

If you must not store data, the Responses API can run with `store=false`.

**Example:** the HR agent will use Foundry IQ, so deploy the model directly in the project.

**Exit check**

- [ ] The model supports the features you need
- [ ] You know the deployment type and where data is processed

## Stage 4: Build an agent

**Goal:** a working agent.

| | Prompt agent | Hosted agent |
|---|---|---|
| You supply | Instructions, model and tools (configuration) | Your code, for example Microsoft Agent Framework, LangChain, LangGraph or Semantic Kernel |
| Foundry runs | The agent loop | Your code, on managed compute or your AKS cluster |
| Best for | Fast delivery, standard patterns | Custom logic and orchestration |

- You can start with a prompt agent and move to code later.
- If you only need to send a prompt and get a reply, a model call is enough.

**Example:** start with a prompt agent: "Answer HR policy questions. Say so when you don't know."

**Exit check**

- [ ] The agent follows its instructions on basic prompts

## Stage 5: Add knowledge and tools

**Goal:** answers grounded in your data, and the ability to act.

**Foundry IQ (knowledge, the retrieval layer)**

- Builds reusable knowledge bases from sources such as SharePoint, Blob Storage, OneLake, the web and MCP servers.
- **Agentic retrieval** plans the queries, searches and iterates.
- Respects user permissions, including document-level access.
- Requires an **Azure AI Search** resource.

**Tools (actions)**

- A **Foundry Toolbox** is the recommended way to add tools to an agent.
- Connect business systems through Azure Logic Apps, your own APIs or MCP.
- **Memory** (preview) lets an agent keep information for later.

**When to use Foundry IQ**

Use it when answers must come from your organization's knowledge, especially when several agents share it. For a few files in one agent, the simpler File search tool may be enough.

**Which tool?**

| Tool type | Use it when |
|---|---|
| Built-in (web search, file search, code interpreter) | The platform already does the job |
| Function calling (custom) | Your own application must run the action |
| OpenAPI (custom) | You already have a REST API with an OpenAPI description |
| MCP | You want one tool server that many agents can reuse |
| Agent-to-agent (A2A) | Another agent should do part of the work |

```mermaid
flowchart TD
    A{"Does a built-in tool do it?"} -- Yes --> B["Built-in tool"]
    A -- No --> C{"Must your app run it?"}
    C -- Yes --> D["Function calling"]
    C -- No --> E{"Shared by many agents,<br/>with an MCP server?"}
    E -- Yes --> F["MCP"]
    E -- No --> G["OpenAPI"]
```

A **Toolbox** shares tools and credentials across agents. Function calling can't go in a Toolbox.

**Example:** connect the HR policy library through Foundry IQ, so employees only get answers from documents they may read.

**Exit check**

- [ ] Retrieval respects user permissions
- [ ] Each tool has been called successfully

## Stage 6: Test and evaluate

**Goal:** evidence that the agent is good enough.

- Try prompts in the playground.
- Run **evaluations** for qualities such as relevance, groundedness, coherence and safety.
- Read **traces** to see what the agent did at each step.

**Types of evaluation, in order**

| When | Type | Question it answers |
|---|---|---|
| Choosing a model | Model benchmarks | Which model suits the task? |
| Before release | Evaluation on your test data | Is it good and safe enough? |
| Before release | AI red teaming | Can it be attacked or misused? |
| Live | Continuous evaluation on sampled traffic | Is quality holding up? |
| Live | Scheduled evaluation on a test set | Has it drifted? |
| Live | Scheduled red teaming and alerts | Are there new risks? |

| Evaluator group | Examples |
|---|---|
| General quality | Coherence, fluency |
| Grounded answers | Groundedness, relevance |
| Safety | Hate, violence, protected material |
| Agent behavior | Tool call accuracy, task completion |
| Custom | Your own HR rules |

**Example:** run the 20 HR questions from Stage 1.

**Exit check**

- [ ] Quality and safety results meet the bar you set
- [ ] Traces show the expected tool calls

## Stage 7: Deploy and share

**Goal:** people can use it.

- Hosted agents get a managed endpoint, scaling and identity.
- Deploy them from source code or a container image. Own AKS supports container images only.
- Agents can be published to Microsoft Teams and Microsoft 365 Copilot.

**Example:** publish the HR agent to Teams.

**Exit check**

- [ ] Intended users can reach the agent, and others can't

## Stage 8: Monitor and govern

**Goal:** keep it safe, reliable and affordable.

- Monitor with dashboards (some in preview) and Azure Monitor.
- Control access with Microsoft Entra ID and role-based access.
- Apply content filters, network isolation and Azure Policy.
- Don't assume every model or API has content filtering on. Check yours.
- Pricing is consumption-based, and each service is billed its own way.

**Foundry governance in four areas**

| Area | Controls |
|---|---|
| Agent identity | Who the agent is, and acting on a user's behalf |
| Agent access | Which models, agents, tools and network destinations are allowed |
| Cost | Consumption, quotas and cost controls (preview) |
| Safety | Guardrails on inputs, outputs and interactions |

The **Manage** area of the portal shows fleet, cost, operations, compliance, quota and gateways. AI Gateway, Agent 365, Microsoft Purview and Microsoft Defender add more when you need them.

**Example:** review failed questions weekly, update instructions or documents, then evaluate again.

**Exit check**

- [ ] Monitoring, alerts and an owner are in place

## Stage 9: Roll out across your organization

**Goal:** grow from one agent to many safely.

```mermaid
flowchart LR
    A["Explore<br/>shared setup is fine"] --> B["Dev and test<br/>shared or isolated"]
    B --> C["Production<br/>isolated by default"]
```

| Decide | Simple guidance |
|---|---|
| Layout | Shared resource with a project per use case, or a separate resource per production workload |
| People | Define admin, project manager and user roles, using Entra ID groups |
| Network | A managed virtual network is simpler. Bring your own for custom routing |
| Cost | Set budgets and alerts, and plan model quota for peak load |
| Operations | Central trace logging, clear owners, and a rollback and incident plan |

Owner or Contributor alone may not be enough to use an agent. People can also need a data access role such as Foundry User.

**Example:** HR explores in a shared resource, then gets its own resource for production.

---

**Exit check**

- [ ] Layout, roles, network, budget and incident plan are agreed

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

<details><summary>6. When would you use a decision model instead of an LLM?</summary>
When the answer is one of a fixed set of options and you make that choice often.
</details>

<details><summary>7. When must you use function calling instead of a Toolbox tool?</summary>
When your own application has to run the action.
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
- [Types of projects](https://learn.microsoft.com/en-us/azure/foundry-classic/what-is-foundry#types-of-projects) (November 15, 2026)
- [Hubs and hub-based projects](https://learn.microsoft.com/en-us/azure/foundry-classic/concepts/ai-resources) (December 24, 2026)
- [Migrate from hub-based projects](https://learn.microsoft.com/en-us/azure/foundry-classic/how-to/migrate-project?view=foundry-classic) (December 9, 2026)
- [Connected models](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/connected-models) (November 22, 2026)
- [Create a project](https://learn.microsoft.com/en-us/azure/foundry/how-to/create-projects) (December 7, 2026)
- [Own storage for Speech and Language](https://learn.microsoft.com/en-us/azure/foundry/how-to/bring-your-own-azure-storage-speech-language-services) (December 15, 2026)
- [Hosted agent on own AKS](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agent-own-aks) and [its limitations](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agent-own-aks-feature-availability) (December 4, 2026)

- [Foundry governance](https://learn.microsoft.com/en-us/azure/foundry/control-plane/overview) (November 27, 2026)
- [Rollout across your organization](https://learn.microsoft.com/en-us/azure/foundry/concepts/planning) (November 27, 2026)
- [Responses API](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/responses) (December 22, 2026)
- [Toolbox](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/tool-catalog) (December 10, 2026)
- [Observability and evaluation](https://learn.microsoft.com/en-us/azure/foundry/concepts/observability) (December 8, 2026)
- [Microsoft-Decision-1.1](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/introducing-microsoft-decision-1-1-build-faster-more-efficient-ai-applications-w/4573877)
- [What is Jev?](https://www.rezolve.ai/blog/what-is-jev-typesafe-ai-s-decision-model) (a vendor blog, not Microsoft)
- [Using Jev with agents in Foundry](https://techcommunity.microsoft.com/blog/azuredevcommunityblog/using-jev-with-agents-in-microsoft-foundry-for-model-evaluation/4559851) (only its summary could be read)

The "why an agent", SLM, Language and Speech guidance, and the Chat Completions comparison, are partly general knowledge rather than from these pages.

- [Supervised fine-tuning data format](https://learn.microsoft.com/en-us/azure/ai-services/openai/how-to/fine-tuning?amp=&pivots=programming-language-python&tabs=turbo)
- [DPO data format](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/fine-tuning-direct-preference-optimization) (December 16, 2026)
- [RFT data format and graders](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/reinforcement-fine-tuning) (November 23, 2026)
- Azure portal **Create a Foundry resource** screens (captured December 2026)
- [Capability hosts](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/capability-hosts?view=foundry-classic) (December 8, 2026)
- [Agent environment setup](https://learn.microsoft.com/en-us/azure/foundry/agents/environment-setup) (November 20, 2026)
- [Agent private networking](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/virtual-networks) (December 22, 2026)
- [Key Vault connection](https://learn.microsoft.com/en-us/azure/foundry/how-to/set-up-key-vault-connection) (December 17, 2026)
- [Customer-managed keys](https://learn.microsoft.com/en-us/azure/foundry/concepts/encryption-keys-portal) (December 8, 2026)
- [Prompt flow retirement](https://learn.microsoft.com/en-us/azure/foundry-classic/concepts/prompt-flow) (November 15, 2026)
- [Training in Foundry](https://learn.microsoft.com/en-us/azure/foundry/fine-tuning/overview) (December 12, 2026)

The hands-on links come from those pages. I haven't tested the quickstarts.
