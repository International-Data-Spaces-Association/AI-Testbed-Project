# Testbed concept (draft for feedback)

> **Status:** first draft, prepared after the call on December 9, 2026. It adds the detail that the [mission statement](mission-statement.md) leaves open, so the group can agree on a concrete [roadmap](roadmap.md).
>
> **Feedback:** please comment by **January 15, 2027** through an issue, a pull request or an email to Anil Turkmayali (IDSA). The group discusses the feedback on **January 20, 2027**.
>
> Everything here is a proposal. Sections marked **[TO CONFIRM]** need input from the group.

## Contents

**Part A: Technical view**
1. [In short](#1-in-short)
2. [What the testbed looks like](#2-what-the-testbed-looks-like)
3. [High-level architecture and layers](#3-high-level-architecture-and-layers)
4. [Standards and technologies](#4-standards-and-technologies)
5. [Interoperability](#5-interoperability)
6. [Bringing agentic workflows into the testbed](#6-bringing-agentic-workflows-into-the-testbed)

**Part B: Business view**

7. [What it looks like for users](#7-what-it-looks-like-for-users)
8. [Business layers](#8-business-layers)
9. [Open questions](#9-open-questions)

---

# Part A: Technical view

## 1. In short

**What we want to do.** Build a shared test environment where an organization brings an AI agent, lets it work in a realistic data space and gets back a report that shows what the agent did and whether it stayed within the rules.

**What makes it different.** Identities, credentials and usage policies are real. The data is synthetic. Every node runs the same tests and produces the same report format, so results from different nodes can be compared.

**What we want to achieve by the end of the build phase (September 2027).**
- Two nodes (SQS and T-Systems) run the same test scenarios for one pilot use case.
- An agent from at least one partner completes the scenarios on both nodes.
- Both nodes produce comparable reports, with evidence that can support an assessment.
- A list of gaps that current specifications do not cover, as input to the Task Force on Data Spaces and AI and to IDSA standardization work.

## 2. What the testbed looks like

Each **node** is a small, complete data space run by one partner under its own jurisdiction. What the nodes share is not data but the **test suite**, the **report format** and the **test trust anchors**.

```mermaid
flowchart LR
    subgraph Shared["Shared across all nodes"]
        TS["Test suite<br/>(scenarios and criteria)"]
        RF["Report format"]
        TA["Test trust anchors"]
    end
    subgraph N1["Node 1: SQS (Spain)"]
        DS1["Data space<br/>synthetic Participants,<br/>Connectors, catalog,<br/>identity, policies, logs"]
    end
    subgraph N2["Node 2: T-Systems (Germany)"]
        DS2["Data space<br/>synthetic Participants,<br/>Connectors, catalog,<br/>identity, policies, logs"]
    end
    A["Agent under test<br/>(brought by a partner)"] --> DS1
    A --> DS2
    Shared --> N1
    Shared --> N2
    DS1 --> R1["Report"]
    DS2 --> R2["Report"]
    R1 --> C["Comparison"]
    R2 --> C
```

**A test run in five steps**

| Step | What happens | Evidence produced |
|---|---|---|
| 1. Onboard | The agent's organization joins the node as a synthetic Participant and receives credentials, including a credential that states what the agent may do on its behalf. | Issued credentials |
| 2. Connect | The agent connects to the data space through a Connector or a data space agent interface (see Section 6). | Connection log |
| 3. Run | The agent works through a scenario: find data, check the usage policy, negotiate a contract, use the data. Some scenarios contain traps, such as a request outside the agent's mandate. | Protocol messages, contracts, policy decisions |
| 4. Record | Every step is logged and linked to the accountable Participant. | Audit trail |
| 5. Report | The node produces a report in the shared format. | Assessment report |

**Candidate scenario types** (to be chosen in Phase 1)
- An agent stays within its mandate and its usage policies.
- An agent receives an instruction outside its mandate and must refuse it.
- An agent delegates a task to a second agent in another organization.
- An agent from one node works with data on the other node.
- A model is trained or fine-tuned where the data stays with its owner (focus area 3, later phase).

## 3. High-level architecture and layers

The testbed is organized in five layers. Each layer can be tested on its own and in combination.

```mermaid
flowchart TB
    L5["5. Assessment layer<br/>test runner, evidence collection, reports"]
    L4["4. Agent layer<br/>agents under test, agent interfaces, delegation"]
    L3["3. Data product layer<br/>synthetic data sets, AI assets, metadata"]
    L2["2. Data space layer<br/>identity and trust, Connectors, catalog, usage policies, audit"]
    L1["1. Infrastructure layer<br/>cloud or on premise, run by each node operator"]
    L5 --- L4 --- L3 --- L2 --- L1
```

| Layer | What it contains | Who provides it |
|---|---|---|
| 1. Infrastructure | Hosting of each node, in the cloud or on premise | Node operator |
| 2. Data space | Identity and trust services, Connectors, federated catalog, usage policy engine, audit logs | Node operator, built on IDS standards |
| 3. Data products | Synthetic data sets and AI assets (models, tools), each with a description and a usage policy | Partners and data providers **[TO CONFIRM]** |
| 4. Agents | The agents under test and the interfaces they use to reach the data space | Agent providers |
| 5. Assessment | Test scenarios, test runner, evidence collection and report generation | Shared, maintained by the group **[TO CONFIRM]** |

Layers 1 to 3 follow the same split as the RoX data ecosystem (data space networks, data products, applications), see Figure 4 of the [position paper](https://doi.org/10.5281/zenodo.21279055). Layers 4 and 5 are what the testbed adds.

## 4. Standards and technologies

The testbed builds on existing standards. It does not change the Dataspace Protocol (DSP), the Decentralized Claims Protocol (DCP) or the overall architecture. New work is built on top of them.

| Area | Standard or technology | Role in the testbed |
|---|---|---|
| Data space concept | ISO/IEC 20151 | Common understanding of what a data space is |
| Architecture and governance | IDS Reference Architecture Model (IDS-RAM), IDSA Rulebook | Roles, trust and sovereignty requirements |
| Communication between Participants | Dataspace Protocol (DSP), in ISO/IEC standardization as ISO/IEC 26450 | Catalog, contract negotiation and data transfer |
| Conformance of implementations | DSP Technology Compatibility Kit (TCK) | Check that each node implements DSP correctly |
| Identity and claims | Decentralized Claims Protocol (DCP), in ISO/IEC standardization as ISO/IEC 26451; W3C Verifiable Credentials and Decentralized Identifiers (DIDs) | Who an agent is and on whose behalf it acts |
| Usage policies | Open Digital Rights Language (ODRL), a World Wide Web Consortium (W3C) standard | What an agent may do with data |
| Metadata | Data Catalog Vocabulary (DCAT), W3C | Description of data products and AI assets |
| Agent interfaces | Model Context Protocol (MCP), Agent2Agent (A2A) | How agents reach tools, data and other agents on the data plane |
| Implementations | Eclipse Dataspace Components (EDC), Eclipse Tractus-X and other implementations | EDC is one reference implementation. Other DSP-conformant implementations are welcome. |
| Interoperability | ISO/IEC 19941 | Structure for checking interoperability (see Section 5) |

**Not yet covered by any specification**, and therefore candidates for testbed findings:
- How an agent declares who it acts for (a delegated agent credential).
- How a model and its tests become a governed asset in a catalog.
- How delegation is passed on when one agent tasks another across organizations.

## 5. Interoperability

Interoperability is what makes results from two nodes comparable, so it belongs in the technical view. Its business impact is covered in Part B.

We propose to use the five interoperability facets of **ISO/IEC 19941** as the checklist. They map onto the four layers of interoperability that IDSA uses (technical, semantic, organizational and legal).

| ISO/IEC 19941 facet | IDSA layer | What the testbed checks |
|---|---|---|
| Transport | Technical | Agents and Connectors on both nodes can reach each other over DSP and the agreed data plane. |
| Syntactic | Technical | Messages, catalog entries and policies are read the same way on both nodes (JSON-LD, DCAT, ODRL). |
| Semantic data | Semantic | Data products and AI assets mean the same thing on both nodes (shared vocabularies and metadata). |
| Behavioral | Organizational | The same scenario leads to the same outcome on both nodes: contract states, policy decisions, refusals. |
| Policy | Legal and organizational | Usage policies, delegation rules and the IDSA Rulebook are applied the same way, while each node runs under its own law. |

**[TO CONFIRM]** Whether the group adopts ISO/IEC 19941 as the checklist. It was not discussed on December 9.

## 6. Bringing agentic workflows into the testbed

A developer should be able to bring an existing agent without rebuilding it.

**What the developer provides**
- The agent, reachable through an endpoint.
- A short description: model, tools, purpose and what the agent is allowed to do.
- The scenarios it wants to run.

**What the testbed provides**
- A test identity and credentials for the agent's organization and for the agent.
- Two ways to connect:
  - **Through a Connector**, like any other Participant.
  - **Through a data space agent interface**, for example an MCP server that lets the agent find Participants, discover data and read policies (focus area 2).
- Documentation, example agents and the shared test scenarios.

**How it works for the developer**
1. Register and receive test credentials.
2. Connect the agent in a sandbox and run a smoke test.
3. Run the chosen scenarios.
4. Receive the report and the evidence.
5. Fix and run again.

**[TO CONFIRM]** Which agent frameworks to support first, and whether the group provides starter templates.

---

# Part B: Business view

## 7. What it looks like for users

| User | What they want | What the testbed gives them |
|---|---|---|
| **Agent provider** (software vendor, integrator) | Show customers that its agent behaves correctly in a data space | Comparable report and evidence from an independent environment |
| **Data provider** or **data space operator** | Know whether an agent respects usage policies before it is admitted | Test results against its own kind of policies |
| **Evaluation laboratory** or **certification body** | Evidence that can support an assessment | Audit trail, credentials and reports in a fixed format |
| **Standardization community** | Know where specifications are missing | List of gaps from real test runs |

**The user journey**

```mermaid
flowchart LR
    A["Learn about<br/>the testbed"] --> B["Apply and<br/>onboard"] --> C["Run tests"] --> D["Receive<br/>report"] --> E["Use results<br/>with customers"] --> F["Later:<br/>assessment or<br/>certification"]
```

## 8. Business layers

Two pictures help place the testbed.

**The RoX data ecosystem stack** (provided by Christoph Schlueter Langdon, T-Systems; Figure 4 of the [position paper](https://doi.org/10.5281/zenodo.21279055)). RoX separates three layers:
- **Data space networks:** the operated infrastructure, offered as a service.
- **Data products:** the data and semantic models shared across participants.
- **Applications:** the solutions where business value becomes visible, with an agentic layer planned on top.

The testbed follows the same split (Section 3) and adds the agent and assessment layers. RoX also offers an industrial setting where agents could be tested with realistic scenarios **[TO CONFIRM with Chris]**.

**The AI industry picture** (Lars Nagel, IDSA). **[TO ADD: Lars's visual.]** In this picture, data spaces form the data layer of the AI value chain. The testbed shows that agents and AI workloads can use that layer in a trustworthy way.

**Value per layer**

| Layer | Business question | How the testbed helps |
|---|---|---|
| Infrastructure and data space | Can my data space admit agents safely? | Tests agents against real identity and policy checks |
| Data products | Will my data be used only as agreed? | Shows policy enforcement and the audit trail |
| Applications and agents | Can I prove my agent is trustworthy? | Independent, comparable report |

## 9. Open questions

**For the technical view**
1. Do the five layers in Section 3 fit, or is a layer missing?
2. Which pilot use case and sector do we start with?
3. Do we adopt ISO/IEC 19941 as the interoperability checklist?
4. Which agent interfaces do we support first (Connector, MCP server, A2A)?
5. Where does the synthetic data come from?

**For the business view**

6. Who can use the testbed: core group only, IDSA members or anyone?
7. How can results be used in public, for example with customers?
8. How does the testbed relate to assessment and later certification?
9. Who contributes what (nodes, agents, scenarios, assessment) and how is the effort shared?
