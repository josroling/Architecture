Here is a reusable Markdown template for describing an architectural assumption as part of an Architecture Decision Record (ADR). It includes the assumption's rationale, evidence, uncertainty, impact on architectural choices, and validation criteria.

---

id: ASM-001  
title: ""  
type: assumption  
status: proposed # proposed | validated | invalidated | expired  
domain: ""  
scope: ""  
owner: ""  
created: YYYY-MM-DD  
review_date: YYYY-MM-DD  
related_adrs: []  
related_requirements: []  
tags:

- architecture
    
- assumption
    

---

# Assumption: <short descriptive title>

## 1. Statement

**We assume that** <a specific condition, fact, or expectation is true> **because** <the current rationale or available evidence>.

This assumption applies to <system, component, business capability, technology, or context>.

## 2. Context and rationale

### Context

Describe the architectural problem, situation, or constraint that makes this assumption necessary.

### Rationale

Explain why the assumption is reasonable at this point in time.

### Evidence

- Available evidence:
    
- Sources or references:
    
- Expert opinions:
    
- Evidence still missing:
    

## 3. Classification

- **Category:** Business | Technology | Data | Security | Integration | Operational | Regulatory | Organizational
    
- **Origin:** Stakeholder input | Observation | Historical data | External dependency | Expert judgment | Working hypothesis
    
- **Confidence:** Low | Medium | High
    
- **Impact if incorrect:** Low | Medium | High | Critical
    
- **Volatility:** Stable | Evolving | Time-sensitive
    

## 4. Architectural implications

### Decisions influenced

List the architectural decisions that depend on this assumption.

- ADR:
    
- Decision affected:
    
- Architectural components or interfaces affected:
    

### Consequences if true

Describe the expected benefits, constraints, or design implications.

### Consequences if false

Describe the potential rework, risks, operational consequences, and alternative design choices.

## 5. Dependencies and risks

|Dependency or risk|Description|Mitigation|
|---|---|---|
||||

Identify other assumptions, external systems, stakeholders, standards, or conditions on which this assumption depends.

## 6. Validation plan

**Validation question:** What must be established to confirm or reject this assumption?

|Item|Description|
|---|---|
|Validation method|Analysis, experiment, prototype, pilot, stakeholder confirmation, or measurement|
|Success criteria|Observable evidence required to validate the assumption|
|Responsible party|Person or role accountable for validation|
|Target date|YYYY-MM-DD|
|Result / evidence|Link to findings or supporting artifacts|

## 7. Lifecycle and outcome

- **Current outcome:** Not assessed | Validated | Partially validated | Invalidated | Expired
    
- **Validation date:**
    
- **Evidence reference:**
    
- **Follow-up action:** Retain | Refine | Replace | Reopen ADR | No action
    

### Outcome rationale

Explain how the evidence affects the assumption and any dependent architectural decisions.

## 8. Change history

|Date|Change|Author|
|---|---|---|
|YYYY-MM-DD|Initial creation||

## 9. Related artifacts

- Related ADRs:
    
- Requirements:
    
- Architecture diagrams:
    
- Risks and issues:
    
- Experiments or prototypes:
    

## Recommended usage

For architectural governance, distinguish three related concepts:

- Assumption: Something currently treated as true but not yet sufficiently established.
    
- Constraint: A condition the architecture must satisfy.
    
- Decision: A choice made based on the available requirements, constraints, evidence, and assumptions.
    

An assumption should be explicit enough that another architect can determine whether it is valid and understand what changes if it proves false.

Example

> ASM-001 — Event delivery is eventually consistent
> 
> We assume that the source systems can deliver asset-state changes asynchronously and that consumers do not require globally consistent, instantaneous updates.
> 
> Architectural implication: The event-driven integration architecture can use asynchronous messaging and eventual consistency.
> 
> Validation: Confirm data freshness requirements with operational stakeholders and measure end-to-end event latency in a prototype.
> 
> If invalidated: Reassess synchronization requirements, integration patterns, and the consistency guarantees of dependent services.

For an ADR, the most important fields are the assumption statement, confidence, architectural implications, impact if false, and validation plan. The remaining sections support traceability and long-term maintenance.