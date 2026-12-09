# Background: why an AI testbed

> Short version of the briefing note shared before the first call, updated with the discussion on October 14, 2026.

## The problem

AI agents no longer only answer questions. They search catalogs, request access, agree terms and use data. When an agent works across organizations, three questions come up that nobody can yet answer with evidence:

1. **Did the agent stay within its permissions?** Data space permissions are machine-readable usage policies. Whether an agent respects them at runtime is untested.
2. **Can every action be traced to an accountable organization?** An agent acts on behalf of someone. The identity and delegation chain behind it is still the least settled part.
3. **Does it work with other implementations?** Interoperability can only be shown when at least two organizations plug into the same environment.

Today each organization builds its own setup and takes the result on trust. Results are not comparable and not easy to show to a customer or an auditor.

## What the testbed is

A shared environment with real identity checks and real usage policies but synthetic data, where:

- an organization connects its agent and lets it work
- every step is recorded
- the result is assessed in the same way for every participant

Expected outputs: a shared assessment, evidence (credentials, audit records, logs), a list of gaps that no current specification covers and candidate profiles for standardization once something works across two implementations.

## What it builds on

- **Dataspace Protocol (DSP)** for catalogs, contract negotiation and data transfer, with its Technology Compatibility Kit (TCK) for testing implementations.
- **International Data Spaces (IDS) Reference Architecture Model (IDS-RAM)** and **IDSA Rulebook** of the International Data Spaces Association (IDSA), which define participation, trust and sovereignty.
- **Delegated agent identity** as described in the Task Force position paper, using decentralized identifiers, verifiable credentials and the Decentralized Claims Protocol (DCP).
- **IDS Reference Testbed** and the evaluation facilities around it as a precedent for a shared assessment environment.

## Scope

| It is | It is not |
|---|---|
| A shared environment for assessing AI behavior against IDS standards | A competitor to existing EU instruments such as AI Factories or Testing and Experimentation Facilities |
| Built on voluntary contributions from members | A certification scheme from day one |
| Running on synthetic data in its first phase | A transfer of production or personal data |
| Federated: each node runs locally under local law | A single central platform |

## Starting configuration

- **Testbed nodes:** SQS (Spain) and T-Systems (Germany)
- **Core group:** SQS, T-Systems, GATE Institute, Cofinity-X, Mobility Data Space (MDS) and IDSA
- **Later:** partners in Japan (University of Tokyo, NTT DOCOMO BUSINESS and NTT DATA, in discussion since December 2026) and further organizations from the IDSA Task Force on Data Spaces and AI
