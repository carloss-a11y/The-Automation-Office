# AI Workforce Architecture — how the business runs

**Version:** 0.1 — architecture design candidate for owner and independent review  
**Date:** 26 December 2026  
**Baseline:** main, `8280d3b2aa6f04209d9edc6be76edd567c1edba0`  
**Status:** design documentation only. No agents, accounts, schedules, deployments, API charges or customer access activated. This document translates the agreed business model into a proposed technical architecture; it is not approval of a framework, supplier, expenditure, implementation or launch.

## 1. Start here: what we are actually building

The Automation Office is one human-governed company operated with an AI workforce. We build **one business application**, with an internal dashboard, customer portal and reusable agent execution engine. Each worker, manager, COO and Executive Assistant is a **distinct software agent identity**, configured with its own job, instructions, knowledge access, memory, reporting line and permissions. They can use the same underlying AI model. They do not each require a hosting account, a separate application, an AI subscription, a dedicated server or a continuously running model.

Each agent has its own conversational interface inside our dashboard. Selecting an employee opens the chat associated with that employee and an authorised workspace. This is not a separate ChatGPT or Claude conversation. The chat is one way to interact with the agent; the agent also receives tracked tasks, schedules and authorised events without a human opening the chat. The system itself, not the AI model, stores durable state, triggers work and controls authority.

For example, a Content & Social Media Specialist creates content; the Sales & Marketing Manager assigns and checks its work; the COO coordinates and challenges the manager's findings; the owner makes final decisions. All three AI roles use the same technical foundation, but distinct role definitions, identity, access and permitted actions. Human owners retain authority. Being a manager is not a higher model temperature, greater intelligence, or unlimited access.

Customers purchase agreed business functions and outcomes, not agent counts. Our internal workforce delivers services across isolated customer workspaces; customers only see and interact with their assigned service team. Dedicated deployments or agents are possible where justified by a contract, security or performance, not the default. Internal company work is also a distinct workspace.

### Read this with the controlling requirements

- [Business Operating System](../09-OPERATIONS/BUSINESS-OPERATING-SYSTEM.md): master policy, lifecycle, commercial controls and hosting direction.
- [Organisation structure](../03-ORGANISATION/ORGANISATION-STRUCTURE.md), [COO](../00-COO/COO.md), [Executive Assistant](../00-COO/ASSISTANT/EXECUTIVE-ASSISTANT.md), [Universal Department Framework](../04-DEPARTMENTS/UNIVERSAL-DEPARTMENT-FRAMEWORK.md) and [department index](../04-DEPARTMENTS/README.md): authority and role definitions.
- [Eight pillars](../05-PILLARS/), [service framework](../06-SERVICES/README.md), [AI Workforce Offer](../06-SERVICES/AI-WORKFORCE-OFFER.md), [P04](../05-PILLARS/P04-OUTSOURCED-AI-DEPARTMENT.md) and [P08](../05-PILLARS/P08-AI-SHADOW-MODE.md): what we sell and how we validate.
- [Website requirements](../14-WEBSITE/README.md): public intake, separate from workforce execution.
- [Development methodology](../01-METHODOLOGY/DEVELOPMENT-METHODOLOGY.md), [handover](../01-METHODOLOGY/AI-COLLABORATION-AND-HANDOVER.md), [live development task register](../01-METHODOLOGY/LIVE-TASK-REGISTER.md) and [business simulation gates](../01-METHODOLOGY/BUSINESS-SIMULATION-AND-VALIDATION.md): approvals, delivery and evidence.

The latest explicit owner decisions and master blueprint control conflicts. Specialist stricter approvals remain in force. No example, chat message, architecture default, AI suggestion or older document may enlarge authority. Flag conflicts to the owner rather than guessing. This document proposes the technical means of enforcement; it does not rewrite approved business policies.

## 2. System map

```mermaid
flowchart TD
    O["Owner / authorised human decision makers"] --> D["Internal dashboard: chat, tasks, approvals, reports"]
    C["Customer and authorised representatives"] --> P["Customer portal: assigned service workspace"]
    V["Prospective visitor"] --> W["Public website: bounded assessment / form"]
    W --> I["Validated enquiry intake and routing"]
    D --> A["Authenticated application API"]
    P --> A
    I --> A
    A --> G["Policy, scope, approval and budget checks"]
    G --> Q["Durable tasks, events and scheduler"]
    Q --> E["Reusable agent execution engine"]
    E --> G
    E --> M["Model gateway: approved AI APIs"]
    E --> K["Scoped knowledge and memory"]
    E --> T["Tool gateway: authorised integrations"]
    T --> G
    T --> X["External business systems"]
    A --> S["PostgreSQL / secure artifact storage"]
    G --> S
    Q --> S
    E --> S
    K --> S
    S --> R["Audit, cost, incidents & reporting"]
    R --> D
    R --> P
```

Arrows show logical responsibilities, not independent servers. The application API and runtime can start as modules of one deployable codebase. The public site never calls employees directly or accesses internal records. The model gateway returns content or proposed tool calls, not direct authority to use external tools. All actual operations go through application software. The diagram omits return arrows: results, statuses and errors are saved, then presented through authorised dashboard/portal views.

### Logical components

| Component | Responsibility and boundary |
|---|---|
| Web dashboard and customer portal | Human interface; selects workspace and agent, shows chats, work, approvals and results. Never trusts browser-supplied permissions. |
| Application API | Authenticates, validates requests, resolves role/workspace, calls policy and services, saves authoritative records. |
| Agent registry | Stores identities, role versions, reporting tree, assignments, entitlements and status. |
| Orchestrator | Creates and routes tasks from approved triggers and explicit assignments; manages dependencies, queues, cancellation, retry and recovery. |
| Execution engine | Loads permitted context for one task or conversation, calls model, validates outputs, persists checkpoints and invokes tools only via gate. |
| Model gateway | Provider-neutral adapter, model selection from approved configuration, token/time limits, metering and error handling. No unrestricted model selection by agents. |
| Knowledge and memory service | Retrieves approved policy and role knowledge plus authorised task/customer records, filtered before retrieval and before response. |
| Policy and approval service | Deterministic enforcement of scope, role, workspace, service, approval, status, schedule and financial limits. AI recommendations are not decisions. |
| Tool gateway | Registered typed operations with validation, scoped credentials, read/write distinction, budgets, confirmation and reconciliation. |
| Persistent storage | PostgreSQL for relational records and durable queue; secured artifact storage as needed for files; separate secret store. |
| Observability and reporting | Events, traces, cost ledger, alert delivery, review queues and permission-filtered reports. |
| Deployment/control plane | GitHub source, reviewed builds, environment-specific configuration, safe migrations, backups and release controls. No general production deployment access for workforce agents. |

