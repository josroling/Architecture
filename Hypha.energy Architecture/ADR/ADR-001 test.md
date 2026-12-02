---
id: ADR-nnn
Title:
Type: "[[architectural-decision]]"
Status: "proposed # proposed | accepted | rejected | deprecated | superseded"
decision_date:
review_date:
Owner:
stakeholders:
architectural_domain: '"" # business | application | data | technology | security | integration | infrastructure'
scope:
drivers:
related_adrs:
related_assumptions:
related_requirements:
related_risks:
superseeds:
superseeded_by:
tags:
  - adr
  - architecture
---

# ADR-001 — test

## 1. Decision summary

**Decision:** test

**Status:** Proposed

**Decision owner:** me

**Scope:** document

**Decision horizon:** this week

## 2. Context and problem statement

### Business context

- What business problem or opportunity motivates this decision?
    
- Which business capabilities, stakeholders, or outcomes are affected?
    

### Architectural context

- Current architecture:
    
- Relevant architecture principles:
    
- Existing technology or organizational constraints:
    
- Related architecture views or diagrams:
    

### Problem statement

how to properly document the architecttre 
### Decision drivers

Rank the most important drivers.

1. support github
    
2. obsidian tool optimization
    
3. future proof
    
4. best practises
    

## 3. Assumptions, constraints, and requirements

### Assumptions

- [[ASM-001 — Assumption title]]
    

### Constraints

- skills 
- current way of working
    

### Requirements

- [[REQ-001 — Requirement title]]
    

### Open questions

- what architeture method are we adopting
    

## 4. Decision alternatives

Document credible alternatives, including retaining the current state where appropriate.

### Alternative A — scattered documents

**Description:** use documents, diagrams as seems needed

## **Advantages**
now skill level

## **Disadvantages**

**Lifecycle implications**

- Initial implementation:
  training/onboarding
    
- Steady-state operation:
  consistency in maintaining
    
- Maintenance and upgrades:
  needs riggor to be consistent
    
- Migration or replacement:
  
    
- Decommissioning:
    

## **Risks and dependencies**

**Estimated cost and effort**

- Investment:
  Jos to setup inital architecture
    
- Operating cost:
  unclear decisions and hard effort for impact analysis at changes
    
- Skills and supplier dependencies:
  
    

### Alternative B — .md files based architecture

**Description:** create a set of folders with the architectrue artefacts in .md files, with links to other files as is standard with obsidian

## **Advantages**
fully linked architecture with fast impact analysis

## **Disadvantages**

**Lifecycle implications**

- Initial implementation: skills
    
- Steady-state operation: 
    
- Maintenance and upgrades: 
    
- Migration or replacement:
    
- Decommissioning: links might not woth when dropping obsidian
    

## **Risks and dependencies**

**Estimated cost and effort**

- Investment: time to setup, 
    
- Operating cost: none
    
- Skills and supplier dependencies: obsidian, for a full liked environment
    

### Alternative C — architect tool

**Description:** use system architect or alternative

## **Advantages**
integrated architecture tool, with method enforcement
## **Disadvantages**

**Lifecycle implications**

- Initial implementation: high, skills, licences
    
- Steady-state operation: licences, skilled architect
    
- Maintenance and upgrades: artefacts are locked inside the tool
    
- Migration or replacement: hard to replace
    
- Decommissioning: extracts
    

## **Risks and dependencies**

**Estimated cost and effort**

- Investment: licences and formal training
    
- Operating cost: licences
    
- Skills and supplier dependencies: yes
    

## 5. Alternative evaluation

Score alternatives against the decision drivers. Use a consistent scale: 1 = poor, 3 = acceptable, 5 = excellent. Record evidence and uncertainty; do not treat the scores as objective facts.

| Criterion                        | Weight (%) | A   | B   | C   |
| -------------------------------- | ---------- | --- | --- | --- |
| Business value                   | 25         | 1   | 5   | 5   |
| Functional fit                   | 20         | 1   | 5   | 3   |
| Interoperability                 | 1          |     |     |     |
| Scalability and performance      | 1          |     |     |     |
| Reliability and resilience       | 10         | 1   | 5   | 5   |
| Security and compliance          | 3          | 1   | 3   | 5   |
| Maintainability and evolvability | 10         | 1   | 5   | 3   |
| Total lifecycle cost             | 15         | 1   | 5   | 3   |
| Reversibility and exit cost      | 15         | 5   | 5   | 1   |

**Evaluation method:** qualitative assessment

**Evaluation evidence:** JR to bring architectural experience and 

**Sensitivity:** yes, if the target client has a high architecture maturity a enforced method would be preferred 

## 6. Decision and rationale

### Selected alternative

**Alternative:** B

### Decision statement

We will use a .md (obsidian) approach for describing the architecture because lose document based approach 

### Rationale

- Why this alternative best satisfies the decision drivers:
    
- Why other alternatives were not selected:
    
- Which trade-offs are consciously accepted:
    
- Which assumptions are most important to the decision:
    

### Consequences

## **Positive**

## **Negative**

## **Neutral or conditional**

## **Accepted risks**

## 7. Architecture impact

### Affected architecture elements

|Element|Current state|Target state|Nature of change|
|---|---|---|---|
|Business capabilities||||
|Business processes||||
|Applications and services||||
|Data and information models||||
|Interfaces and integrations||||
|Infrastructure and platforms||||
|Security and identity||||
|Operations and support||||
|Organization and skills||||

### Architecture principles and standards

- Principles satisfied:
    
- Principles deviated from:
    
- Standards adopted or affected:
    
- Exceptions requiring approval:
    

### Quality attributes

Describe the expected effect on availability, latency, consistency, scalability, interoperability, observability, safety, privacy, and maintainability, where relevant.

