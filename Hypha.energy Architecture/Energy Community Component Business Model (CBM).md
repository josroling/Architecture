---
type: architecture-index
domain: energy-community
status: working-draft
tags:
  - cbm
  - energy-community
---

# Energy Community CBM

A navigable Component Business Model for an energy community. Each capability is a separate note. The matrix is organised by **business layer** (rows) and **business activity** (columns).

## Layers

- **Strategy:** sets direction, policy, business model, and targets.
- **Control:** plans, coordinates, optimises, monitors, and governs.
- **Execute:** performs operational activities and delivers services.

## CBM capability matrix

| Business layer | Energy Generation                     | Energy Sharing                     | Energy Trading                        | Energy Aggregation                   | Energy Flexibility                    | Energy Efficiency                       | Finance                                 | Community & Membership                          | Grid & Asset Management                      | Metering & Data                         | Compliance & Settlement                |
| -------------- | ------------------------------------- | ---------------------------------- | ------------------------------------- | ------------------------------------ | ------------------------------------- | --------------------------------------- | --------------------------------------- | ----------------------------------------------- | -------------------------------------------- | --------------------------------------- | -------------------------------------- |
| **Strategy**   | [[Generation portfolio strategy]]     | [[Energy-sharing model]]<br>       | [[Market participation strategy]]<br> | [[Aggregation business model]]<br>   | [[Flexibility value proposition]]<br> | [[Efficiency improvement strategy]]<br> | [[Business & revenue model]]<br>        | [[Community purpose & governance]]<br>          | [[Asset lifecycle strategy]]<br><br>         | [[Data & digital architecture]]<br>     | [[Regulatory compliance strategy]]<br> |
| Strategy       | [[Technology & investment roadmap]]   | [[Allocation principles]]          | [[Trading & procurement policy]]      | [[Portfolio participation strategy]] | [[Flexibility market strategy]]       | [[Community decarbonisation targets]]   | [[Capital & funding strategy]]          | [[Membership & participation model]]            | [[Grid connection strategy]]                 | [[Metering strategy]]                   | [[Risk & contractual framework]]       |
| **Control**    | [[Generation forecasting]]<br>        | [[Energy allocation & matching]]   | [[Market bids & nominations]]         | [[Portfolio optimisation]]           | [[Flexibility forecasting]]           | [[Energy performance monitoring]]       | [[Budget & cash-flow control]]          | [[Member service management]]                   | [[Asset performance & maintenance planning]] | [[Data quality & validation]]<br>       | [[Compliance monitoring]]              |
| Control        | [[Generation portfolio optimisation]] | [[Sharing schedules & rules]]      | [[Trading position management]]       | [[Aggregator dispatch coordination]] | [[Flexibility dispatch optimisation]] | [[Efficiency programme management]]     | [[Cost allocation & financial risk]]    | [[Voting & decision administration]]            | [[Grid constraints & capacity monitoring]]   | [[Meter-data reconciliation]]           | [[Settlement & exception control]]     |
| **Execute**    | [[Operate generation assets]]         | [[Calculate member energy shares]] | [[Submit bids & execute trades]]      | [[Register assets in portfolios]]    | [[Activate flexible loads & storage]] | [[Deliver efficiency measures]]         | [[Invoice & collect payments]]          | [[Onboard members & manage consent]]            | [[Inspect, repair & maintain assets]]        | [[Collect meter & telemetry data]]      | [[Submit regulatory reports]]          |
| Execute        | [[Maintain & commission equipment]]   | [[Publish sharing instructions]]   | [[Manage supply contracts]]           | [[Deliver aggregation services]]     | [[Execute flexibility commitments]]   | [[Support member energy improvements]]  | [[Pay suppliers & distribute proceeds]] | [[Handle enquiries & community communications]] | [[Coordinate grid connection activities]]    | [[Operate data interfaces & reporting]] | [[Calculate & reconcile settlement]]   |
## Architecture views

### Capability note structure
Every capability note includes:
- Purpose
- Outcomes and measures
- Owner and accountability
- Processes
- Information objects
- Supporting applications and technology
- Upstream and downstream dependencies
- Related architecture decisions
- Risks, controls, service levels, lifecycle and open questions


## Modelling guidance

- Capability names describe stable business abilities, not teams or applications.
- The three layers are analytical perspectives, not necessarily separate organisational units.
- A capability may support several business activities; represent reuse through links and dependency notes rather than duplicating the capability.
- The suggested owners, dependencies, and application types are starting hypotheses and should be validated.
- Add local regulatory obligations, market roles, and network arrangements before treating this as a target operating model.
