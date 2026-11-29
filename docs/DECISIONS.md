# Decision Log

This file records decisions that shape the learning project. It is not a list of every idea discussed.

## D-001 — Use a structured 13-discipline curriculum

**Decision:** Organise the learning project into the 13 disciplines listed in [Curriculum](CURRICULUM.md).

**Reason:** The subject is broad and needs a stable structure that supports incremental learning and retrieval.

**Status:** Active.

## D-002 — Make Agentic Governance a dedicated and cross-cutting discipline

**Decision:** Include Agentic Governance and Self-Governing Systems as Discipline 8, while treating governance as relevant across the other disciplines.

**Reason:** Governance is not limited to a single agent or a single security feature. It concerns authority, shared rules, accountability, coordination and decision-making across the system.

**Status:** Active.

## D-003 — Keep the curriculum capability-led and technology-neutral

**Decision:** Do not select or investigate technologies merely because they are popular, advertised or mentioned during a lesson. Explore them in detail when a specific capability or design requirement makes them relevant.

**Reason:** The project should understand what needs to be achieved before selecting a means of achieving it. Avoid unnecessary complexity and premature implementation commitments.

**Status:** Active.

## D-004 — Defer detailed blockchain exploration unless a concrete need arises

**Decision:** Blockchain is not a separate required discipline or a mandatory layer in the agentic AI architecture. Revisit it only when a specific requirement calls for capabilities it provides and simpler alternatives are insufficient.

**Reason:** The project should not divert from its learning sequence or introduce technology without demonstrated need.

**Status:** Active.

## D-005 — Treat tools and platform recommendations as candidates, not requirements

**Decision:** Tool advertisements, recommendations and platform mentions do not automatically trigger detailed investigation or adoption. Assess them when the curriculum or a practical requirement makes the capability relevant.

**Reason:** Preserve focus and avoid tool-driven learning.

**Status:** Active.

## D-006 — Use the agricultural intelligence ecosystem as the recurring learning example

**Original decision:** Use specialised agricultural intelligence agents to illustrate architecture, roles, responsibility, autonomy and coordination.

**Reason:** A recurring example makes abstract engineering concepts easier to examine.

**Updated boundary:** Decision D-011 subsequently established agriculture as the first practical pilot path, not merely an illustrative classroom example. The agricultural intelligence programme remains a proposed practical direction whose requirements and capabilities must be validated; it is not a claim that a production system has already been built.

**Status:** Superseded by D-011, which governs the practical pilot and cross-sector transfer approach.

## D-007 — Different agents may require different autonomy levels

**Decision:** Assign autonomy according to each agent's responsibilities, reliability and potential consequences rather than giving every agent the same level.

**Reason:** Agents perform different functions and their actions carry different levels of risk.

**Status:** Active as a design principle. Example assignments in Chapter 5 are illustrative, not production settings.

## D-008 — Separate agent identity from its underlying model

**Decision:** Treat an agent's identity as distinct from the AI model powering it.

**Reason:** Multiple agents can use the same model while having different roles, configurations, permissions and memory; a model can also be changed without necessarily changing the agent's identity.

**Status:** Active learning principle introduced in Chapter 6.1.


## D-009 — Add an architecture-design synthesis chapter to Discipline 1

**Decision:** Add Chapter 8, From Requirements to Agent Architecture, as the final chapter of Discipline 1.

**Reason:** The existing seven chapters establish individual concepts and agent-level design elements, but the documented sequence does not yet teach a repeatable end-to-end method for determining whether an agent is appropriate and assembling the relevant concepts into a coherent architecture for a real problem.

**Scope boundary:** The chapter will synthesise existing material and address problem framing, requirements, capability mapping, high-level architecture selection, component boundaries and flows, autonomy and oversight integration, and architecture documentation/review. Detailed reasoning, context/memory, tools, execution loops, orchestration, security, governance, evaluation, infrastructure and continuous improvement remain in their assigned disciplines.

**Status:** Implemented. Chapter 8 is complete, and the final Discipline 1 review confirmed that it addresses the identified design-synthesis gap.


## D-010 — Establish a dedicated learning sequence for Reasoning and Planning