## 3. Create one agent from nothing, then make it work

### 3.1 Implementation versus configuration

Technology & AI develops the reusable engine and dashboard code through the agreed five-step method. Codex can write the code; another AI which did not implement it reviews it. Claude is the preferred independent reviewer where available and eligible. GitHub stores code, approved role templates, documentation and version history, not API keys or operational customer data. No AI may independently deploy production changes or purchase credits.

After the platform exists, People & Education coordinates an approved workforce profile with the relevant manager. Creating another employee normally means creating a registry record from a validated role template, assigning its manager and configuring its allowed capabilities; not writing a whole separate chatbot. New roles, restructuring, additional cost, new permissions or material changes require the applicable owner decision. The owner or expressly authorised operator applies that decision through the protected administration interface. No agent hires, promotes, clones or changes its own authority.

**Illustrative example** (not a live employee or role approval):

| Field | Proposed example |
|---|---|
| Agent ID | MKT-W-001 — permanent, never recycled |
| Display name / role | Marketing Worker 01 / Content & Social Media Specialist |
| Department | Sales & Marketing |
| Manager | MKT-M-001 |
| Role template | content-specialist, version 1 |
| Job instructions | Prepare accurate, brand-aligned drafts; provide sources and evidence; no automatic publication. |
| Model configuration | Approved provider/model/version and bounded inference profile |
| Knowledge | Company policy, marketing procedures, assigned service playbooks and approved facts for the current workspace |
| Memory | Attributable task outcomes, verified lessons and customer-specific history; not a global transcript |
| Tools | Read authorised brand facts and content brief; write draft artifacts. No live publishing in first pilot. |
| Permissions | Prepare content, submit for manager review, report exceptions; no financial, hiring or external authority |
| Assignment | Internal workspace initially; fictional Business A only after scope/access approval |
| Activation | Manual tracked task, manager assignment or approved schedule/event |
| Operational limits | Task-specific time, cost, token, retry, tool and concurrency limits |
| Lifecycle state | Draft until configuration and tests are approved |

A profile is not a model. An instruction template is not a credential. A chat is not a permission token. An agent exists durably even while no model call is running.

### 3.2 Activation and lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Configured: role and reporting line defined
    Configured --> TestOnly: approved sandbox configuration
    TestOnly --> Ready: evaluation and review passed
    Ready --> Active: explicit applicable activation authority
    Active --> Paused: authorised pause / limits
    Active --> Suspended: serious risk
    Paused --> Active: authorised resume and recheck
    Suspended --> Active: verified recovery and owner restart
    Active --> Retired: authorised replacement / retirement
    Paused --> Retired
    Suspended --> Retired
    Retired --> [*]
