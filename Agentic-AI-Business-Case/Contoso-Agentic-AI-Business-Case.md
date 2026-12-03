# Enterprise Case Study: Contoso Global Manufacturing
## Agentic Enterprise 2030

> **Note:** Contoso Global Manufacturing is a fictional company. All figures, constraints and scenarios are for training purposes only.

**Level:** Advanced
**Role:** AI Solution Architect
**Related training:** [Architect AI solutions for business productivity (Microsoft Learn)](https://learn.microsoft.com/en-us/training/paths/architect-agentic-ai-business-solutions/)

---

## Contents
1. [Company Profile](#1-company-profile)
2. [Enterprise Knowledge Landscape](#2-enterprise-knowledge-landscape)
3. [Current Challenges](#3-current-challenges)
4. [Strategic Goal and Success Measures](#4-strategic-goal-and-success-measures)
5. [Current State and Constraints](#5-current-state-and-constraints)
6. [Stakeholder Priorities](#6-stakeholder-priorities)
7. [Decision Scenarios](#7-decision-scenarios)
8. [Risk, Compliance and Operations](#8-risk-compliance-and-operations)
9. [Your Task](#9-your-task)
10. [Deliverables](#10-deliverables)
11. [Evaluation Criteria](#11-evaluation-criteria)

---

## 1. Company Profile

Contoso Global Manufacturing is a $4B multinational manufacturer of industrial equipment with operations across North America, Europe and Asia. The company serves 25,000 active customers through direct sales teams, distributors and service partners, supported by:

- 8,000 employees
- 1,200 field technicians
- 3 regional contact centers
- Multiple ERP and CRM systems

---

## 2. Enterprise Knowledge Landscape

Over the last 30 years, Contoso has accumulated a vast amount of operational and technical knowledge:

| Asset | Volume |
|---|---|
| Service records | 2,500,000 |
| Engineering documents | 800,000 |
| Maintenance manuals | 250,000 |
| Warranty reports | 100,000 |
| Distributor-submitted repair documents | 50,000 |

These assets are distributed across:

- Dynamics 365 Sales
- Dynamics 365 Customer Service
- Dynamics 365 Field Service
- Dataverse
- SAP ERP
- Microsoft 365 and SharePoint
- Power Platform
- Engineering repositories
- PDF archives
- Legacy enterprise content management systems
- Historical email archives

---

## 3. Current Challenges

Executive leadership has announced an ambitious **Agentic Enterprise 2030** initiative to transform business operations using AI-powered agents.

### 3.1 Sales

Account executives spend much of their time on administration and research instead of customer engagement:

- Searching for customer and account information across multiple systems
- Preparing meeting briefs and opportunity summaries
- Drafting follow-up communications
- Updating CRM records and activities
- Producing pipeline and forecast reports

**Business impact:**

- Inconsistent pipeline visibility and forecasting accuracy
- Low CRM adoption and data quality issues
- Delayed opportunity progression and longer sales cycles
- Limited ability to proactively identify revenue risks and growth opportunities

### 3.2 Customer Service

Customers increasingly expect fast, personalized and consistent support. The current model suffers from:

- Long wait times and case resolution delays
- Customers having to repeat information
- Inconsistent responses across service channels
- Limited self-service capabilities

Representatives spend substantial effort:

- Searching knowledge repositories
- Reviewing customer history across multiple systems
- Manually routing and prioritizing cases
- Escalating requests to subject matter experts

**Business impact:** Declining customer satisfaction scores and increased service costs.

### 3.3 Field Service

Technicians maintain and repair thousands of industrial assets across a global customer base. Challenges include:

- Scheduling and dispatch inefficiencies
- Incomplete or inconsistent repair documentation
- Difficulty accessing technical knowledge in the field
- Delays obtaining expert assistance for complex issues
- Repeated troubleshooting caused by knowledge silos

**Business impact:** First-time fix rates below target, higher operational costs and lower customer satisfaction.

### 3.4 Executive Leadership

Leaders lack timely access to consistent, trusted business insights:

- Limited real-time visibility into operational performance
- Inconsistent reporting across regions and business units
- Forecasting inaccuracies caused by fragmented data
- Difficulty identifying emerging risks, trends and opportunities

**Business impact:** Decisions depend on manual data collection, spreadsheet consolidation and retrospective reporting.

---

## 4. Strategic Goal and Success Measures

Design a scalable, governed AI ecosystem that improves employee productivity, customer experience and operational efficiency, with measurable results within 24 months.

| Measure | Baseline | 24-month target |
|---|---|---|
| First-time fix rate | 68% | 82% |
| Average case resolution time | 4.2 days | 2 days |
| Seller time spent on administration | 60% | 35% |
| Forecast accuracy | 64% | 85% |
| Customer satisfaction (CSAT, out of 5) | 3.4 | 4.2 |
| Cases resolved through self-service | 8% | 30% |

---

## 5. Current State and Constraints

- **Budget:** $12M over three years, including licenses, consumption, implementation and change management.
- **Time to value:** Measurable business value is required within 6 months.
- **Licensing:** Microsoft 365 Copilot is licensed for 1,500 of 8,000 employees.
- **Applications:** Dynamics 365 Sales is close to standard. Dynamics 365 Field Service is heavily customized.
- **Skills:** IT has 15 Power Platform makers, 4 professional developers and no data scientists.
- **AI maturity:** Several departments have run disconnected pilots. None has reached production.
- **Data quality:** About 30% of maintenance manuals are scanned, duplicated or outdated.
- **Connectivity:** Many technicians work at sites with limited or no network access.

---

## 6. Stakeholder Priorities

| Stakeholder | Priority |
|---|---|
| Chief Sales Officer | Visible productivity gains this quarter |
| VP of Customer Service | Lower cost per case without hurting satisfaction |
| VP of Field Service | Higher first-time fix rate and offline support |
| CIO | Fewer platforms, reusable components and controlled agent growth |
| CISO and Legal | Data protection, traceability and regulatory compliance |
| CFO | Proven return before funding each new phase |

These priorities compete for the same budget and people. Your strategy must explain the trade-offs.

---

## 7. Decision Scenarios

For each scenario, decide whether an agent is needed at all. If it is, decide whether to **buy, extend or build**, and whether it requires a **single agent or multiple agents**.

1. **Seller productivity:** Sellers want meeting briefs and follow-up emails within one quarter.
2. **Case triage and self-service:** Customer Service wants automated triage and self-service in 9 languages.
3. **Field diagnosis:** Technicians need offline help diagnosing faults using photos, sensor readings and old manuals.
4. **Critical equipment failure:** One event requires case creation, a warranty check, parts availability from SAP, technician dispatch and customer updates.
5. **Distributor collaboration:** A distributor uses a non-Microsoft CRM with its own AI agent and needs to exchange repair status.
6. **Executive insights:** Leaders want to ask questions across regions that define the same KPIs differently.
7. **Warranty claims:** The company wants to speed up claim review while detecting inconsistent or suspicious submissions.
8. **Weekly pipeline reporting:** Sales managers want the same pipeline summary delivered every Monday.

---

## 8. Risk, Compliance and Operations

### Security and compliance
- EU customer data must remain in the EU.
- Distributors may access only their own records.
- Agents must respect each user's existing permissions.
- The company must assess its obligations under GDPR, the EU AI Act and other applicable regional regulations.

### Responsible AI
- Incorrect repair guidance could cause injury or equipment damage.
- Warranty approvals above $10,000 require human sign-off.
- Users must be able to see the sources behind technical recommendations.
- Customers must know when they are interacting with AI and be able to reach a person.

### Testing and quality
- Define accuracy, groundedness and safety thresholds before production release.
- Test high-risk, multilingual and adversarial situations.

### Application lifecycle management
- Changes must move through development, test and production environments with an audit trail.
- Releases must support rollback.
- External implementation partners may contribute but must not have unrestricted production access.

### Monitoring and ownership
- Every agent needs a named business owner and technical owner.
- Track quality, adoption, cost, latency and business outcomes.
- Define how underperforming agents are improved, paused or retired.

---

## 9. Your Task

As the **AI Solution Architect**, define and present an enterprise-wide **Agentic AI Transformation Strategy** for Contoso Global Manufacturing.

Your recommendation should:

- Identify and prioritize high-value business opportunities
- Select technology that matches the simplicity or complexity of each task
- Define the target agent architecture
- Maintain security, compliance and responsible AI practices
- Deliver measurable business outcomes
- Provide an implementation roadmap across sales, customer service, field service and executive operations

State any assumptions you make.

---

## 10. Deliverables

| # | Deliverable | What to include |
|---|---|---|
| 1 | Executive summary | Vision, key recommendations and expected value |
| 2 | Use case prioritization | Value against feasibility, with quick wins and strategic bets |
| 3 | Buy, extend or build analysis | A decision for each scenario, with rejected alternatives |
| 4 | Agent architecture | Single and multi-agent designs, orchestration and human handoffs |
| 5 | Data and integration design | Grounding, knowledge sources, connectors, APIs and agent interoperability |
| 6 | Security and responsible AI plan | Identity, access, data residency, risks and controls |
| 7 | Testing, monitoring and ALM plan | Quality thresholds, environments, releases and operations |
| 8 | ROI model | Costs, benefits, assumptions and payback period |
| 9 | Roadmap | Phases, dependencies, funding gates and adoption plan |

**Suggested format:** An architecture document or slide deck, at least one architecture diagram, and a 20-minute presentation to a mock executive board.

---

## 11. Evaluation Criteria

| Criterion | Weight |
|---|---|
| Business alignment and use case prioritization | 15% |
| Buy, extend or build justification | 20% |
| Agent architecture and orchestration | 20% |
| Data, integration and extensibility | 10% |
| Security, compliance and responsible AI | 15% |
| Testing, monitoring and ALM | 10% |
| ROI, roadmap and communication | 10% |
| **Total** | **100%** |

> **Tip:** Adding more agents does not earn more points. Show where a standard feature, report or workflow is the better choice, and explain why.
