A hands-on exercise in designing an enterprise agentic AI solution for **Contoso Global Manufacturing**. You will decide what to **buy, extend or build**, where **single or multiple agents** make sense, and where **no agent** is needed.

Related training: [Architect AI solutions for business productivity (Microsoft Learn)](https://learn.microsoft.com/en-us/training/paths/architect-agentic-ai-business-solutions/)
> [!CAUTION]
> **Note:** Contoso is fictional. Figures, scores, budgets and thresholds are for training only. Product features, licensing and availability change, so verify them in official documentation. Nothing here is legal advice.

---

## Who this is for

Solution architects, consultants and technical leads at an advanced level. Basic familiarity with Microsoft 365 Copilot, Copilot Studio, Dynamics 365, Power Platform and Microsoft Foundry will help.

## How to use these materials well

- **There is no single correct answer.** Clear reasoning matters more than matching the reference.
- **More agents do not earn more points.**
- **Question the scores.** The workbook ratings are starting estimates.
- **Check product status.** Do not depend on a preview feature without a fallback.
- **Use only fictional or approved data** if you build a prototype.

## For instructors

Because this repository is public, learners can open any file in it at any time. To prevent early access to the answers, share only this [business case](https://github.com/jeandjoseph/mct_demo/blob/main/Agentic-AI-Business-Case/Contoso-Agentic-AI-Business-Case.md), and keep the solution files in this separate private location until learners have presented their proposed solutions.

## Feedback

Found an outdated detail or have an alternative design? Open an issue or a pull request.

## What you will practice

- Prioritizing use cases by value, feasibility, data readiness and risk
- Justifying buy, extend, build or no-agent decisions
- Designing single and multi-agent solutions with human approval
- Planning knowledge retrieval (RAG), integration and hosting
- Protecting sensitive data and planning for responsible AI
- Planning testing, release management, monitoring, budget and roadmap

---

## Files in this repository

| File | What it is | When to open it |
|---|---|---|
| [Contoso-Agentic-AI-Business-Case.md](./Contoso-Agentic-AI-Business-Case.md) | The scenario, constraints and your assignment | **Start here** |
| [Agentic_AI_Use_Case_Prioritization_with_risk_assessment.xlsx](./Agentic_AI_Use_Case_Prioritization_with_risk_assessment.xlsx) | Worked prioritization, roadmap and risk workbook | After your first prioritization |
| [Contoso-Reference-Architecture.md](./Contoso-Reference-Architecture.md) | One possible solution, with diagrams | After you finish your design |
| [Contoso-Sensitive-Data-Safety.md](./Contoso-Sensitive-Data-Safety.md) | Deep dive on using sensitive data safely with AI | To stress-test your design |

> **Spoiler warning:** the workbook and the reference architecture contain recommended answers. Create your own design before opening them. The sensitive data guide also maps controls to the scenarios.

---

## Recommended learning path

```mermaid
%%{init: {"themeVariables": {"fontFamily": "arial"}}}%%
flowchart TD
    A["Step 1<br/>Read the<br/>case"]
    B["Step 2<br/>Draft your<br/>design"]
    C["Step 3<br/>Review the<br/>workbook"]
    D["Step 4<br/>Compare<br/>solutions"]
    E["Step 5<br/>Test data<br/>safety"]
    F["Step 6<br/>Revise and<br/>present"]

    A --> B --> C --> D --> E --> F
```

## Recommended learning path

```mermaid
flowchart TD
    A["&nbsp;&nbsp;1. Read the<br/>business case&nbsp;&nbsp;"]
    B["&nbsp;&nbsp;2. Draft your own<br/>priorities and<br/>architecture&nbsp;&nbsp;"]
    C["&nbsp;&nbsp;3. Compare priorities<br/>using the<br/>workbook&nbsp;&nbsp;"]
    D["&nbsp;&nbsp;4. Compare your<br/>design with the<br/>reference<br/>architecture&nbsp;&nbsp;"]
    E["&nbsp;&nbsp;5. Stress-test<br/>data safety&nbsp;&nbsp;"]
    F["&nbsp;&nbsp;6. Revise and<br/>present&nbsp;&nbsp;"]

    A --> B --> C --> D --> E --> F
```

| Step | What to do |
|---|---|
| 1 | Read the business case |
| 2 | Draft your own priorities and architecture |
| 3 | Compare your priorities using the workbook |
| 4 | Compare your design with the reference architecture |
| 5 | Stress-test data safety |
| 6 | Revise and present |

Suggested times below are a guide. Adjust them to your class.

### Step 1: Read the business case (30 to 45 minutes)

Open `Contoso-Agentic-AI-Business-Case.md` and note:

- Business challenges in sales, customer service, field service and leadership
- Success measures, constraints and stakeholder priorities
- The eight decision scenarios
- Risk, compliance and operations requirements
- Your deliverables and how they are scored

### Step 2: Draft your own design (3 to 4 hours)

Before looking at any answers:

1. Rank the use cases and explain your criteria.
2. For each scenario, choose buy, extend, build or no agent, and name an option you rejected.
3. Draw your architecture, including where people approve or take over.
4. List your assumptions, main risks, costs and roadmap.

### Step 3: Explore the workbook (45 to 60 minutes)

Download the Excel file to use its formulas. Suggested tab order:

| Order | Tab | What to look for |
|---|---|---|
| 1 | Guide | Meaning of each column and weight scenarios to try |
| 2 | Scoring | Weights and 1 to 5 scores for 14 use cases |
| 3 | Ranked View | The list re-sorted from your inputs |
| 4 | Scenario Coverage | How the eight scenarios map to decisions |
| 5 | Strategy | The pillars of the transformation strategy |
| 6 | Build Pattern | Low-code and pro-code choices |
| 7 | KPIs & Budget | Baselines, targets and an illustrative $12M split |
| 8 | MVP Pilots | Pilot scope, guardrails and go/no-go gates |
| 9 | Roadmap | Phases and exit criteria |
| 10 | Risks & Governance | Risks, mitigations and owners |
| 11 | Risk Assessment | Likelihood and impact before and after mitigation |

**Try this:** on the **Scoring** tab, change the weights in `B5:B8` or the scores in `C12:F25`. Keep the weights totaling 100%. Which use cases move, and would you change their wave? Waves are entered manually and do not update automatically.

### Step 4: Compare with the reference architecture (60 to 90 minutes)

Open `Contoso-Reference-Architecture.md`. GitHub displays its Mermaid diagrams directly.

| Focus | Sections |
|---|---|
| Decisions | 1 to 3: principles, decision flow, scenario choices |
| Platform and knowledge | 4 to 7: architecture, hosting, RAG, ontology |
| Scenario designs | 8 to 11: multi-agent, offline, warranty, distributor |
| Production readiness | 12 to 16: security, testing, roadmap, risks, sources |
| Optimization | 17: cost and latency levers |

For each difference from your design, ask: *Which assumption or trade-off explains it?*

### Step 5: Stress-test data safety (45 to 60 minutes)

Open `Contoso-Sensitive-Data-Safety.md`. It applies five capabilities to seven architecture layers:

1. Visibility
2. Classification
3. Residency, sovereignty and localization
4. Access control
5. Audit evidence

Trace one sensitive record through your design and find the weakest control. Then complete the learner exercise near the end of the file.

### Step 6: Revise and present (20-minute presentation)

Update your design and present it to a mock executive board. Be ready to answer:

- Why is this an agent, and not a rule, report or workflow?
- Why buy, extend or build?
- Where does a person stay in control?
- How is data protected?
- How will you prove value, and when would you stop?

---