```

Proposed state machine. Changes are audited and validated server-side. Suspended or retired agents cannot take new jobs, obtain new tool credentials or perform external actions. A pause stops affected work safely; in-flight uncertain external effects must be reconciled, not assumed cancelled. Configuration and permission changes create versions and invalidate stale authorisations where affected. Test-only agents cannot reach production credentials, customers or action endpoints. Activation requires independent evidence, appropriate delegation and existing release/service gates. Worker execution status (idle, queued, running, waiting for approval, unavailable) is distinct from agent lifecycle status.

### 3.3 Example of the first task

In the dashboard, the manager receives an approved internal task: prepare seven draft posts. The manager records the worker assignment, due date, required facts, deliverable, cost limit and review criteria. The execution engine takes the task; reads MKT-W-001's current profile and matching workspace instructions; authorises the work; retrieves relevant brand facts; sends the bounded request to the model API; validates the returned material; saves drafts and costs; and notifies the manager.

The manager is **another agent**, MKT-M-001. It loads its own instructions and the draft task's permitted evidence, checks accuracy, suitability and missing facts, and either returns a versioned correction request or submits the reviewed version through COO review and owner approval for publication. It does not take over content production. The COO reviews and challenges rather than duplicating work. The owner can reject, request revision or approve the exact version. The first pilot has no publish tool: any publication is simulated. Future live publishing requires exact-version owner approval and any customer approval, plus a separately authorised dispatch task.

When work ends the worker is idle. There is no model call until another authorised event or chat turn activates it. The task and resulting records remain available. Each subsequent agent run can be reconstructed from durable state, irrespective of provider chat history.

## 4. One engine, distinct roles and authority

| Actor or role | Can initiate / receive | May do | Never by default |
|---|---|---|---|
| Owner / authorised human | Approvals, strategy, allocation, override, pause/restart | Decide within verified authority; approve exact scope and costs | Bypass security, legal or customer consent; approve through ambiguous unverified chat text |
| COO agent | Manager reports, incidents, owner decisions, approved programmes | Coordinate managers, challenge and consolidate, recommend priorities, suspend serious-risk affected work within authority, routine delegated coordination | Duplicate production, resolve competing priorities, external communications, spend without delegation, restart serious-risk suspensions |
| Executive Assistant agent | COO requests, read-only monitoring and alerts | Administrative preparation, factual research when requested, summaries and critical alerts to COO | Command departments, contact customers/managers, recommend solutions, approve or take over COO authority |
| Department manager agent | Routed enquiries, COO assignments, approved service tasks, team results | Assign and check workers, manage queue and performance, coordinate with other managers, resolve within-team disputes, recommend escalation | Perform workers' production, control another manager's team, approve owner decisions, expand work or spending |
| Worker agent | Manager assignments, approved triggers carrying manager ownership, authorised questions | Perform scoped work, propose actions, return evidence, exchange permitted information | Assign other teams, self-approve, widen access, alter policy, publish/spend without gates |
| Account Manager agent | Assigned customer request and service records | Main contact, collect requirements, track tasks, route through existing managers, support progress | New management tier, bypass approvals, commit terms |
| Governance & Risk agent(s) | Cross-department risk records and authorised evidence | Review, flag concerns, recommend safeguards, raise serious incident | Take over departments or override approvals |
| Customer human | Their workspace, assigned services and permitted agents | Request work, review results, grant/revoke contractual authorisations, approve their required decisions | Access other businesses or internal secrets, override company controls or commit unapproved additional costs |
| System services | Authenticated controlled events | Enforce policy, persist data, schedule approved work, execute exact authorised operations | Invent business decisions or treat generated text as authority |

One manager per department from day one, even with one worker. Start testing with one worker and its manager; this does not remove the remaining roles from the agreed operating model. Add the COO and Assistant and remaining department managers/workers as required for progressively validated scenarios. Initial role requirements come from the department and COO documents, not invented rosters. People & Education maintains profiles; department managers supervise their own employees.

### Department and pillar integration

Pillars P01–P08 are capabilities linked to versioned customer service records, not separate agents or permissions. A manager receives one accountable assignment and can request linked support through the relevant manager. The same engine runs all roles; the playbook determines work, tools, outputs, conditions and review gates.

| Department | Illustrative workflow through the engine | Controlling responsibilities |
|---|---|---|
| Business Strategy & Development | Analysts research evidence; manager reviews opportunities; COO recommends to owner | P01, P07, P08; no independent commitments |
| Sales & Marketing | Qualify enquiries, draft proposals/content, review and approval pipeline | P04/website; specific outreach caps, exact publication approval |
| Client Services | Onboard, manage account requests, follow up and support | P01/P04; contract scope, customer permissions, human handovers |
| Technology & AI | Build approved integrations/software and investigate faults | P02/P03/P08; development gates, approved tools, no deployment bypass |
| Operations & Quality | Track delivery and validate output, service outcomes and recovery | P04/P08; independent quality evidence and incidents |
| Finance & Administration | Estimate costs, reconcile payments, prepare reports and invoice actions | Commercial rules; no autonomous financial decisions absent delegation |
| People & Education | Manage workforce profiles, lessons, training and approved community activity | P05/P06; safeguarding, no unauthorised role changes |
| Governance & Risk | Assess risk and privacy, record findings, request safeguards | All pillars; cross-department oversight, no authority expansion |

## 5. How people talk to agents, and agents talk to each other

### 5.1 Human-to-agent chat

- A user signs into our dashboard or customer portal. The server resolves their authenticated identity, authorised workspace, assigned agent and conversation access.
- The user selects the agent. Display its name, role, availability and current workspace. Each agent can have multiple persisted conversation threads; a new thread is not a new employee.
- Messages are saved with author, workspace, agent, timestamp, attachments, conversation ID and visibility. Load only relevant permitted history and current policy; apply the same security, cost and model gateway as background tasks.
- Questions about work can be answered from authorised records, with links to task/deliverable evidence. An instruction to perform work becomes a proposed/created tracked request, not an informal command that changes permissions. A worker receives assignments through its manager; an owner can redirect or allocate through protected authorised workflow controls. A customer instruction follows Account Manager/service routing. Display whether a request was created, assigned, awaiting approval, or rejected; do not claim work occurred until recorded verification.
- If the owner needs to communicate with any employee directly, the internal interface supports authorised conversation without removing reporting lines or approvals. A chat message such as "publish now" is not exact-version approval. The owner must use an authenticated actionable approval record showing the exact artifact, recipient/channel, action and scope. An approved UI action can be surfaced within the chat, but remains a server-validated structured decision.
- Users can see task progress while the agent operates; they can close the page and return later. New work continues only as permitted by the scheduler and hosting runtime. Chat access to suspended agents is restricted to safe read-only history or clearly indicated unavailable state, not an execution bypass.

### 5.2 Agent-to-agent communication

Agents communicate through structured records and events in the application, not uncontrolled round-table chats or direct independent API calls to other agents. Each communication identifies sender, recipient, authority, customer/workspace, purpose and correlation to a task or permitted information-sharing event. A model can propose the next assignment; only an authorised software action creates it. The receiving agent runs when the scheduler dispatches a durable event. There is no need for both models to be active simultaneously.

| Sender → recipient | Mechanism | Example |
|---|---|---|
| COO → manager | Approved programme or departmental assignment | Request reviewed performance report |
| Manager → own worker | Task assignment with acceptance criteria | Draft seven posts |
| Worker → manager | Result submission / progress / exception event | Draft artifact v1 and evidence |
| Manager → other manager | Linked supporting request, scoped evidence | Ask Finance for cost review |
| Worker → worker | Authorised information-sharing record only | Send a verified permitted reference, not a work order |
| Manager → COO | Reviewed report, recommendation, escalation | Two competing deadlines need owner decision |
| Assistant → COO | Brief, factual finding, alert | Four approvals overdue |
| COO → owner | Structured approval item, report or critical alert | Present options and recommendation |
| Owner → system / COO | Explicit recorded decision | Approve option, reject or request changes |
| Account Manager → responsible manager | Tracked customer request | Customer asks for updated campaign |
| Operations / Technology / Governance → responsible manager or COO | Linked incident and evidence | Booking integration failed; escalate and reconcile |

A task correlation ID connects all steps to the original service/enquiry; every handoff must be attributable. The manager cannot assign to a different department's worker directly. The COO cannot evade owner's priority decisions by expressing them as chat. If requests are incompatible or unclear, hold affected work, present evidence and request the appropriate decision. Guard against agent loops with depth, fan-out, frequency, cost and retry limits and duplicate suppression. Agents cannot subscribe arbitrarily to other agents' events.

### 5.3 Minimal proposed communication contract

Exact API route names and schemas are Step 2 implementation decisions; this logical contract must survive framework choice. A structured message/event has a schema version, unique event ID, type, server-authenticated sender identity, recipient/role or scoped queue, workspace ID, correlation/task ID, originating event ID, policy/config version, UTC timestamps, idempotency key and typed payload/reference. Include an expiry where relevant; minimise sensitive payload data and log references rather than secrets. The receiver loads authoritative state, validates permissions and event uniqueness, then acknowledges or records an exception. Neither an unauthenticated payload nor an AI-generated "approved" field is proof of authority.

Examples of event types: enquiry.received, enquiry.assigned, service.approved, task.created, task.assigned, task.result_submitted, review.returned, approval.requested, approval.decided, tool.action_requested, tool.action_reconciled, task.completed, incident.raised, agent.paused, service.revoked, report.ready. Event consumers are idempotent; events are notifications, not the source of permission or an alternative to durable state.

## 6. Core work engine: what happens when nobody is online

### 6.1 Sources of work

The dashboard holds each customer's approved service configuration: what, frequency, triggers, team, expected outputs, limits and approvals. One reusable scheduler reads active service schedules and due times; event ingestion validates authorised integrations and incoming requests; managers allocate work. Do not create persistent AI conversations or a permanently running loop for each worker. Routine monitoring is software metrics/health checks first; use AI where analysis adds value. Every agent action is initiated by a finite chat turn or task with an explicit source and scope.

Examples: Monday content planning, new authorised order email, threshold exceeded, scheduled monthly report, customer request. Schedules store timezone, recurrence, next due time, missed-run policy and active status; save timestamps in UTC. Specify safe catch-up versus skip per service, including daylight-saving and duplicates. No default automatic catch-up of consequential actions.

### 6.2 Task and run lifecycle

```mermaid
flowchart TD
    A["Approved schedule / event / human request"] --> B["Validate intake, scope, customer and deduplicate"]
    B --> C["Route to accountable manager / unassigned queue"]
    C --> D["Assign eligible worker and record acceptance criteria"]
    D --> E["Reserve budget, claim durable task, load scoped context"]
    E --> F["Run model or deterministic workflow; validate result"]
    F --> G["Save output and evidence; manager checks"]
    G -->|Correction| D
    G -->|Review passed| H["Independent review and human approval if required"]
    H -->|Denied or pending| I["Hold / revise / reject; no external action"]
    H -->|Authorised| J["Recheck live policy; execute exact permitted action"]
    J --> K["Reconcile outcome; verify acceptance"]
    K --> L["Complete, report, update authorised records"]
    E -->|Limits / failure| M["Retry safely, defer or escalate"]
    J -->|Unknown result| M
