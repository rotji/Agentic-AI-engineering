# Two-Repository Update Routing Protocol

**Status:** Approved operating rule  
**Effective date:** 29 November 2026  
**Applies to:** Agentic AI Engineering and Agricultural Intelligence Ecosystem

## 1. Purpose

This protocol determines which repository must be updated when work, decisions, discoveries or learning affect the two connected projects. The goal is to maintain two clear sources of truth without losing their relationship or duplicating records.

The repositories are coordinated parts of one programme, but they are not one combined repository:

- **Agentic AI Engineering** is the cross-sector engineering foundation.
- **Agricultural Intelligence Ecosystem** is the agriculture-specific operational application and first practical validation domain.
- **Agricultural Intelligence Network** is the agricultural programme's public-facing identity and distribution layer, not a third repository.

## 2. The ownership rule

**Update the repository that owns the information. Update both only when the change has a real consequence for both projects.**

| Work or information | Update this repository | Why |
|---|---|---|
| Curriculum lessons, chapter progress and learning sequence | Agentic AI Engineering | It owns the 13-discipline curriculum |
| General agent concepts, reasoning, planning, memory, orchestration and architecture | Agentic AI Engineering | These are reusable engineering knowledge |
| Reusable engineering principles, patterns, Skills, evaluation methods, security and governance | Agentic AI Engineering | They should transfer beyond one sector |
| General tool, model, API, MCP or platform capability assessments | Agentic AI Engineering | It owns cross-sector capability and engineering assessments |
| Agricultural commodity, producer, farm, location, processor, buyer, market and supply-chain records | Agricultural Intelligence Ecosystem | These are agriculture-specific operational data |
| Agricultural sources, quotations, price observations, evidence levels and verification | Agricultural Intelligence Ecosystem | It is the agricultural evidence source of truth |
| Agricultural opportunities, action tracking, outreach, contacts, partner discussions and sector decisions | Agricultural Intelligence Ecosystem | These are agricultural operations |
| Agricultural Intelligence Network identity, Facebook/LinkedIn pages, editorial strategy, content plans, post drafts, publication links and audience-derived leads | Agricultural Intelligence Ecosystem | These belong to the agricultural public engagement layer |
| A reusable engineering method learned from an agricultural investigation | Both, selectively | Agricultural record preserves the real case; engineering record captures the generalisable lesson |
| An engineering method, agent or workflow applied and tested in agriculture | Both, selectively | Engineering records the method; agriculture records its adoption, evidence and outcome |
| A new integration, agent or automation designed for the agricultural workflow | Both, selectively | Engineering records reusable design and test results; agriculture records operational requirements, permissions, deployment state and business outcome |
| A change to shared project boundaries or repository responsibilities | Both | Both repositories must reflect the same governance decision |

## 3. The decision test

Before editing, answer these questions in order:

1. **Is this about agricultural facts, entities, evidence, opportunities, actions, outreach, publication or operational decisions?** Update the Agricultural Intelligence Ecosystem.
2. **Is this about reusable engineering knowledge, curriculum, architecture, capability assessment, implementation method or evaluation?** Update Agentic AI Engineering.
3. **Did an agricultural application produce a reusable engineering lesson, or did an engineering method materially change agricultural operations?** Update both, but write different information in each.
4. **Does this change a shared boundary or approved direction?** Update both and cross-link the decision.
5. **Is it only a temporary discussion, an unapproved idea, a routine brief with no durable change, or a one-off explanation?** Do not update either repository unless the user asks to preserve it or it becomes a material decision, evidence item or action.

If ownership is uncertain, do not copy the same content into both repositories. Identify the canonical owner, mark the matter unresolved if needed, and ask before making a consequential structural change.

## 4. How to update both without duplication

When a change genuinely affects both repositories:

1. Record the full domain-specific facts, source evidence, IDs, operational status and decisions in the Agricultural Intelligence Ecosystem.
2. Extract only the reusable engineering principle, requirement, architecture implication, test method, result or limitation into Agentic AI Engineering.
3. Add a link from the engineering note to the relevant agricultural record where practical.
4. Add a link from the agricultural record to the engineering method or decision where practical.
5. Use the same stable investigation, opportunity, action or decision ID when referring to the same case; do not create duplicate registers.
6. Never copy personal contact details, market observations or full operational records into the engineering repository merely to provide an example.

