# Testbed concept: business view (draft for feedback)

> **Status:** first draft, prepared after the call on December 9, 2026. This document is the working space for the business perspective of the AI testbed coordinated by the International Data Spaces Association (IDSA). The [technical view](technical-view.md) is a separate document.
>
> **Feedback:** by **January 15, 2027**, through an issue, a pull request or an email to Anil Turkmayali (IDSA). The group discusses the feedback on **January 20, 2027**.

## 1. Why the testbed matters

- AI agents increasingly search catalogs, request access, agree terms and use data on behalf of organizations.
- Before an organization lets an agent act for it, or admits someone else's agent, it needs evidence that the agent behaves correctly.
- Today each organization tests on its own, and the results are hard to compare or to show to customers and auditors.
- The testbed offers one shared, neutral way to produce that evidence, in line with the International Data Spaces (IDS) standards.

## 2. Who benefits

| Stakeholder | Their question | What the testbed offers |
|---|---|---|
| Organizations that build or deploy AI agents | Can we show that our agent behaves correctly in a data space? | A report and evidence from a shared, neutral environment |
| Data providers | Will an agent use our data only as agreed? | Tests of agents against usage policies before real data is at stake |
| Data space operators and governance authorities | Can we admit agents to our data space safely? | Evidence on identity, policies and traceability of agents |
| Evaluation and certification bodies | Is there evidence an assessment can build on? | Audit trails, credentials and reports in a fixed format |
| Standardization community | Where are specifications missing? | Gaps found in real test runs |

## 3. The user journey

```mermaid
flowchart LR
    A["Learn about<br/>the testbed"] --> B["Join and<br/>onboard"] --> C["Run<br/>tests"] --> D["Receive<br/>report"] --> E["Use results<br/>with customers"]
```

Assessment and certification may follow in a later phase. They are not part of the first phase (see [background](background.md)).

## 4. Business layers

The value of the testbed can be described in three layers.

| Layer | Business question | How the testbed helps |
|---|---|---|
| Data space infrastructure | Can a data space admit agents safely? | Tests agents against real identity and usage policy checks |
| Data products and AI assets | Will data and models be used only as agreed? | Shows how usage policies are enforced and recorded |
| Applications and agents | Can a provider show that its agent is trustworthy? | Provides a comparable report from a shared environment |

## 5. Principles

- **Neutral and non-commercial.** The testbed is coordinated by IDSA as a neutral, vendor-independent association.
- **Voluntary contributions.** Members contribute nodes, agents, scenarios and expertise.
- **Synthetic data first.** No production or personal data in the first phase.
- **Federated.** Each node runs locally under its own legal framework.

## 6. Open questions

1. Who can use the testbed: the core group, IDSA members or any organization?
2. How may participants refer to test results in public, for example with customers?
3. How does the testbed relate to assessment and, later, certification?
4. Who contributes what (nodes, agents, scenarios, assessment) and how is the effort shared?
5. Which stakeholder needs should guide the choice of the first pilot use case?
6. How do we measure whether the testbed is a success?

## 7. How to contribute

- **Comment:** open an issue and name the section, for example "Section 2: data providers".
- **Propose text:** open a pull request that changes this file.
- **By email:** send your comments to Anil Turkmayali (IDSA): anil.turkmayali@internationaldataspaces.org.

Please send feedback by **January 15, 2027**. The group discusses it on **January 20, 2027**.
