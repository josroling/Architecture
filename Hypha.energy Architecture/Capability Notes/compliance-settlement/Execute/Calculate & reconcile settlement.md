---
type: capability
domain: energy-community
business_activity: "Compliance & Settlement"
layer: execute
capability_owner: "Settlement operations analyst"
status: candidate
criticality:
maturity:
tags:
  - capability
  - energy-community
  - compliance-settlement
---

# Calculate & reconcile settlement

## Purpose
Calculate final amounts due for energy, services, member allocations, and counterparties, then reconcile postings.

## Outcomes and measures
- **Outcome:** Deliver the capability's stated purpose reliably, transparently, and in line with community objectives.
- **Measures / KPIs:** Define operational quality, timeliness, cost, member impact, and compliance measures appropriate to the service.
- **Target / threshold:** To be agreed by the capability owner and community governance.
- **Beneficiaries:** Community members, the community operator, and relevant market or network partners as applicable.

## Owner and accountability
- **Accountable owner:** Settlement operations analyst
- **Responsible role(s):** Capability owner, process operators, and contracted service providers as applicable.
- **Decision rights:** Set policy and service thresholds within the authority delegated by community governance.
- **External parties:** Members, suppliers, market participants, network operator, service providers, or regulators as applicable.

## Processes
- Calculate settlement amounts\n- Reconcile energy and cash records\n- Post approved corrections\n
## Information objects
| Information object | Description | System of record / source | Classification |
|---|---|---|---|
| [[Validated meter data]] | To be defined in the information model | Source system / accountable data owner to be assigned | Classify under community data policy |\n| [[Trade records]] | To be defined in the information model | Source system / accountable data owner to be assigned | Classify under community data policy |\n| [[Tariffs]] | To be defined in the information model | Source system / accountable data owner to be assigned | Classify under community data policy |\n| [[Member allocations]] | To be defined in the information model | Source system / accountable data owner to be assigned | Classify under community data policy |\n| [[Invoices]] | To be defined in the information model | Source system / accountable data owner to be assigned | Classify under community data policy |\n
## Supporting applications and technology
| Application / component | Role in capability | System owner | Lifecycle status |
|---|---|---|---|
| [[Settlement engine]] | Candidate support; validate functional and integration fit | To be assigned | Candidate |\n| [[Accounting / ERP]] | Candidate support; validate functional and integration fit | To be assigned | Candidate |\n
## Dependencies
### Upstream capabilities
- [[Settlement & exception control]] — candidate dependency; confirm the interface and service expectation.\n- [[Invoice & collect payments]] — candidate dependency; confirm the interface and service expectation.\n
### Downstream capabilities
- Identify the capabilities that consume this capability's outputs and link them here during dependency mapping.

### Constraints and assumptions
- **Regulatory:** Validate applicability for the community's country, legal form, market role, and contractual arrangements.
- **Commercial:** Confirm contracts, pricing, allocation rules, service levels, and counterparty obligations.
- **Operational:** Confirm the operating model, delegated authority, service hours, and exception handling.
- **Data / technology:** Confirm source-of-truth, data quality, access rights, retention, cybersecurity, and interoperability requirements.

## Related architecture decisions
- [[ADR — decision title]] — replace this placeholder with a specific ADR when a decision affects the capability.

## Risks and controls
- **Risk:** Incorrect, late, incomplete, or unauthorised inputs may produce poor decisions or incorrect service outcomes.
- **Control / mitigation:** Apply validation, authorisation, monitoring, audit trails, exception handling, and periodic review appropriate to the capability.
- **Residual risk:** To be assessed by the owner.

## Service levels and operating requirements
- **Availability:** Define based on business criticality and external obligations.
- **Timeliness / latency:** Define by operational, market, and settlement deadlines.
- **Quality / accuracy:** Define acceptance thresholds and reconciliation rules.
- **Resilience / recovery:** Define continuity, backup, recovery, and manual fallback requirements.
- **Auditability:** Retain traceable inputs, rules, decisions, outputs, approvals, and changes.

## Lifecycle and change impact
- **Current state:** To be assessed.
- **Target state:** Capability delivered at the maturity required by the community's operating model.
- **Change triggers:** Regulatory change, member growth, new assets or services, market changes, material incidents, or technology lifecycle events.
- **Migration / transition considerations:** Maintain continuity of member services, data lineage, contractual obligations, and settlement evidence.
- **Decommissioning considerations:** Retain legally required records, migrate data, revoke access, and close dependent interfaces.

## Open questions
- [ ] Confirm accountable owner and delegated authority.
- [ ] Identify authoritative information objects and data owners.
- [ ] Confirm supporting applications, integrations, and service levels.
- [ ] Validate dependencies and related architecture decisions.

## References
- [[Energy Community Component Business Model (CBM)]]
- [[Capability Template]]