**Example:** If task decomposition is used to plan verification of a seed supplier, the supplier identity, licence evidence, contact history and verification outcome belong in the agricultural repository. The general task-decomposition pattern, reusable checklist design and evaluation lesson belong in Agentic AI Engineering. Cross-link the records.

## 5. Social media routing

The Agricultural Intelligence Network's Facebook and LinkedIn work belongs in the Agricultural Intelligence Ecosystem:
- page identity and profile information;
- editorial standards and post plans;
- agricultural research used in a publication;
- draft and published post references;
- audience questions, contributor leads and follow-up actions;
- corrections and publication history.

Move information into Agentic AI Engineering only when a genuine engineering task is being studied or developed, such as authorised social-data acquisition, publication workflow design, feedback classification, source traceability, human approval, privacy controls or evaluation. The engineering repository records the reusable capability and test; the agricultural repository retains the agricultural content, evidence and operational result.

Having a social account or publishing a post does not establish permission or technical access to collect platform data. Do not imply that social listening, automatic publishing or an integrated agent exists until it has been built and tested.

## 6. When repository updates are required

Update the owning repository when any of these occur:

- A lesson or subsection is completed and the learning continuation point changes.
- A project direction, scope, architecture, governance rule or responsibility is approved or changed.
- New evidence materially changes an investigation, entity, opportunity, action or decision.
- An action, outreach attempt, partner response or operational status changes in a way that must be continued later.
- A capability, tool, integration, workflow or experiment is actually assessed or tested and the result is useful for future work.
- A public post is published or corrected and its reference is needed for continuity.
- A reusable lesson emerges from practical application.

Do not update merely because a topic was mentioned. Distinguish proposed, approved, in progress, tested, validated, rejected and superseded states. Never describe a proposed capability as implemented or a lead as a verified opportunity.

## 7. Standard update sequence

For every material change:

1. **Classify:** engineering, agricultural, both or neither.
2. **Locate:** identify the existing canonical file, register or record; search before creating a new one.
3. **Preserve:** retain stable IDs, prior evidence, history and unresolved status.
4. **Write:** update the smallest appropriate set of files; do not rewrite unrelated documents.
5. **Cross-link:** add references only where the other project needs to understand the relationship.
6. **Log:** add a concise changelog entry for material project-state changes. Put detailed decisions in the appropriate decision log, not only in the changelog.
7. **Verify:** fetch the committed files and confirm that the content and links are correct.
8. **Report:** tell the user which repository and files changed, what remains uncommitted or unresolved, and the next continuation point when relevant.

A conversation message or draft is not a repository update. Never claim a change was committed until the GitHub operation succeeds and the result is verified.

## 8. File ownership and maintenance

- Agentic AI Engineering owns its curriculum, CURRENT_STATE.md, CONTINUATION_GUIDE.md, engineering decisions and engineering changelog.
- Agricultural Intelligence Ecosystem owns its agricultural registers, investigation records, editorial/publication records, operational decisions and agricultural changelog.
- The relationship document in Agentic AI Engineering is the canonical detailed explanation of the two-project boundary and update-routing protocol.
- The agricultural master architecture links to this protocol and states the agricultural side of the ownership rule.
- Top-level READMEs should link to the relationship/protocol; they should not duplicate the full rules.
- Update the relevant current-state file only when its actual state changes. Do not use a changelog as a substitute for current state.

## 9. Operating checklist for each work session

At the end of a work session involving material project work, ask:

- Did we complete a lesson? If yes, update Agentic AI Engineering.
- Did we discover or verify an agricultural fact, source, opportunity or action? If yes, update Agricultural Intelligence Ecosystem.
- Did we test a reusable engineering capability against agricultural work? If yes, update both with distinct records and cross-links.
- Did we approve a change in shared direction or governance? If yes, update both.
- Was there no durable change? Leave both repositories untouched.

This protocol is intended to reduce confusion and unnecessary documentation, not to force a GitHub commit after every conversation.