**Decision:** Define Discipline 2 as a ten-chapter learning sequence covering foundations, goal and problem formulation, reasoning and inference, problem representation, task decomposition, planning strategies and search, decision-making and action selection, uncertainty, plan validation and replanning.

**Reason:** Reasoning and planning are core agent capabilities that need structured treatment, distinct from the architecture decisions in Discipline 1 and the detailed execution, context, tools and orchestration concerns assigned to later disciplines.

**Scope boundary:** This discipline covers forming and revising plans, not executing tools, engineering persistent memory/retrieval, implementing runtime loops or coordinating work across multiple agents. Those responsibilities remain in their assigned disciplines.

**Status:** Active. Scope and sequence defined; Chapter 1.1 covered.


## D-011 — Integrate practical building and cross-sector transfer into the learning journey

**Decision:** Run Agentic AI Engineering as an integrated learning, solution-discovery, assembly, engineering, validation and sector-transfer journey rather than a theory-only curriculum. Agriculture is the first practical pilot path. When a capability or principle is validated there, assess its reuse in other sectors, including real estate, mining and healthcare, with sector-specific adaptation and independent validation.

**Operating cycle:** Identify a real problem; study relevant concepts; define requirements and capabilities; discover and evaluate existing solutions; assemble suitable capabilities; test the result; build only demonstrated gaps; document evidence and decisions; and assess transferability to other sectors.

**Build principle:** Reuse, integrate, partner or implement existing solutions when they adequately satisfy the need. Develop custom components only when a genuine capability gap or other clearly justified reason remains.

**Transfer boundary:** Reuse proven principles and suitable components, not unvalidated sector assumptions, data models, thresholds, permissions or decision rules. Healthcare and other high-consequence sectors require appropriate domain expertise, privacy and regulatory review, professional oversight and stronger validation.

**Reason:** The purpose is not merely to understand agentic AI concepts, but to use that understanding to assemble working capabilities and build only what is genuinely missing, while creating reusable methods across industries.

**Status:** Active.


## D-012 — Treat reusable procedural knowledge as a cross-cutting design capability

**Decision:** Before designing a new specialist agent for recurring work, assess whether an existing agent/runtime can perform it with a focused, reusable procedure (often packaged as a Skill), the necessary reference knowledge and authorised tools.

**Scope:** Reusable procedures are cross-cutting across the 13 disciplines, not a new fourteenth discipline. They package procedural expertise; they do not independently provide tool access, credentials, data, execution infrastructure, authority or governance.

**Agent-boundary rule:** Separate agents remain appropriate where distinct identity, permissions, security isolation, state, lifecycle, parallel execution or accountable responsibility are justified by requirements.

**Quality boundary:** Candidate procedures must be grounded in evidence, tested on representative tasks, reviewed for safety and security, versioned and maintained. A procedure is not a validated capability merely because it has been written or used once.

**Technology boundary:** This decision does not mandate Anthropic, the `SKILL.md` format, a particular runtime or a Skills platform. Compatibility and portability must be tested in each target environment.

**Reason:** Reusable procedural expertise can reduce duplicated instructions and unnecessary agent scaffolding while allowing specialist knowledge to be shared and maintained. The project should prefer the simplest architecture that satisfies demonstrated requirements.

**Status:** Active design principle; implementation remains unselected and unvalidated.


## D-013 — Treat web scraping as one option within source-first data acquisition

**Decision:** Treat web scraping as one method within the project's wider information-acquisition capability, not as the default method or a goal in itself. Select the source and required information first; then prefer a suitable documented API, official downloadable dataset, feed, export or approved integration. Consider permitted HTML scraping or browser-based acquisition only when structured routes are unavailable or materially insufficient.

**Quality boundary:** Preserve source identity, original location, retrieval time, publication/observation times where available, extraction method, original values, transformations, quality checks and evidence status. Successful extraction is not proof that the extracted claim is true.

**Governance boundary:** Review applicable access conditions, terms, licences, privacy and data-protection obligations, request limits and publisher instructions. Do not bypass access controls or treat `robots.txt` as a grant of permission. Escalate uncertain or higher-risk collection for review.

**Architecture boundary:** Scraping is primarily a data-acquisition capability implemented through tools/connectors. It may be scheduled by automation, used within a workflow, or invoked by an agent where appropriate; it is not itself an agent, Skill, workflow, automation platform or new discipline.

