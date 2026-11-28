# Chapter 5 — Task Decomposition and Hierarchical Planning

**Status:** In progress; subsection 5.1 covered.

## Purpose

Learn how to turn a broad objective into smaller, manageable and related goals and tasks. Decomposition makes large objectives understandable and actionable while preserving the relationship between the work and the intended result.

## Chapter learning sequence

1. **5.1 From Objectives to Subgoals:** Covered.
2. **5.2 Task Decomposition Methods:** Planned.
3. **5.3 Task Ordering, Dependencies and Parallel Activities:** Planned.
4. **5.4 Hierarchical Plans and Levels of Abstraction:** Planned.
5. **5.5 Choosing the Right Decomposition Granularity and Knowing When to Stop:** Planned.

---

## 5.1 From Objectives to Subgoals

### 1. Why decomposition is needed

A broad objective usually cannot be completed by one action. It may involve several outcomes, decisions, evidence requirements and external dependencies. **Task decomposition** breaks the objective into smaller parts that can be understood, planned, assigned, checked and completed.

Decomposition is not simply making a long to-do list. The parts must contribute to the intended outcome.

### 2. Objective, subgoal, task and action

- **Objective:** the broader result or value being pursued.
- **Subgoal:** an intermediate condition or result that must be achieved to make progress towards the objective.
- **Task:** a bounded piece of work that contributes to a subgoal.
- **Action:** a specific operation performed to carry out a task.

For example:
- Objective: provide useful, trustworthy information that helps a group make a sourcing decision.
- Subgoal: establish which suppliers are currently authorised and operating.
- Task: verify supplier status against appropriate records and direct confirmation.
- Action: check a named supplier against the regulator's current register.

A task being completed does not automatically mean its subgoal or the overall objective has been achieved.

### 3. A practical decomposition process

A useful starting method is:

1. State the objective in terms of the result or value sought.
2. Identify the conditions that must be true for the objective to be achieved.
3. Turn those conditions into subgoals.
4. Break each subgoal into bounded tasks.
5. Identify the evidence or acceptance condition for each subgoal.
6. Identify dependencies, constraints, resources and responsible actors.
7. Check that the subgoals collectively cover the objective without unnecessary work.
8. Revise the decomposition when evidence reveals a missing or invalid assumption.

Subgoals should describe meaningful intermediate results, not merely repeat activities. “Send five emails” is an activity target; “obtain a verified answer to the regulator's licensing question” is a result-oriented subgoal.

### 4. Worked application: a small agricultural intelligence service experiment

The agricultural programme is the first practical pilot for the cross-sector Agentic AI Engineering foundation. The following is a bounded learning example based on the existing seed-supplier investigation. It is not an approved commercial service, proof of customer demand or confirmation of supplier status.

**Working objective:** determine whether a trustworthy, useful and compliant seed-supplier information and coordination service can help a defined group of Plateau agricultural participants make better sourcing decisions, without buying inventory or claiming authority to sell certified seed.

Possible subgoals:

| Subgoal | Required result | Example evidence / acceptance condition |
|---|---|---|
| SG1 — Establish the user's decision need | Identify whose decision is being supported and what information they need | A clearly stated user group, decision and information need; demand remains unvalidated until checked with users |
| SG2 — Establish regulatory requirements | Understand the current rules and verification route | Current regulator guidance on licensing, authorised seed classes/species and seed-lot checks |
| SG3 — Establish the supplier universe | Identify relevant current Plateau suppliers | A dated, sourced list; directory coverage limitations are explicit |
| SG4 — Verify supplier capability | Establish which suppliers are active and what they actually offer | Direct or authoritative confirmation of operation, product, variety/class, availability and terms |
| SG5 — Establish practical sourcing information | Collect information needed for a real sourcing decision | Dated prices, quantities, packaging, delivery area and conditions where available |
| SG6 — Produce and test a useful result | Deliver a concise, traceable supplier information brief | A human-reviewed brief with source references, uncertainty and limitations; feedback from an intended user |
| SG7 — Assess a legitimate earning route | Determine whether a service or referral arrangement is permitted and valued | Written permission and clear compensation terms, or evidence that a user will pay for a defined service |

These are candidate subgoals. Their order and scope may change as dependencies and evidence become clearer. The system must not assume that a supplier is licensed, active, stocked or willing to partner because its name appears in a directory.

**Existing project records:** the agricultural repository records OPP-0001, “Seed-quality and supplier-to-farmer coordination,” and ACT-0001, the action to verify the current status and scope of six Plateau entities surfaced in a NASC public-directory excerpt. The register states that the six entries are leads, not proof of current operations, licence validity, stock or crop-specific authorisation. It also states that no supplier contact or transaction was recorded at its last review. See the [Opportunity Register](https://github.com/rotji/agricultural-intelligence-ecosystem/blob/main/registers/OPPORTUNITY_REGISTER.md), [Action Tracker](https://github.com/rotji/agricultural-intelligence-ecosystem/blob/main/registers/ACTION_TRACKER.md) and [Investigation History](https://github.com/rotji/agricultural-intelligence-ecosystem/blob/main/registers/INVESTIGATION_HISTORY.md).

### 5. Value creation and monetisation are separate tests

A useful output can create value before it generates income. In this example, a verified and current supplier information brief could save a farmer group or agricultural organisation time and reduce the risk of relying on outdated or unsupported supplier claims.

That does not prove anyone will pay for it. Possible earning routes to investigate only after usefulness and permissions are established include:
- a paid information or verification service;
- an authorised sourcing or coordination service;
- a written referral arrangement with an eligible provider;
- a commissioned research brief for an organisation.

Do not buy stock, represent yourself as a licensed seed seller, promise supply, or claim a commission without the required authority and written terms. First validate the user need and the legitimacy of the proposed role.

### 6. Decomposition quality checks

A useful decomposition:
- connects every subgoal to the objective;
- describes results, not only activity;
- makes progress observable through evidence or acceptance conditions;
- identifies dependencies and hard constraints;
- avoids duplicating work already recorded;
- is small enough to act on but not so detailed that planning becomes its own burden;
- can be revised when new information changes the problem.

If a subgoal cannot be explained as contributing to the objective, it may be unnecessary, premature or part of a different objective.

### 7. Transfer beyond agriculture

The same method applies across sectors. A healthcare objective may decompose into confirming the clinical need, checking authorised data access, validating relevant evidence and producing a clinician-reviewed result. A mining due-diligence objective may decompose into identifying the entity, verifying ownership and licences, assessing operational claims and preparing a reviewed report.

The decomposition pattern can be reused; sector-specific evidence, regulation, safety, privacy, authority and acceptance criteria must be adapted and independently validated.

### 8. Key takeaway

Start with the value or result sought. Identify the intermediate conditions that must become true. Turn those conditions into subgoals, then into tasks and actions. Check progress using evidence, not activity counts.

**Practical learning rule:** do not wait for the full curriculum to finish before creating value. Learning and practical validation proceed in parallel. Each lesson should help produce or improve a real deliverable, decision, test or capability whenever a justified opportunity exists.

**Next:** 5.2 — Task Decomposition Methods.
