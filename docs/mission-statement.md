# Mission statement (draft for discussion)

> Status: draft based on the first alignment call on October 14, 2026. Comments welcome through issues or pull requests.

## Mission

Build a shared, federated testbed where organizations can show with evidence that AI agents and AI workloads behave correctly in data spaces: under an accountable identity, within agreed usage policies, with every action traceable and in a way that works across independent implementations.

The testbed follows the International Data Spaces (IDS) standards: the IDS Reference Architecture Model (IDS-RAM), the Rulebook of the International Data Spaces Association (IDSA Rulebook), the Dataspace Protocol (DSP) and the Decentralized Claims Protocol (DCP).

## First outcome

Two independent testbed nodes (SQS and T-Systems) run the same test scenarios on synthetic data and produce comparable results.

## Focus areas

These three areas came out of the first call. They can be worked on separately.

1. **Agents acting for a Participant.** Identity and delegation, usage policies that apply to agents, traceability and accountability (was it a person or an agent?).
2. **Data space native agent interfaces.** Standard ways for agents to interact with a data space: finding members, onboarding, discovering data, reading policies and the governance framework. For example through a Model Context Protocol (MCP) server for a data space.
3. **AI training on data that cannot leave its owner.** Federated learning, compute-to-data and fine-tuning of smaller, industry-specific models.

**Cross-cutting topics**
- Security of agents, such as prompt injection and keeping agents within their limits.
- Evidence that can support assessment and, later, certification.
- Interoperability across data spaces.

## Principles

- **Federate the test, not the data.** Each node runs locally under its own jurisdiction. What travels between nodes is the test suite and the report format, not the data.
- **Synthetic data first.** Real identities, credentials and policies, but no real data at stake.
- **Build on what exists.** DSP and its Technology Compatibility Kit (TCK), the IDSA Rulebook, the IDS Reference Testbed and the Task Force position paper.
- **Practical results.** Aim for outcomes that partners can use with customers. Feed gaps into IDSA standardization work.

## Open questions for the group

1. Which focus area do we start with?
2. Which pilot use case and sector?
3. What counts as a "comparable result" between two nodes?
4. Where does the synthetic data come from?
5. Who contributes what (nodes, agents, test scenarios, assessment)?
6. Which funding opportunities should we pursue together?