**Reason:** The project's mission depends on useful, traceable and reliable information, not on collecting the largest possible volume of web pages. The most suitable permitted interface should be used for each source, with extraction and evidence quality tested.

**Status:** Active design principle; no scraper, crawler or scraping platform has been selected or deployed.


## D-014 — Treat social platforms as governed intelligence sources and submission channels

**Decision:** Include social platforms within the project's wider information-acquisition strategy as potential sources of public announcements, market signals, business and sector activity, and voluntary information submissions. Use platform-approved APIs, authorised account integrations, approved research access, licensed providers or manual review as appropriate. Do not presume that public visibility grants a right to automate collection or reuse.

**Platform boundary:** Access rights and permitted purposes are platform-specific. Private messages, private groups, personal contact lists and account data must not be treated as open datasets. A business messaging integration receives information addressed to its authorised business account; it does not grant access to unrelated conversations. Platform research libraries may have institutional eligibility, controlled-environment, retention and download restrictions.

**Evidence boundary:** A post or message is a claim or observation, not proof of a quotation, transaction, supply relationship or market condition. Preserve provenance, time, content context, duplicate relationships and the project's four evidence categories. Corroborate before upgrading evidence status.

**Privacy boundary:** Apply purpose limitation, data minimisation, lawful basis, security, retention and accountability. Prefer market, organisation, product and event information over unnecessary personal-profile data. Provide suitable human review for consequential use.

**Resource boundary:** Evaluate approval requirements, API quotas, current pricing, data-use restrictions, coverage and representativeness before adopting a provider. For cost-sensitive discovery, start with a small manual or narrowly scoped test rather than broad continuous monitoring.

**Reason:** Social platforms can expose signals that formal datasets do not capture, but their content is uneven, self-selected and often unverified. The project needs a governed way to assess useful signals without confusing popularity, visibility or volume with reliable intelligence.

**Status:** Active design principle; no social listening provider, platform integration or automated collection pipeline has been selected or deployed.


## D-015 — Establish explicit project boundaries and learning transfer with Agricultural Ecosystem Intelligence

**Decision:** Treat Agricultural Ecosystem Intelligence as the first practical application and validation path for Agentic AI Engineering, while maintaining separate repositories, responsibilities and sources of truth.

**Engineering repository responsibility:** Preserve the 13-discipline curriculum, reusable engineering concepts and methods, architecture and governance principles, capability/tool assessments, experiments, evaluation results and transferable lessons.

**Agricultural repository responsibility:** Preserve agricultural programme scope, operational workstreams, sources and evidence, market observations, counterparties, opportunities, actions, outreach and agricultural decisions.

**Daily brief boundary:** The scheduled agricultural daily brief is the current human-supervised operating workflow and a source of practical requirements. Its existence does not establish that persistent memory, complete source/connector coverage, reliable record updates, independent verification or autonomous end-to-end execution have been engineered. These capabilities must be assessed and tested individually.

**Learning method:** Connect major concepts through theory, engineering application and agricultural practical validation. Extract reusable principles into this repository only when supported; keep sector-specific evidence and operational records in the agricultural repository. Track curriculum progress separately from agricultural operational progress.

**Reason:** This relationship makes the curriculum practical without confusing an operating brief with a completed system, duplicating operational records, or allowing one sector's assumptions to become universal engineering rules.

**Status:** Active.

## D-016 — Enable real-time capabilities only when justified

**Decision:** Design future systems so that selected information sources, events and operational workflows can support real-time or near-real-time updates when a demonstrated business or operational requirement justifies the added complexity, cost, infrastructure and operating responsibility.

**Freshness rule:** Select on-demand, scheduled/batch, near-real-time or continuous/streaming updates according to the freshness required by the specific decision. Do not treat real-time operation as a universal default or promise latency that has not been defined and measured.

**Justification requirements:** Before adopting a continuous or event-driven design, establish the affected decision, acceptable information age, change frequency, authorised source capability, access and reuse rights, reliability and reconciliation requirements, economics, fallback behaviour, human approval requirements and measurable success criteria.

**Engineering boundary:** Webhooks, event feeds, streaming APIs, polling, change detection, queues, retries, idempotency and monitoring are candidate mechanisms, not mandated technologies. Prefer the least complex existing capability that meets the requirement.

