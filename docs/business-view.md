# Testbed concept: business view (draft for feedback)

> **Status:** first draft, prepared after the call on December 9, 2026. This document is the working space for the business perspective of the AI testbed coordinated by the International Data Spaces Association (IDSA). It builds on the [mission statement](mission-statement.md) and the [roadmap](roadmap.md). The [technical view](technical-view.md) is a separate document.
>
> **Feedback:** by **January 15, 2027**, through an issue, a pull request or an email to Anil Turkmayali (IDSA). The group discusses the feedback on **January 20, 2027**. See [How to contribute](#7-how-to-contribute).

## 1. Why the testbed matters

- AI agents are starting to search catalogs, request access, agree terms and use data on behalf of organizations.
- Before an organization lets an agent act for it, or admits someone else's agent, it needs evidence that the agent behaves correctly.
- Today each organization tests on its own, and the results are hard to compare or to show to customers and auditors.
- The testbed offers one shared, neutral way to produce that evidence, in line with the International Data Spaces (IDS) standards.

## 2. Who benefits

| Stakeholder | Their question | What the testbed offers |
|---|---|---|
| Organizations that build or deploy AI agents | Can we show how our agent behaves in defined data space scenarios? | A report and evidence from a shared, neutral environment |
| Data providers | Will an agent use our data only as agreed? | Tests of agents against usage policies before real data is at stake |
| Data space operators and governance authorities | Can we admit agents to our data space safely? | Evidence on identity, policies and traceability of agents |
| Evaluation and certification bodies | Is there evidence an assessment can build on? | Audit trails, credentials and reports in a fixed format |
| Standardization community | Where are specifications missing? | Gaps found in real test runs |

## 3. The user journey

```mermaid
flowchart LR
    A["Learn about<br/>the testbed"] --> B["Join and<br/>onboard"] --> C["Run<br/>tests"] --> D["Receive<br/>report"] --> E["Use results<br/>under agreed rules"]
```

Test results describe how a specific version of an agent behaved in the tested scenarios. They are not a certification, a conformity assessment or proof of legal compliance. The first phase produces a shared assessment and evidence that can support certification later (see [background](background.md)).

## 4. Business layers

The value of the testbed can be described in three layers. Data space infrastructure matches layers 1 and 2 of the [technical view](technical-view.md#4-architecture-layers), data products and AI assets match layer 3 and applications and agents match layer 4.

| Layer | Business question | How the testbed helps |
|---|---|---|
| Data space infrastructure | What happens when an agent requests access? | Tests agents against identity and usage policy checks that work as in a live data space |
| Data products and AI assets | Will data and models be used only as agreed? | Shows how usage policies are enforced and recorded |
| Applications and agents | How does an agent behave in defined scenarios? | Provides a comparable report from a shared environment |

## 5. Principles

- **Neutral and non-commercial.** The testbed is coordinated by IDSA as a neutral, vendor-independent association.
- **Voluntary contributions.** Nodes, agents, scenarios and expertise are contributed on a voluntary basis.
- **Synthetic data first.** No production or personal data in the first phase.
- **Federated.** Each node runs locally under its own legal framework.

## 6. Open questions

1. Who can use the testbed: the core group, IDSA members or any organization?
2. How may users of the testbed refer to test results in public, for example with customers?
3. How can testbed evidence support formal assessment and, later, certification?
4. Who contributes what (nodes, agents, scenarios, assessment) and how is the effort shared? (Open question 5 of the mission statement.)
5. Which stakeholder needs should the pilot use case serve?
6. Who may see an agent's test evidence, and how do node operators stay neutral toward agents from competitors?
7. How do we measure whether the testbed is a success?

## 7. How to contribute

Contributions follow the usual practice in IDSA repositories on GitHub: start with an issue, then propose changes on a branch.

1. **Open an issue.** Describe your comment, question or proposal and name the section, for example "Section 4: layer 3". To offer a node, an agent, test scenarios or expertise, start the title with "Contribution:", for example "Contribution: node".
2. **Propose text on a branch.** Create a branch (or a fork if you do not have write access), make your changes and open a pull request that links your issue. Please do not commit directly to the `main` branch.
3. **Review.** IDSA reviews pull requests and merges them. Larger changes are discussed in the biweekly call.

If you prefer not to use GitHub, send your comments by email to Anil Turkmayali (IDSA): anil.turkmayali@internationaldataspaces.org.

Repository: https://github.com/International-Data-Spaces-Association/AI-Testbed-Project

Please send feedback by **January 15, 2027**. The group discusses it on **January 20, 2027**.