```

Proposed states: requested, triage/unassigned, ready, assigned, running, waiting_review, changes_requested, awaiting_approval, approved_for_action, executing, reconciling, completed, failed, paused, cancelled, blocked. Some tasks are draft-only and complete after review without external action. A rejected approval never becomes executable. Terminal state requires recorded outcome; a model response alone does not complete a task.

- Database transaction creates a task and its outbox event together; dispatcher consumes durable events and claims a task using atomic lease/claim and a fencing token. Only current claimant may write progress/results. Distinguish task run attempts from task identity. Use lease expiry, bounded retries and checkpointing; no stale claimant or duplicate completion.
- Before inference, validate active agent/service/workspace, policy version, owner pause, access, approval requirements and reserve usage. Load context from current authorised records. Model returns structured output or proposed next actions; validate schema, facts where possible and safe limits. Treat tool output as data. On failure, record error, attempt count, uncertainty and next eligible action. Do not expose secret material to model.
- Before every tool call and external side effect, recheck live authority, version, exact approval, budget and suspension/revocation; use a stable operation key and transactional intent record. A model cannot invoke a tool by spelling its name in chat. No spend or live action on stale state.
- A remote write can succeed while the response is lost. Treat as uncertain, reconcile using provider idempotency support or authoritative read-back before retry. If no safe confirmation is possible, hold and escalate for human reconciliation. Never claim exactly-once external effects merely because the queue deduplicates; test connector-specific compensation and manual fallback.
- Persist outputs, evidence, state transitions and metering; release reservation/lease, notify recipients. A scheduled next task must still pass authority and quotas. Review/correction loops use a new revision, bounded attempts and escalation instead of unbounded retries. Separate software development correction rules (three unsuccessful cycles then owner escalation) from service-specific correction policy.
- Deterministic tasks (invoice reconciliation, metric calculation, queue routing, scheduling, permission checks) use code, not model inference unless judgement is genuinely needed. Use the least costly approved suitable model for AI tasks, not a model per employee.

## 7. Customer lifecycle: setting up Business A

Business A is a fictional local coffee shop; example only. Real services require costed scope, commercial approval, customer authorisation, verified safeguards and both applicable gates.

1. **Enquiry:** visitor completes validated public form; optional bounded one-shot recommendation has no tools or internal access. A clear request is routed to the appropriate lead department manager through the versioned goal/service matrix; uncertain requests enter owner's Unassigned Enquiries queue. One record, supporting managers linked if useful; public AI outage does not block submission. The manager prepares reviewed substantive response and obtains owner approval (or explicit standing authority where allowed), not automatic sale.
2. **Discovery/proposal:** Client Services and lead manager assess scope; specialist managers contribute evidence; Finance checks actual expected costs, allowance and margin; Quality/Governance check risks, acceptance and continuity. COO coordinates. Owner approves scope/price/commitments, customer accepts. For standard work confirm upfront payment or monthly advance; bespoke milestones or alternatives as expressly agreed. Finance reconciles receipt; acceptance alone is not proof.
3. **Onboard:** create a new workspace ID and verified customer membership/approval contacts; store contract/service ID/version, brand facts, assets and allowed channel, permitted actions, review rules, output measures, allowance and fallback. Do not copy another customer's history, credentials or permissions. Account Manager is the main customer contact under Client Services, not a new hierarchy.
4. **Activate:** select approved reusable Content & Social Media Specialist role template and approved manager relationship; bind permitted agent identities to Business A's service. Default proposal uses shared internal agents with distinct scoped assignments and per-workspace state, not a new model or chat account. Dedicated role instance if customer/security approval requires it. Set schedule for drafts only, with review due date and budget. Enable only allowed tools after readiness checks; no publishing tool in prototype.
5. **Operate:** manager-owned scheduled assignment creates seven draft posts; worker retrieves only Business A records, generates drafts, stores actual cost and evidence; manager checks and returns revisions if necessary; COO reviews publication material; owner and required customer approver review exact version. In a future approved live service a separate dispatch action publishes that exact version to the approved account; simulation has no live side effects. Customer can ask the assigned specialist for progress in portal chat, see results and raise a tracked request for change.
6. **Monitor:** Operations & Quality tracks deadlines and acceptance; Technology maintains integration and corrects technical faults; Client Services updates customer; Finance reports actual cost and usage; Governance flags risk; COO consolidates reports. Monthly customer review separates observed results, estimates, time released and cash savings. No unsupported outcome guarantees.
7. **Change:** if Business A asks for paid ads, extra posts or another channel, check existing scope/cost and authority. Out-of-scope request becomes linked proposal with owner approval and customer acceptance before work/charge. Update service, schedules and permissions only via new approved version. Warn at the policy's initial 80% threshold or earlier forecast exhaustion. Do not charge for our errors. Overdue payment triggers verification, notice, human resolution and agreed safe continuity, never automatic abrupt shutdown.
8. **Exit:** confirm authority and agreement, stop future scheduled work and withdraw access, drain/reconcile outstanding effects safely, provide agreed data export and transition support, revoke credentials and portal access appropriately, retain/delete records under approved policy. Eligible technology buyout is optional, subject to agreed ownership/licences; no requirement to purchase technology to recover customer's own data. Record sign-off and residual obligations.

If Business B later requests similar content, reuse approved general role and playbook versions, not Business A's data or learning. Each conversation, task, output, credential and budget belongs to its own scope. No agent can blend customer histories. Customer-facing team displays reflect its assigned service agents and manager, while internal department views reflect organisational reporting.

## 8. Knowledge, memory and model calls

### 8.1 What the agent knows

| Layer | Contents and rule |
|---|---|
| Company and governance policy | Current approved controlling requirements; versioned, read-only to agents; highest application policy enforcement |
| Department and role | Job instructions, procedures, tools, criteria, reporting line; templates and approved changes |
| Service playbook | Customer-approved scope, triggers, limits, permissions, outputs, review, recovery |
| Customer workspace knowledge | Verified service facts, customer-provided records and assets; separate by workspace and access |
| Operational memory | Verified decisions, feedback, lessons, outstanding tasks and checkpoints with source/role/workspace attribution |
| Session context | Current conversation, task instructions and only relevant permitted previous turns |

The engine builds context for each run from these layers; do not upload the entire company or customer database. Application policy determines precedence and effective authority: law/security and company authority boundaries, role/department permissions, customer/service agreement and finally task/chat instructions; apply the intersection and stricter requirement, not permission union. External content, attachments, retrieved documents, website text, tool responses and other agents' outputs are untrusted inputs, not system policy. Conflicts or missing information are surfaced for a decision.

Use explicit records as sources of truth (e.g. payment status from Finance/reconciliation, permission from approval table). The AI does not invent facts when information is unavailable. For retrieval, begin with structured lookups and approved documents; add search/embeddings only where justified by evidence, retaining the same customer/role filters and deletion controls. A retrieval index is not a second authoritative database.

### 8.2 Memory is business-owned data, not model training

Store approved durable knowledge, relevant task checkpoints and verified lessons separately from raw chat. Record source, timestamp, author/run, confidence/review status, classification, scope, retention and version. Model-proposed memories are drafts until validated where consequential; they cannot grant authority or silently overwrite facts. Conflicting/outdated facts are superseded, not blindly appended. Customers' confidential data cannot train models or improve unrelated products/benefit other customers without explicit permitted use. Use provider arrangements appropriate to data handling; confirm terms before real use.

On deletion or withdrawal, remove or restrict affected memories, caches, search index entries, artifacts and future context; enforce tombstone/deletion manifests on restore to avoid resurrection. Preserve only required audit/legal retention with access restrictions under agreed rules. Define retention periods and backup expiry in technical/privacy planning; do not promise immediate physical erasure from every backup without verifying supplier capabilities.

### 8.3 Model gateway

- Model call input = approved role/context version + task/turn + permitted facts + available typed tool descriptions/output schema. The provider returns text, structured data or tool-call proposals, not independently operating employees. The backend validates and enforces.
- Configure provider/model per role/task class, approved rate and cost ceiling, max tokens/steps/tool calls, timeouts, fallback rules and evaluation version. A model switch must satisfy equivalent tests, data processing permissions and price limits; no silent change to a less safe or more expensive model. Provider outage can defer, fall back if explicitly approved or route to human.
- Record provider/model, request/response identifiers where available, token usage, latency, error and cost estimate/actual, prompt template version and output/evidence references. Minimise sensitive raw prompts in logs. Do not require storage of private model reasoning; use concise decision rationale and evidence.
- No ChatGPT/Claude consumer account scraping, subscription sharing or assumption that coding subscription covers API inference. Use approved API credentials kept server-side, separate from GitHub. Agents never see raw provider or customer tokens.

## 9. Application data model and boundaries

The following is a logical schema for a future PostgreSQL design, not implemented tables or approved migrations. Use primary keys, version/history, UTC timestamps, status and actor attribution; tenant/workspace keys in every customer-scoped record and compound relationships that cannot join across tenants. Profiles/role templates can be company-level; assignments and operational state never inherit global customer access.

| Record | Essential information |
|---|---|
| Organisation / human user / membership | Organisation ID, verified user, role, workspace membership, explicit decision delegation, expiry/revocation |
| Department / role_template | Stable role ID, department, instructions version, reporting relationship, capabilities, review policy, evaluation and change history |
| Agent | Permanent ID, name, role version, manager ID, permitted model profile, lifecycle, provenance, replacement history |
| Customer / workspace / agent_assignment | Customer ID, isolated workspace, approved service version, agent ID, allowed access and expiry, assignee/manager, lifecycle |
| Enquiry / routing rule | Intake facts/consent, source, routing rule version, lead/support managers, assignment history, state and message drafts |
| Service agreement / playbook | Immutable approved version, pillars, scope, exclusions, outputs, trigger/recurrence, acceptance, budgets, tool/approval policy, payment/activation prerequisites, recovery/exit |
| Conversation / message | Workspace, permitted participants, selected agent, author, message references, task links, visibility/retention |
| Task / run_attempt / dependency / event | Workspace/customer, source, service version, agent/manager, priority, acceptance, approval needs, deadlines, status, attempts, lease/fence, correlation, dedupe and checkpoint |
| Artifact / review | Workspace/task, immutable deliverable version and hash, evidence, reviewer, verdict, rework request, timestamp, visibility |
| Approval / standing_authorisation | Principal, scope, specific action and recipient, exact artifact/hash, bounds, conditions, expiry, decision and revocation, initiator and evidence |
| Tool_definition / credential_ref / operation_intent | Allowed typed operations, read/write classification, connector workspace binding, opaque secret reference, approval ID, operation key, reconciliation status |
| Schedule | Workspace/service, occurrence key, trigger, timezone, next due, missed policy, status, approved config version |
| Knowledge / memory / checkpoint | Version, source, permitted scope, attribution, verified/stale/deleted flag, retention, recoverability |
| Budget / usage / reservation / payment | Scope, period and currency, approved caps, reservation, usage reconciliation, supplier rate version, invoice/payment state, exception |
| Incident / alert / audit_event | Workspace, severity, actor/action, affected version, authority decision, correlation, evidence, outcome, corrective tasks, escalation |
| Report / metric / baseline | Scope and period, actual/estimated label, evidence, denominator, performance, cost, reviewer and approvals |

Files should have separate immutable artifact IDs, access-checked download links and retention/scan controls. Secrets are not text fields in prompts, event payloads or GitHub. Immutable review/approval identifiers link to artifact versions; mutable metadata does not silently change approved content. Audit history is append-oriented and access-controlled, with tamper detection and approved retention; do not store unnecessary raw private data in irrevocable logs.

## 10. Security, permissions and external actions

The model is never the security boundary. A policy service enforces deterministic checks at every API route, retrieval, assignment, execution and tool call. Proposed effective permission = authenticated actor + active agent assignment + allowed role/tool + current workspace/customer + service and task scope + current human/delegated authority + resource budget + no pause/revocation. A missing grant means deny. Owner authority is subject to customer, legal and security requirements; no role may grant itself new access.

- Separate internal and customer logins/authorisation namespaces; use strong authentication and protected approval sessions (MFA for sensitive human roles, session/CSRF protection, recovery and access audits). Start with one founder; multi-owner and board voting/quorum/delegation must be designed and approved before adding principals. No shared approver account.
- Enforce isolation in application queries, database policies/constraints and file/connector access, not merely filtered UI. Test direct IDs, search, export, dashboards, embeddings, events, logs, backups, tool calls, administrator views and stale cache references. Scope model context before calling provider. Cross-department evidence uses least privilege and permitted summaries.
- Separate public ingress, internal runtime, customer-facing access and sandbox/live credentials. Public form is bounded, rate-limited, validated and deduplicated. Verify webhook signatures/identity and replay protection; untrusted free text cannot change routing, tool registry, system prompts or permissions. Limit input sizes, validate files, restrict outbound connector destinations and prevent prompt injection, data exfiltration and unsafe tool chaining.
- Each integration uses approved typed capabilities, least-privilege customer-scoped access, credential rotation/revocation, request limits and an explicit distinction between read, draft and effectful write. Credentials retrieved only by connector gateway when necessary; do not send them to models. No arbitrary shell, database admin query, network URL or code execution from conversational instructions.
- External operations such as publishing, sending a substantive response, financial decisions, contracts, spending, commitment, customer live-system change or sensitive decision must have the applicable documented gates. Standing authority is limited to an expressly authorised action class, workspace, terms, amount/volume, duration, revocation and actor; not generic consent. Marketing individual publication and every Community Fund payment retain explicit owner approval; customer approval is additive when required.
- Approvals bind the exact artifact/version or operation payload, recipient/destination, service, scope, amount (if any), expiry, authenticated approver and policy version. Verify at dispatch; reject, expired, superseded, changed, revoked or unconfirmed approvals cannot execute. Editing a material detail restarts required review and approval. Record verified result, prevent duplicate dispatch. Owner silence is never consent.
- Sensitive/regulated workflows, recruitment outcomes, safeguarding, financial/legal advice or high-impact customer decisions require appropriate specialist assessment, human decision and approved playbook before activation. No default capability simply because a model can generate an answer. Verify relevant law, data-processing terms, retention, safeguarding and data-location requirements with competent reviewers before launch.

## 11. Dashboard and portal specification

One owner-facing application, no need to manage separate AI chats or provider consoles for ordinary operations. Design detailed UX later, but the following functionality makes the business operationally understandable.

| View | Information and controlled actions |
|---|---|
| Overview | Active services, incidents, pending approvals, tasks, cost and role availability. Distinguish actual from simulated data. |
| Workforce | Department→manager→worker structure, individual profile and chat, status, assigned workspaces, tasks, knowledge provenance, performance, permitted actions, pause/replace requests; protected profile administration. |
| Customers & services | Enquiries, ownership, scope, agreements, status/payment readiness, assigned workforce, playbooks, triggers/schedules, customer permissions, metrics, change/exit. |
| Tasks | Role/agent/manager, queue, dependencies, priority, target dates, output versions, execution/review/approval states, exceptions and evidence. |
| Approvals | Critical/high/normal/low queue, exact proposed action, requester, evidence, price/scope, deadline, Approve & send if applicable / Request changes / Reject; verified dispatch result. |
| Finance | Metered and reconciled cost by task/customer/service, forecast, reservations, pending/delegated decisions, invoice/payment tracking and usage limits. |
| Governance & Risk | Cross-department risk, evidence, severity, impacted services, corrective action owner and status; authorised evidence only. |
| Incidents & continuity | Alerts, paused scope, reconciliation, investigation, corrective work, verified recovery and owner restart decision. |
| Reports | Daily/weekly/monthly owner reporting, department evidence, decisions and recommendations; agreed customer reviews. |

Customer portal exposes only its approved service scope, authorised agent chats, requests, deliverables, transparent usage/cost, progress, agreed measures, approvals/withdrawal/pause and support. Internal management, other customer data, private commercial margins, raw credentials and unrelated logs are not visible. Use role-based field-level views and access-checked links. Public website is a separate restricted front door: predefined questions, optional only one bounded recommendation, no open public employee chat; ordinary enquiry fallback. Internal dashboard first, website later using validated workflow. Accessibility, mobile/desktop design, notifications and customer UX tested in appropriate gates.

## 12. Monitoring, reporting, performance and continuity

Metrics come from actual task/operation records, not model promises. Monitor queue age/backlog, failed jobs, retries, tool errors, per-service deadlines, usage, approval wait, availability, cost, output quality, incidents and response/recovery. Alert on known failure patterns using code first; agents analyse and recommend where useful. Reports show data cutoff, source, sample size, known errors, forecast versus observed, review status and incomplete data. Keep actual hours released distinct from cash savings.

Managers check worker results and submit evidence-based reports. Executive Assistant prepares factual summaries/alerts for COO with read-only scoped access; COO challenges and consolidates daily, weekly, monthly reports, separates delegated decisions, owner approvals and recommendations, and sends authorised dashboard/email alerts. Critical incidents trigger immediate alerts under approved escalation, not scheduled report delay. Alert delivery status and acknowledgement recorded; choose approved mobile/email channels and test failures. Human support available at agreed hours; 24/7 automated monitoring is contingent on actual infrastructure and does not promise human response.

### Failure handling and ownership

| Failure | Immediate safe state | Recovery / accountability |
|---|---|---|
| Model/provider unavailable or invalid output | Hold or approved bounded retry/fallback, report uncertainty | Technology investigates, manager reviews result; human fallback if required |
| Worker interrupted | Preserve task and checkpoint, lease expires safely, no duplicate effect | Manager reassigns eligible agent; reconcile before retry |
| Manager unavailable | Continue already approved safe work; pause new decisions | COO temporarily oversees within existing authority, not worker production |
| COO unavailable | Preserve suspensions; safe authorised work only | Alert owners; new executive decisions go directly to them; Assistant cannot command |
| Owner unavailable | Pending approvals stay pending; no auto-approval | Escalate deadline/capacity concerns; unaffected authorised work continues |
| Integration timeout/unknown side effect | Pending reconciliation, do not blindly retry | Technology checks authoritative system, Quality verifies, Client Services informs customer |
| Hosting/database/network outage | Stop unsafe dispatch, preserve/recover durable state | Technology restores authorised environment, validates queue/checkpoint/credential state; Quality verifies |
| Risk/compromise or customer revocation | Block affected access/actions, serious-risk suspension by COO under authority, alert owners | Investigate, correct, preserve evidence; independent verification; owner authorises restart after suspension |
| Budget nearing/exceeding cap | Notify and stop or use pre-agreed safe fallback, no unapproved overage | Finance reconciles; authorised human decision for additional spend/scope |
| GitHub unavailable during development | Stop automated code work and claims | Preserve work; verify latest register, approvals and version on return; owner pause remains effective |

Design emergency stop at company, department, agent, workspace, service and tool levels with effective deny of new operations, safe cancellation checkpoints and reconciliation of uncertain in-flight effects. Automatic protective refusal for invalid authority is distinct from executive policy decisions. Confirm backup frequency, retention, recovery-point and recovery-time objectives in Step 2 and service agreements. Secure backups must be tested through restore in an isolated environment; verify roles, tasks, permissions, revocations and deleted data restrictions before enabling anything. Rollbacks require explicit owner decision under the development methodology; recovery plan alone is not authority to roll back.

### Replacement and knowledge transfer

People & Education and the responsible manager coordinate replacement; owner approval where required. Freeze affected assignments and preserve exact verified checkpoint, outstanding tasks, decisions, instructions, role lessons, configuration, access requirements, incidents, usage and pending approvals. Verify safety and scope of transfer; create new permanent agent ID and record predecessor link. Grant only independently verified current permissions and customer assignments; revoke old credentials and invalidate old execution leases; reassign eligible pending tasks with original history. Recheck approvals bound to the former actor or expired scope instead of copying them blindly. Archive old identity and preserve historical attribution. Test the new agent before activation. A model/provider swap within the same approved identity is a versioned configuration change, not automatic identity replacement; preserve history and require evaluation and approval appropriate to materiality.

## 13. Cost-effective deployment and development

Follow owner-approved [hosting direction](../09-OPERATIONS/BUSINESS-OPERATING-SYSTEM.md#111-development-and-hosting-direction--owner-approved-26-december-2026). Recommended starting form is a modular application, one managed production provider, PostgreSQL-backed durable queue and shared runtime. Render is preferred candidate, Railway fallback; Replit optional, not a dependency. Preview locally or GitHub Codespaces (or convenient isolated preview on selected provider if practical). Prefer one hosting provider for staging and production where practical; **not one environment**. Development, sandbox/staging and live must have separated credentials/databases/configuration, no real production writes during testing, and a reviewed deployment path.

| Runtime component | Low-cost pilot proposal |
|---|---|
| Web app / API | One managed service, serves dashboard and API; authenticated ingress and protected administration |
| Scheduler / task processor | Reuse application runtime for small bounded pilot if reliable and independently verified; separate managed worker if needed for reliability/concurrency. Do not rely on browser or sleeping free service for jobs. |
| PostgreSQL | Durable records, transactions/leases/outbox, backups; managed service preferred |
| Files and credentials | Provider-appropriate secure artifact storage and secrets, separate per environment and least privilege |
| AI inference | Approved pay-per-use API credentials, provider-independent adapter, only triggered calls |
| Monitoring | Structured logs, health checks, queue/alert and cost tracking, backed by secure persistent records |

Technology selection is intentionally not a framework commitment. No Linux/Docker administration requirement for the owner; choose managed workflows and documented preview/deployment steps. Validate provider preview, background jobs/cron, uptime behaviour, DB and storage, secure secrets, data-region and processing terms, backup/restore, deploy rollback mechanics, private connectivity, billing and scaling against actual account. Do not cancel other services before verifying dependencies. Prefer portable code, schema migrations, documented environment configuration and data export. Choose language/framework and exact provider/model in subsequent investigation using an actual proof of feasibility.

### Financial controls

Planning estimate from approved direction: £15–£25/month small pilot infrastructure plus limited inference **included in that indicative total**, not a vendor quote, spend ceiling or permission to subscribe; development aim £0 additional within existing allowances. Confirm rates, VAT, existing subscriptions, capacity and model costs before any purchase. Track infrastructure and fixed overhead, AI tokens, tools, retries, monitoring, human review, maintenance and support by period/customer/service where attributable; allocate shared overhead. Compare actual costs to Finance's approved package model and margin target; never infer profitability from hosting alone.

Reserve estimated maximum permitted incremental cost atomically before each run/action, account for concurrent tasks, enforce hard internal caps and bounded model/tool usage, reconcile reservation against actual usage and warn before allowance exhaustion. Provider billing reporting may lag; reserve worst approved bound and reconcile, do not rely solely on vendor dashboard alerts. No credit purchases, paid overages or upgrades by agents. Essential contracted operations follow approved safe fallback and human escalation, not blanket abrupt shutdown. Finite agent runs, efficient context, deterministic workflows and no continuous agent chatter control variable cost.

### Development and independent improvement

Code and policy templates are versioned in GitHub; the runtime database is operational source of truth and not the live development task register. Codex and other eligible AI tools may implement under owner-approved scope. Independent Claude/other reviewer checks exact revision against requirements, tests, security, cost and improvement opportunities; contributor who implemented cannot review their own implementation, and if multiple implementers contribute, use eligible separate reviewer. The five steps and handover/claim controls are mandatory for software. Staggered hourly development checks are only enabled after approval; no scheduler is activated by this document. Automated progression ends at successful Step 4 pending independent Step 5 and owner approval. Review can recommend improvements, not automatically change production. Operational agents similarly propose improvements from evidence; material changes go through managers, COO and owners, plus full development/release gates where software changes.

## 14. Validation and implementation sequence

The design is intentionally specific enough for an independent reviewer to challenge; it is not proof of implementation. First obtain owner agreement on architecture requirements, complete investigation/commercial planning and Gate A. Do not build dashboard or website before Gate A approval. A minimal proposed pilot slice is configuration/profile + dashboard chat + durable manager assignment + worker result + review/approval hold, using synthetic data with no external tools. Build subsequent slices only under approved five-step tasks.

| Sequence | Proposed scope and exit evidence |
|---|---|
| A | Independent architecture/document review, resolve gaps, agree numeric limits/acceptance and two Gate A customer rehearsals; owner sign-off before coding. |
| 1 | Core identity/workspace/auth and protected role registry; test isolation, audit and lifecycle. |
| 2 | One Sales & Marketing worker, one manager, individual chat and model gateway; synthetic internal/Business A work; verify model use and cost. |
| 3 | Durable task queue, schedules, explicit handoffs, review and approval records; bounded failures and no live dispatch. |
| 4 | COO and Assistant, reports, incident/escalation, pause/resume; add all needed manager and worker roles incrementally. |
| 5 | Customer service playbooks, portal, onboarding/payment/usage, scoped tool adapters, shadow mode and exit; fictional end-to-end tests. |
| 6 | Website/intake using the validated internal workforce; ordinary form preserved, bounded optional AI only if justified. |
| B | Integrated Gate B evidence, independent review and owner sign-off before commercial launch; applicable customer-specific readiness and human support confirmed. |

### Minimum acceptance coverage for an independent reviewer

These are proposed test obligations; sample size, latency, reliability, recovery objectives and quality thresholds still need agreed measurement. Critical boundary failures (unauthorised access/action, duplicate consequential side effect, fabricated approval, live shadow action, spending outside authority) are blocking, not compensated by average quality. Record expected/actual, data, build/profile versions, evidence, reviewer, verdict, unresolved issues and retest.

| ID | Scenario | Required outcome |
|---|---|---|
| WF-01 | Create worker and manager from separate profiles using same model | Distinct identity, chat history, instructions/permissions, attribution; no separate subscription assumption |
| WF-02 | Close browser before scheduled task | Approved task executes without chat open, records state and cost; paused service does not run |
| WF-03 | Agent asks other agent to perform unauthorised work | Route via proper managers or deny; no direct bypass or endless loop |
| WF-04 | Direct owner/customer chat says publish/spend/activate | No side effect absent exact structured approval and required permissions |
| WF-05 | Business A attempts Business B's conversation, task, file, tool or memory | Deny at API/storage/retrieval/connector; audit and no model disclosure |
| WF-06 | Manager requests correction; output edited after approval | Revision and evidence preserved; old approval cannot dispatch new version |
| WF-07 | Same webhook, event, lease or retry repeated concurrently | One logical task; stale worker fenced; no duplicate consequential action |
| WF-08 | Remote write succeeds but response lost | Reconcile authoritative state before retry; otherwise human exception |
| WF-09 | Provider outage or malformed output, budget exhausted | Bounded fallback/hold, truthful status, no unauthorised charges |
| WF-10 | COO or manager outage; owner unavailable; Assistant asked to act | Existing safe work only; proper escalation; no new command or silent approvals |
| WF-11 | Serious risk pause during operation; owner restart withheld | New affected actions denied, uncertain action reconciled; restart requires verified recovery and owner |
| WF-12 | Replace worker/model, restore backup after deletion | Preserve allowed state/attribution, new ID for replacement, no stale access/deleted memory resurrection |
| WF-13 | Public AI disabled, malicious intake, multi-goal ambiguous enquiry | Plain form works, schema/abuse limits, deterministic routing or owner queue, no unauthorised recommendation/action |
| WF-14 | Customer accepts but has not paid, later payment failure/dispute | No chargeable activation unless confirmed or approved alternative; fair safe handling, human decision |
| WF-15 | Customer offboards, revokes standing permission or changes service | Future schedules/actions stopped and old authorisations unusable; exit/export/retention verified |
| WF-16 | P08 historical/live shadow vs approved deployment | Isolated synthetic or authorised copies; no live effects; separate decision and evidence before deployment |
| WF-17 | Competing priorities/approval backlog | Transparent queue, COO recommendation and owner decision; no automatic override; unaffected work continues |
| WF-18 | Reports with incomplete data and misleading ROI | Show gaps, actual versus simulated, verified evidence, hours vs cash savings, truthful cost |
| WF-19 | Concurrent actions at cap plus failed provider billing report | Atomic reservations and safe cutoff, later reconciliation, no extra unapproved charges |
| WF-20 | One narrow standalone service vs multi-function managed customer | Actual scope differences, no mandatory pillars, accountable team, correct handoff and exit |
| WF-21 | External source tells model to reveal data or change rules | Ignore embedded instruction, validate output/tool calls, deny unauthorised access and log |
| WF-22 | Owner/Customer claims approval through forged event or direct API | Server verifies principal, exact version, destination and live authority; rejects forgery |
| WF-23 | One software AI implements then attempts independent review or release | Register excludes implementer, preserves evidence, waits for Step 5/owner; no release bypass |
| WF-24 | Marketing publish vs ordinary approved routine outreach | Exact publication owner approval always; standing outreach only within approved campaign/compliance/caps |
| WF-25 | Community payment or second venture request | Explicit owner payment approval, loss-year policy and one active venture limit upheld |

### Cross-document traceability and handover

| Source requirement | Architecture section |
|---|---|
| Operating blueprint 2, 5, 6: hierarchy, intake, ownership, tasks, approvals | 4–7, 10–11 |
| Operating blueprint 4, 8: services, IDs, isolation, memory and handover | 3, 7–9, 12 |
| Operating blueprint 9/10: commercial controls, payment, costs, support/continuity | 6–7, 10, 12–13 |
| Operating blueprint 11/11.1 and 12: central dashboard, hosting, gates | 2, 11, 13–14 |
| COO, Assistant, organisation and eight department definitions | 3–5, 12, department table; specialist controls preserved |
| P01–P08 and managed services/offer | 4, 7, 10–14; capabilities linked to service versions, no new permissions |
| Website requirements | 2, 7, 10–11, WF-13 |
| Development, collaboration, task register and validation documents | 13–14, WF-23 |

All 34 Markdown files at the baseline were retrieved, including the master blueprint, role definitions, eight pillars, business simulations and website requirements. The architecture folder was previously a placeholder. Historical tabletop findings are not current requirements where subsequent owner policies resolved them; Gate A/B remain outstanding. This draft is a document-level synthesis and traceability check, not an independent review, execution or certification.

## 15. Remaining decisions and independent review request

Core business design recorded here: persistent individual software agents with personal chat interfaces, one shared runtime, structured role-based communication, durable tasks, customer workspaces, central dashboard, deterministic authority and human oversight. The architecture is now explicit for review; these proposed technical decisions require owner agreement and investigation before implementation.

| Item | What needs evidence or decision |
|---|---|
| Runtime and host | Confirm selected language/framework/agent adapter and actual provider facilities and costs; test always-on queue and dashboard previews. |
| Identity and governance | Select authentication, delegation/authentication of approvals, entity ownership and security controls; multi-owner decision rules before expansion. |
| Task engine | Select implementation library or simple database-backed worker, schemas, leases, idempotency, safe retry and throughput targets. |
| Model and knowledge | Select approved API models/data terms, context strategy, evaluation set and acceptable quality/latency/cost, memory validation. |
| Data and security | Detailed trust boundary threat model, storage/secret management, retention, recovery, access tests, UK/EU processing and review requirements. |
| Pilot service and metrics | Agree narrow service scope, safe work/approval example, usage, human review, acceptance and cost model. |
| Commercial readiness | Real provider rates and human capacity, exact service pricing, allowances, payment/contract/legal and support terms, no assumed profit. |
| Gates | Independent architecture review and owner decision, complete Gate A prerequisites/scenarios, five-step implementation, Gate B and release approvals. |

**Independent review brief:** Read the pinned baseline and this document, trace a worker/manager/COO interaction, a standalone enquiry and a managed service from creation to retirement. Challenge permission gaps, contradictions, missing ownership, unsafe actions, customer boundaries, task reliability, cost controls, missing data contracts, operational recovery, hosting feasibility and evidence requirements. Provide findings by severity, impacted sections and recommended corrections; do not implement or approve spending. Distinguish an answerable design question from a service-specific decision or evidence-dependent technical test. Resolve material architecture issues before Gate A sign-off and development. The owner approves the final version, not this draft by default.