**Governance boundary:** Faster updates do not establish truth, remove the need for provenance and corroboration, or expand an agent's authority. Handle duplicates, delays, missing and reordered events, corrections, privacy, licensing, security and safe fallback explicitly.

**Current status:** Future architecture direction only. The agricultural daily brief remains a scheduled, human-supervised workflow. No real-time pipeline, webhook, streaming platform or always-on service has been selected or deployed.

**Reason:** Some future operational decisions may be harmed by stale information, while many others do not benefit enough from continuous updates to justify their cost and complexity. The system should be capable of becoming more time-responsive where evidence supports the need, without overengineering the whole project.

**Status:** Active conditional design principle; implementation deferred pending a validated use case.

## D-017 — Establish Agentic AI Engineering as a cross-sector foundation

**Decision:** Define Agentic AI Engineering as a cross-sector learning, research and engineering programme intended to develop a reusable foundation for designing, assembling, building where justified, governing, evaluating, operating and improving agentic AI systems across all sectors where validated needs exist. It is not an agriculture-only project.

**First pilot and sequence:** Agriculture is the first practical pilot and current execution focus. The immediate priority is to get the agricultural capability running and validate it. Once it is running and its reusable lessons are understood, apply the same shared engineering foundation to other sectors, one justified use case or sector at a time.

**Shared foundation:** Preserve and reuse the 13-discipline curriculum, engineering methods, architecture principles, governance patterns, reusable capabilities and validated lessons. The intention is to avoid rebuilding the common engineering foundation from zero for every industry.

**Sector adaptation:** Reuse does not mean copying one implementation unchanged. Each sector requires its own problem discovery, entities and domain model, data sources, evidence standards, workflows, user and professional roles, regulations, privacy and safety controls, risk assessment, permissions and independent acceptance testing.

**Scope examples:** Agriculture, healthcare, real estate, mining, manufacturing, energy, finance, commerce, logistics, education, public services and other domains are within the intended scope where real needs and feasible opportunities justify work. The list is illustrative, not a commitment to build for every sector.

**Boundary:** This decision does not promise one universal agent platform, data model, workflow or control scheme for all industries. It establishes a reusable engineering foundation with sector-specific adaptations. High-consequence domains require relevant expertise and stronger domain-specific validation.

**Reason:** The purpose of the engineering project is to develop transferable competence and capabilities, not to solve only one industry's problems. Agriculture provides the first practical environment for grounding and testing the foundation before expanding.

**Status:** Active project-scope decision.


## D-018 — Treat social publishing as the agricultural pilot's public distribution layer

**Decision:** The Agricultural Intelligence Ecosystem will use **Agricultural Intelligence Network** as its public-facing identity, with Facebook and LinkedIn as the initial distribution and audience-development channels. The initial editorial approach is investigative, intelligence-led and posts-first. Reports, maps, diagrams, charts, photographs, audio, documentary features and video may be used when they serve a specific communication need; video is not a current requirement.

**Project boundary:** This is a public communication and relationship-development layer within the agricultural programme. It does not replace the agricultural research, evidence, opportunity, action and decision system. It does not create a third project repository. The agricultural repository owns the editorial strategy, agricultural source/evidence records, investigation outcomes and publication references. This engineering repository owns only reusable engineering principles, capability requirements, experiments and lessons that emerge from that work.

**Platform boundary:** Facebook and LinkedIn are distribution channels and may also expose public signals or voluntary contributions. Publishing access does not imply collection access. Platform terms, privacy, licensing, source provenance and evidence standards apply. Audience responses are leads until verified; engagement metrics are not proof of demand or commercial value.

**Engineering boundary:** Research-to-publication workflows may create future requirements for human review, approval, attribution, privacy and copyright checks, feedback capture, correction handling and traceability. Do not select or build a publishing automation, social listening pipeline or agent unless a demonstrated requirement justifies it.

**Reason:** Public channels can make investigations discoverable and create a wider network of contributors and potential beneficiaries, while preserving the agricultural intelligence system as the source of truth. Keeping the engineering and agricultural repositories separate avoids duplicate records and keeps reusable engineering knowledge distinct from sector-specific operations.

**Status:** Active direction; account creation, platform configuration, publishing cadence and automation are not assumed complete.