## 8. Full lifecycle impact of change

Assess the decision across the lifecycle of the solution and the assets or services it supports. Include both the cost of implementing the decision and the future cost of changing it.

|Lifecycle stage|Impact of selected decision|Change activities|Risks / dependencies|
|---|---|---|---|
|1. Strategy and planning||Business case, roadmap, architecture alignment||
|2. Design and engineering||Design changes, modeling, interface definition||
|3. Procurement and sourcing||Supplier selection, contracts, licensing||
|4. Build and configuration||Development, integration, configuration||
|5. Testing and assurance||Functional, performance, security, safety testing||
|6. Deployment and commissioning||Release, installation, cutover, acceptance||
|7. Operations and monitoring||Support, observability, incident response||
|8. Maintenance and optimization||Patching, upgrades, tuning, model or data updates||
|9. Expansion and adaptation||Scaling, new use cases, new assets or interfaces||
|10. Migration or replacement||Data migration, coexistence, transition, rollback||
|11. Decommissioning and exit||Data export, contract termination, disposal, access removal||

### Change impact assessment

**Trigger for change:** <New requirement, technology evolution, regulatory change, failure, supplier exit, or changed assumption>

**Change scenarios**

- Routine evolution
    
- Major upgrade
    
- Integration or interface change
    
- Supplier or platform replacement
    
- Migration to another architecture
    
- Rollback to a previous state
    
- Decommissioning
    

**Impact dimensions**

- Technical dependencies and coupling:
    
- Data portability and semantic compatibility:
    
- API and event-contract compatibility:
    
- Backward and forward compatibility:
    
- Availability and operational continuity:
    
- Cybersecurity and privacy:
    
- Safety and regulatory assurance:
    
- Workforce skills and organizational change:
    
- Supplier lock-in and exit obligations:
    
- Financial and environmental impact:
    

### Reversibility and exit strategy

**Reversibility:** Easy | Moderate | Difficult

**Reversal mechanism:** <How the decision can be rolled back or replaced>

**Exit strategy:** <How to migrate data, workloads, interfaces, contracts, and operational responsibilities>

**Estimated switching cost:** <Estimate or method for estimating>

**Conditions that make reversal difficult:** <Proprietary formats, physical dependencies, long-term contracts, retraining, etc.>

**Mitigations:** <Modular boundaries, open standards, adapters, export capabilities, parallel operation, or other measures>

## 9. Implementation and transition plan

|Step|Activity|Owner|Dependencies|Acceptance criteria|Status|
|---|---|---|---|---|---|
|1|Validate critical assumptions||||Not started|
|2|Complete detailed design||||Not started|
|3|Build prototype or pilot||||Not started|
|4|Implement and integrate||||Not started|
|5|Test and assure||||Not started|
|6|Deploy and transition||||Not started|
|7|Review outcomes||||Not started|

### Transition requirements

- Coexistence with existing systems:
    
- Data migration and reconciliation:
    
- Cutover and rollback criteria:
    
- Operational readiness:
    
- Training and change management:
    
- Acceptance and handover:
    

## 10. Risks, controls, and validation

|Risk or uncertainty|Likelihood|Impact|Mitigation / control|Owner|
|---|---|---|---|---|
||||||

### Validation criteria

- Critical assumptions validated
    
- Required quality attributes demonstrated
    
- Security and compliance reviewed
    
- Lifecycle cost and exit implications assessed
    
- Operational ownership established
    
- Stakeholders have accepted the trade-offs
    

### Success measures

|Measure|Baseline|Target|Measurement method|Review date|
|---|---|---|---|---|
||||||

## 11. Governance and review

**Decision authority:** <Architecture board, domain architect, or accountable executive>

**Consulted stakeholders:** <Roles or teams>

**Approval date:**

**Next review date:**

### Reconsider this decision when

- A key assumption is invalidated
    
- A material requirement changes
    
- A quality attribute falls below its target
    
- Lifecycle cost exceeds the agreed threshold
    
- A standard or regulation changes
    
- A dependency becomes unavailable or unsupported
    
- A materially better alternative becomes feasible
    

### Review outcome

<Retain, amend, supersede, or withdraw the decision, with rationale and evidence.>

## 12. Decision history

|Date|Status|Change|Author / authority|
|---|---|---|---|
|YYYY-MM-DD|Proposed|Initial draft||

## 13. Related artifacts

- Assumptions: [[ASM-001]]
    
- Requirements: [[REQ-001]]
    
- Risks: [[RSK-001]]
    
- Architecture principles: [[Principle name]]
    
- Business capabilities: [[Capability name]]
    
- Architecture diagrams: [[Architecture view]]
    
- Implementation initiatives: [[Initiative name]]
    
- Superseding or related ADRs: [[ADR-002]]
    

## Suggested Obsidian usage

A practical folder structure is:

```
Architecture/
├── ADRs/
│   └── ADR-001 - Decision title.md
├── Assumptions/
│   └── ASM-001 - Assumption title.md
├── Requirements/
├── Risks/
├── Principles/
├── Capabilities/
└── Views/
```

Use Obsidian's Templates core plugin to save the ADR document as a template and insert it into new notes. The `[[...]]`references can link your decisions to assumptions, requirements, risks, and architecture views as those notes are created.

### Three important design recommendations

1. Keep the decision separate from its implementation. An ADR records why a choice was made. Detailed delivery plans can live in linked project or implementation notes.
    
2. Record the cost of changing the decision when it is made. Reversibility, migration, data portability, supplier exit, and operational continuity are architectural qualities—not just future project concerns.
    
3. Supersede rather than silently rewrite accepted decisions. When circumstances change, preserve the original rationale and create a new ADR linked through `supersedes` and `superseded_by`. This maintains decision history and makes architectural evolution auditable.