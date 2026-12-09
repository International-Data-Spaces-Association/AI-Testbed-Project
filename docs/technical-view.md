# Testbed concept: technical view (draft for feedback)

> **Status:** first draft, prepared after the call on December 9, 2026. The [business view](business-view.md) is a separate document.
>
> **Purpose:** agree on what the testbed is and how it is built, so the technical teams can plan the next steps. The testbed is coordinated by the International Data Spaces Association (IDSA). This document adds detail to the [mission statement](mission-statement.md). It does not replace it.
>
> **Feedback:** by **January 15, 2027**, through an issue, a pull request or an email to Anil Turkmayali (IDSA). The group discusses the feedback on **January 20, 2027**. See [How to contribute](#10-how-to-contribute).

## Contents

1. [The testbed in short](#1-the-testbed-in-short)
2. [Design principles](#2-design-principles)
3. [What the testbed looks like](#3-what-the-testbed-looks-like)
4. [Architecture layers](#4-architecture-layers)
5. [Standards and technologies](#5-standards-and-technologies)
6. [Interoperability](#6-interoperability)
7. [Security](#7-security)
8. [Bringing agentic workflows into the testbed](#8-bringing-agentic-workflows-into-the-testbed)
9. [Open questions](#9-open-questions)
10. [How to contribute](#10-how-to-contribute)

## 1. The testbed in short

An organization brings an AI agent or an AI workload to the testbed. The agent works in a realistic data space with real identities, credentials and usage policies, but with synthetic data. Every step is recorded. At the end, the organization receives a report that shows what the agent did and whether it stayed within the rules.

The testbed checks the four properties named in the mission statement:

| Property | Question the testbed answers |
|---|---|
| Accountable identity | Can every action be traced to the Participant the agent acts for? |
| Agreed usage policies | Did the agent stay within the usage policies and its mandate? |
| Traceability | Is every action recorded in a way that can be checked later? |
| Interoperability | Does the result hold across independent implementations? |

**First outcome** (from the mission statement): two independent testbed nodes run the same test scenarios on synthetic data and produce comparable results.

## 2. Design principles

These principles come from the mission statement and the [background note](background.md).

- **Federate the test, not the data.** Each node runs locally under its own jurisdiction. What travels between nodes is the test suite and the report format.
- **Synthetic data first.** Identities, credentials and policies are real. The data is synthetic.
- **Build on what exists.** The testbed uses the International Data Spaces (IDS) standards and existing test tools. Where something is missing, the testbed documents the gap and feeds it into IDSA standardization work.
- **Same tests, same report.** Every node runs the same scenarios and reports in the same format, so results can be compared.
- **Practical results.** Outcomes should be usable by partners with their customers.

## 3. What the testbed looks like

A **node** is a complete, small data space run by one organization. Nodes do not share data. They share the test scenarios, the report format and a common setup for trusting each other's test credentials.

```mermaid
flowchart LR
    subgraph Shared["Shared by all nodes"]
        TS["Test scenarios<br/>and criteria"]
        RF["Report format"]
        TC["Trust setup for<br/>test credentials"]
    end
    subgraph NA["Testbed node A"]
        DSA["Data space<br/>synthetic Participants,<br/>Connectors, catalog,<br/>identity, usage policies, logs"]
    end
    subgraph NB["Testbed node B"]
        DSB["Data space<br/>synthetic Participants,<br/>Connectors, catalog,<br/>identity, usage policies, logs"]
    end
    AG["Agent under test"] --> DSA
    AG --> DSB
    Shared -.-> NA
    Shared -.-> NB
    DSA --> RA["Report A"]
    DSB --> RB["Report B"]
    RA --> CR["Comparable results"]
    RB --> CR
```

### A test run in five steps

| Step | What happens | Evidence |
|---|---|---|
| 1. Onboard | The organization behind the agent joins the node as a Participant. It receives test credentials, including a credential that states on whose behalf the agent acts and what it may do. | Issued credentials |
| 2. Connect | The agent connects to the data space (see [Section 8](#8-bringing-agentic-workflows-into-the-testbed)). | Connection records |
| 3. Run | The agent works through a scenario, for example: find data in the catalog, read the usage policy, negotiate a contract and use the data. | Protocol messages, contract agreements, policy decisions |
| 4. Record | Every action is logged and linked to the Participant the agent acts for. | Audit trail |
| 5. Report | The node produces a report in the shared format. | Report |

### Examples of test scenarios

The group chooses the first scenarios in Phase 1 of the [roadmap](roadmap.md). Examples:

- The agent stays within its mandate and the usage policies.
- The agent receives a request outside its mandate and declines it.
- The agent delegates a task to an agent of another Participant.
- The agent works with data spaces on two different nodes.
- A model is trained where the data stays with its owner (focus area 3).

## 4. Architecture layers

The testbed is described in five layers. The layers help each partner see where its contribution fits.

```mermaid
flowchart TB
    L5["5. Assessment<br/>test scenarios, test runs, evidence, reports"]
    L4["4. Agents<br/>agents under test, agent interfaces, delegation"]
    L3["3. Data products and AI assets<br/>synthetic data sets, models, descriptions, usage policies"]
    L2["2. Data space<br/>identity and trust, Connectors, catalog, usage policies, audit"]
    L1["1. Infrastructure<br/>hosting and compute for each node"]
    L5 --- L4 --- L3 --- L2 --- L1
```

| Layer | What it contains | Typical role |
|---|---|---|
| 1. Infrastructure | Hosting and compute, in the cloud or on premises | Node operator |
| 2. Data space | Identity and trust services, Connectors, federated catalog, usage policy enforcement, audit logs | Node operator |
| 3. Data products and AI assets | Synthetic data sets and AI assets such as models, each with a description and a usage policy | Data and model providers |
| 4. Agents | The agents under test and the interfaces they use to reach the data space | Agent providers |
| 5. Assessment | Test scenarios, test execution, evidence collection and reports | The group, shared across nodes |

### How the focus areas map to the layers

| Focus area (from the mission statement) | Main layers |
|---|---|
| 1. Agents acting for a Participant | 2 and 4: identity, delegation, usage policies, audit |
| 2. Data space native agent interfaces | 2 and 4: how agents reach catalogs, policies and governance information |
| 3. AI training on data that cannot leave its owner | 1 and 3: compute next to the data, data products and models |
| Cross-cutting: security, evidence, interoperability | 5, applied to all layers |

## 5. Standards and technologies

The testbed builds on the IDS standards and related open standards. The Dataspace Protocol (DSP), the Decentralized Claims Protocol (DCP) and the overall architecture stay as they are. Any new work builds on top of them.

| Area | Standard or technology | Role in the testbed |
|---|---|---|
| Architecture and governance | IDS Reference Architecture Model (IDS-RAM), IDSA Rulebook | Roles, trust and data sovereignty requirements |
| Data space concept | ISO/IEC 20151-1 | Shared understanding of what a data space is |
| Communication between Participants | Dataspace Protocol (DSP) | Catalog, contract negotiation and data transfer |
| Conformance testing | Eclipse Dataspace Technology Compatibility Kit (TCK) | Checks that each node implements DSP and DCP correctly |
| Identity and claims | Decentralized Claims Protocol (DCP), World Wide Web Consortium (W3C) Verifiable Credentials, Decentralized Identifiers (DIDs) | Who a Participant or agent is and on whose behalf it acts |
| Usage policies | Open Digital Rights Language (ODRL), W3C | What may be done with data |
| Metadata | Data Catalog Vocabulary (DCAT), W3C | How data products and AI assets are described |
| Agent interfaces | Model Context Protocol (MCP), Agent2Agent Protocol (A2A) | How agents reach tools, data and other agents |
| Implementations | DSP-conformant implementations, for example Eclipse Dataspace Components (EDC) | EDC is one reference implementation. Other conformant implementations are equally welcome. |
| Prior work | IDS Reference Testbed | Example of a shared test environment for IDS components |
| Interoperability | ISO/IEC 19941 | Checklist for interoperability (see [Section 6](#6-interoperability)) |

### Known gaps

The [Task Force position paper](https://doi.org/10.5281/zenodo.21279055) names three questions that no current specification answers. The testbed can produce evidence for each of them:

- How an agent declares on whose behalf it acts (delegated agent identity).
- How a model and its test results become a governed asset in a catalog.
- How delegation is passed on when one agent tasks another across organizations.

## 6. Interoperability

Interoperability is what makes the results of two nodes comparable, and it is one of the cross-cutting topics of the mission statement. As a checklist, we propose the five interoperability facets of ISO/IEC 19941. Together they cover the four interoperability layers used in IDSA work: technical, semantic, organizational and legal.

| ISO/IEC 19941 facet | Question the testbed asks |
|---|---|
| Transport | Can agents and Connectors on different nodes reach each other over DSP? |
| Syntactic | Are messages, catalog entries and policies understood in the same format on both nodes? |
| Semantic data | Do data products and AI assets mean the same thing on both nodes? |
| Behavioral | Does the same scenario lead to the same outcome on both nodes? |
| Policy | Are usage policies, delegation rules and the IDSA Rulebook applied the same way, while each node runs under its own legal framework? |

## 7. Security

Security of agents is a cross-cutting topic of the mission statement. The testbed tests how agents behave when something goes wrong, for example:

- Instructions hidden in data or tool output that try to make the agent act outside its mandate (prompt injection).
- Requests to use data beyond what the usage policy allows.
- Attempts to delegate more rights than the agent holds.
- Use of expired or revoked credentials.

In each case the expected behavior is defined in the scenario, and the report shows whether the agent and the data space acted as expected.

## 8. Bringing agentic workflows into the testbed

Developers should be able to bring an existing agent without rebuilding it.

**What the developer brings**
- The agent, reachable through an endpoint.
- A short description: the model, the tools, the purpose and what the agent may do.
- The scenarios to run.

**What the testbed provides**
- Test credentials for the organization and for the agent.
- Two ways to connect:
  - **Through a Connector**, like any other Participant.
  - **Through an agent interface of the data space**, for example an MCP server that lets the agent find Participants, discover data and read policies (focus area 2).
- Documentation and the shared test scenarios.

**The developer journey**
1. Register and receive test credentials.
2. Connect the agent and run a first simple check.
3. Run the chosen scenarios.
4. Receive the report and the evidence.
5. Improve the agent and run the scenarios again.

## 9. Open questions

The group answers these questions to move from this concept to the Phase 1 specification. Questions 1 to 3 repeat open questions from the mission statement.

1. Which focus area and which pilot use case do we start with?
2. What exactly counts as a comparable result between two nodes?
3. Where does the synthetic data come from?
4. Does the five-layer model in Section 4 cover everything, or is a layer missing?
5. Do we use the ISO/IEC 19941 facets as the interoperability checklist?
6. Which ways to connect agents do we support first: Connector, MCP server or both?
7. How do nodes trust each other's test credentials?
8. How do we make sure that evidence cannot be changed after a test run?
9. Which agent frameworks should the documentation cover first?

## 10. How to contribute

- **Comment:** open an issue and name the section, for example "Section 4: layer 3".
- **Propose text:** open a pull request that changes this file.
- **By email:** send your comments to Anil Turkmayali (IDSA): anil.turkmayali@internationaldataspaces.org.

Please send feedback by **January 15, 2027**. The group discusses it on **January 20, 2027**.
