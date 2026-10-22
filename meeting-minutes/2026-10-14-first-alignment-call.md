# AI Testbed: First Alignment Call

| | |
|---|---|
| **Date** | Wednesday, October 14, 2026, 13:15 to 14:00 CEST |
| **Format** | Microsoft Teams (recorded) |
| **Chair and minutes** | Anil Turkmayali, International Data Spaces Association (IDSA) |
| **Participants** | **SQS:** Begoña Laibarra, Javier Bores Cerezal, Josu Fernández Pereda<br>**GATE Institute:** Sylvia Ilieva, Petar Tomov, Simeon Manolov (left early)<br>**Cofinity-X:** Niklas Midolo<br>**T-Systems:** Aleksandar Kelecevic<br>**IDSA:** Anil Turkmayali |
| **Apologies** | Sascha Elser (T-Systems), Christoph Mertens (IDSA) |

## Summary

- All organizations confirmed their interest and support for a joint AI testbed under the IDSA Task Force on Data Spaces and AI.
- The discussion converged on three focus areas: AI agents acting for a Participant, data space native agent interfaces and AI training on data that cannot leave its owner (federated learning). Security of agents and certification evidence were raised as cross-cutting topics.
- Agreed working mode: keep this group as the core team for now, meet every two weeks, document on GitHub and start with a shared mission statement.

## Agenda

1. Round of introductions
2. What we mean by an AI testbed
3. What each organization has in mind
4. Next steps and working mode

## 1. Introductions

| Organization | Focus and what it brings |
|---|---|
| **SQS** (Spain) | Certification body for data spaces and evaluation laboratory for International Data Spaces (IDS) certification. Javier Bores Cerezal is IDSA certification co-chair. Runs its own platform for deploying data spaces with Connectors in the cloud and on premises. |
| **GATE Institute** (Bulgaria) | Operates data space testbeds based on Eclipse Dataspace Components (EDC) in several EU projects (mobility, health, energy and DataPACT). In the Data Twin project, it develops an agent-based system for integrating data sets into a data space with automatic, ontology-based metadata. Authorized data space training provider. |
| **Cofinity-X** (Germany) | Operating company of the Catena-X data space. Exploring how data space technology can serve AI use cases in automotive and other industrial sectors. |
| **T-Systems** (Germany) | Active in data spaces since the early IDS work, in Catena-X and in the health and public sectors. Background in IDS certification and in helping organizations adopt data spaces. |
| **IDSA** | Coordinates the Task Force on Data Spaces and AI, which published its position paper in July 2026. The AI testbed is one of the outcomes named in that paper. |

## 2. Discussion

**What an AI testbed should cover (SQS)**
- What has to change in identities, policies, contracts and traceability so that an AI agent can use a data space reliably, including policies that apply to the agent and not only at Connector level.
- How to make this interoperable across different data spaces (federation).
- How to provide evidence that security and policy requirements are met in a reference architecture, from a certification point of view.

**Training and models (Cofinity-X)**
- Interest in how EDC can support training and fine-tuning of models and which usage policies apply.
- Focus on smaller, industry-specific and European open-source models fine-tuned on sector data, not on large frontier models.
- Federated learning is key: industry will not release full data sets, so training should run on defined parts of the data.

**Three separate pillars (T-Systems)**
1. **Agent acting for a Participant.** The company remains the accountable Participant. Whether a person or an agent pressed the button is company internal, but end-to-end accountability may need to tell the two apart. Providers already work on this in their products.
2. **Data space native agents.** Standard interaction points for agents, such as finding members, onboarding, discovering data, describing policies and explaining the governance framework (for example a Model Context Protocol (MCP) server for a whole data space). Seen as a good candidate for IDSA standardization.
3. **Use case specific AI.** For example federated learning and compute-to-data where data may not move at all, as with patient records across federal states. Currently solved one use case at a time.

**AI as a service and federated training (GATE)**
- GATE works on exposing an AI system as a service inside a data space that Participants can choose to use.
- Sending the model to the data (federated training) is seen as the hardest part to solve in a generic way.

**Security (Cofinity-X)**
- Agents operating on shared data space infrastructure raise IT security risks such as prompt injection and agents acting outside their limits.
- Strong interest in an IDSA concept for integrating agents in a safe and compliant way. IDSA noted that the position paper identifies the same gap at the agentic layer.

## 3. Resources and funding

| Organization | Position |
|---|---|
| GATE Institute | Can invest effort over the next year through the Data Twin project. |
| Cofinity-X | Strategic and conceptual work is possible with own resources. Detailed technical integration would need co-funding. |
| SQS | Has funding through ongoing research projects for about the next two years. Needs a common roadmap with milestones to commit its technical team. |
| T-Systems | Ready to start conceptual work now. Development needs a good roadmap and should lead to something usable with customers within months, not only a paper. |

IDSA shared the Eureka Globalstars call with Japan (deadline January 20, 2027). Fit is limited (Bulgaria is not eligible and budgets are modest), but it could fund one step of the roadmap together with Japanese partners.

## 4. Agreements

- Keep the current group as the core team. Widen it later, internationally starting with Japan.
- Meet every two weeks.
- Use GitHub for documentation.
- Start with a shared mission statement and first outcome, then move to use cases and specifications.

## 5. Action items

| # | Action | Owner | Due | Status |
|---|---|---|---|---|
| 1 | Set up the GitHub repository and share access | Anil (IDSA) | October 2026 | Repository set up; access pending GitHub usernames |
| 2 | Share key discussion points and a draft mission statement | Anil (IDSA) | October 2026 | Draft in [`docs/mission-statement.md`](../docs/mission-statement.md) |
| 3 | Draft a preliminary roadmap | Anil (IDSA) | October 2026 | Draft in [`docs/roadmap.md`](../docs/roadmap.md) |
| 4 | Schedule the biweekly meetings | Anil (IDSA) | October 2026 | Open |
| 5 | Send GitHub usernames for repository access | All | October 28, 2026 | Open |
| 6 | Review the mission statement and roadmap drafts and propose use cases | All | Next meeting | Open |

## Next meeting

Wednesday, November 4, 2026, 13:15 to 14:00 CET (proposed), then every two weeks.
