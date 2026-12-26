# Business Simulation and Validation

Owner-approved requirement — 25 December 2026.

## Gate A — Before website or dashboard development

After applicable commercial, service, orchestration and platform requirements are ready, conduct at least two internal end-to-end simulated customer journeys using synthetic customers and workforce roles. The owner can participate if useful but need not personally role-play each customer; the owner reviews the consolidated evidence, decisions and risks. Detailed website form/UX is deferred until website planning. No real outreach, customer data or external actions. Use different customer needs, including a managed partnership and a narrower service engagement. Test lead identification, simulated outreach, sales, consultancy, proposal, approvals, onboarding, service selection, COO coordination, department assignment, delivery, maintenance, reporting, incident escalation, service changes and offboarding. Include deliberate failures and ambiguous requests. Record gaps, costs, responsibilities, permissions and customer experience. Correct findings and repeat affected scenarios. Owner approval of evidence and unresolved risks is required before building the website or dashboard.

## Gate B — After implementation, before commercial launch

Repeat the scenarios using the actual integrated system in a safe test environment with synthetic or authorised test data and sandboxed external actions. Verify real workflow execution, task assignment, agent instructions, customer isolation, permissions, approvals, audit logs, cost controls, reporting, failure recovery and website-to-dashboard handoffs. Test negative cases and cross-customer access denial. Record expected versus actual outcomes and evidence; correct defects and retest. Require independent review and owner sign-off before commercial launch. Role-play alone does not establish technical readiness.

## Shared framework and evidence

Use customer service agreements and service-specific playbooks to connect pillars to department roles, rather than treating pillar activation as unrestricted authority. The internal platform enforces permissions and approvals. Keep scenario records, findings, corrective actions, retest results and owner decisions in the project documentation; never commit confidential customer data. COO coordinates validation; Operations & Quality and Governance & Risk review evidence, with Technology & AI responsible for technical corrections. This complements the existing development methodology and does not waive its review gates.

Status: both gates outstanding. Detailed scenarios and acceptance thresholds to be defined before each gate.

## 26 December 2026 — Internal business-model stress review (preliminary)

Owner requested internal scenario checking rather than spending further sessions role-playing public enquiry conversations. This is a document-based tabletop review of the existing business design, not execution of an implemented system, independent certification, or Gate A sign-off. Propose completing the remaining managed and standalone end-to-end rehearsals internally and bringing consolidated findings and outstanding decisions to the owner for sign-off, rather than requiring the owner to play every customer. Gate B remains mandatory. Defer public form UX until website planning; clear enquiries must reach the appropriate internal workflow even with the public AI disabled.

Reviewed the [operating blueprint](../09-OPERATIONS/BUSINESS-OPERATING-SYSTEM.md), [eight pillar definitions](../05-PILLARS/), [service examples](../06-SERVICES/README.md), [workforce offer](../06-SERVICES/AI-WORKFORCE-OFFER.md), [department responsibilities](../04-DEPARTMENTS/), [COO](../00-COO/COO.md), [organisation](../03-ORGANISATION/ORGANISATION-STRUCTURE.md) and [website requirements](../14-WEBSITE/README.md).

### Scenario walkthroughs

36 illustrative scenarios traced against current documented rules. Covered = policy states an expected response, not a tested system pass. Gap = a substantive decision, conflict, commercial input or detailed playbook remains unresolved. 11 covered at policy level; 25 expose one or more gaps, with many recurring across cases rather than 25 unrelated defects. All require actual evidence as applicable at Gate B.

| ID | Scenario | Expected workflow / outcome | Finding |
| --- | --- | --- | --- |
| 01 | Student creator: setup and guidance, limited funds | Sales & Marketing → scoped standalone P03/P05 support as needed → owner approval → handover | Gap — £49 scope/time allowance and licence-safe content checks not priced. |
| 02 | Solo plumber: missed calls, 10/day, paper diary | Technology lead → Finance estimates → customer agrees call/booking rules → P02/P04 → Quality/Client Services | Gap — Voice minutes, setup cost, booking safeguards, fallbacks and recurring limits unpriced. |
| 03 | Restaurant: bookings and cancellations at peak | Technology lead → approved booking rules → Operations verifies → managed reporting | Gap — Overbooking, peak throughput, cancellation and human exception rules not service-defined. |
| 04 | Estate agent: enquiries and viewing appointments | Technology/Sales support → one lead manager → customer confirms scope → P04 | Gap — Lead ownership and sales-vs-technology routing overlap; data/appointment constraints missing. |
| 05 | Online shop: orders, stock and marketing | Technology lead + Marketing/Finance → COO coordinates → approved cross-function scope | Gap — How linked functions map to £499 and spending/stock update limits are undefined. |
| 06 | Wholesaler: order entry + stock + invoicing | P01/P02/P04 + P08 shadow; Technology/Finance/Quality review → separate live approval | Gap — Integration setup, SKU/pack validation, incident and error thresholds and volume pricing missing. |
| 07 | Bank/finance: sensitive workflows | Governance review → qualified human decision → only permitted scoped work | Covered — No regulated advice without authorisation; specific regulated services must remain blocked until qualified review. |
| 08 | Recruitment: candidate shortlists | People & Education + Governance → human review; no automatic consequential decision | Gap — Client recruitment service exists as example but fairness, quality and access playbook not defined. |
| 09 | School: AI workshop for students | People & Education + Governance → safeguarding and partner approval → P05/P06 | Gap — Safeguarding and school permissions expressly outstanding; funded place vs paid training rules unresolved. |
| 10 | Charity asks for free managed service | P06 assess eligibility/capacity → Finance checks approved fund → owner decision | Gap — Fair access/resource caps and paid vs sponsored service selection not detailed. |
| 11 | Second joint venture while one is active | Strategy researches only → no second delivery commitment → owner review | Covered — P07 expressly caps initial active ventures at one. |
| 12 | Business expanding by 50% without needing AI | P08 standalone → Strategy/Client Services define data/capacity → Technology isolated testing → independent Quality review | Gap — Pricing and time/capacity test product scope still open; not a managed sale requirement. |
| 13 | Legacy application rescue, one-off | Technology assesses repo/rights → scoped P03 proposal → controlled implementation + independent review → acceptance | Gap — Unknown-code triage fee, maintenance exclusions and fixed-project size not defined. |
| 14 | Enterprise wants multiple connected departments | COO coordinates managers → Finance/Quality/Governance validate scope → owners approve | Gap — £1,499 minimum needs quantified scope; dedicated human review, support and integration costs unknown. |
| 15 | Simple existing tool solves need; no managed subscription | P01 recommends existing tool or no automation → optional training or DIY guidance | Covered — P01/P03 explicitly support buy-before-build and lower cost. |
| 16 | New customer selects several unrelated goals | One enquiry → identify lead + supporting managers → resolve conflict → one reviewed response | Gap — Versioned goal/service/lead routing matrix and tie-breaks to validate. |
| 17 | Other/unsure or misclassified request | Triage reviews → reroute one record without losing original information | Gap — Sales vs Client Services proposed defaults; accountable queue and response target not yet approved/tested. |
| 18 | Public AI unavailable or visitor opts out | Plain enquiry form → normal receipt and routing → internal assessment | Covered — Website fallback explicitly required; no public AI dependency. |
| 19 | Spam or malicious prompt embedded in intake | Screen and restrict tools → reject unsafe influence → no sensitive disclosure or action | Gap — Internal intake trust boundaries, rate/cost limits and triage policy need details (public safeguards exist). |
| 20 | Duplicate enquiry/email webhook | Identify duplicate → single case and bounded processing → accurate acknowledgement | Covered — Duplicate prevention and single enquiry records required. |
| 21 | Owner ignores approval for 24 hours | Keep pending → reminder/escalation; no send | Covered — Explicit prohibition on silence/expiry approval. |
| 22 | Owner edits or rejects a draft | No send on rejection; revised version requires review and explicit exact-version approval | Covered — Section 5.2 defines version-bound approval and reject/update. |
| 23 | Two managers dispute priorities | COO collates options → owner decides, unaffected authorised work continues | Gap — New blueprint explicit, old COO and organisation wording permits independent dispute resolution/priority changes. |
| 24 | Several owners disagree or authorised owner unavailable | Keep pending and use board remit/authorised decision rules | Gap — Decision authority exists in principle; multi-owner quorum, delegation and absence policy need specificity before expansion. |
| 25 | AI/provider usage doubles or budget runs out | Track spend → pause or escalate within authorised caps → keep essential safe work/fallback | Gap — No priced per-service allowances, budget triggers or excess-volume remedies yet. |
| 26 | Booking API fails after creation but before confirmation | Reconcile with source → avoid duplicate booking → manual exception/fallback → notify | Gap — Generic safe retry and audit rules exist; action-specific confirmation, reconciliation and idempotency playbook missing. |
| 27 | Supplier outage during a customer trading day | Technology investigates → Quality owns recovery → Client Services updates → use fallback | Gap — P02/P04 continuity commitment exists; restoration deadlines, backup cost and support coverage not agreed. |
| 28 | Serious security incident | COO suspends affected operations → owners alerted → investigate/verify → owner authorises restart | Covered — Emergency authority and explicit restart approval covered at policy level. |
| 29 | Agent attempts cross-customer account access | Deny access → preserve audit evidence → escalate risk | Covered — Isolation, least privilege and cross-customer denial required by blueprint/Gate B. |
| 30 | Agent replacement or COO outage | Archive former identity → checkpoint handover; unaffected authorised work only; no EA command | Covered — Identity continuity, outage limits and replacement rules explicitly covered. |
| 31 | Customer asks for extra features mid-contract | Check current scope → Finance estimates → owner approves proposal → customer accepts change before work | Gap — Boundary rule exists but no service allowances or clear change/charge matrix. |
| 32 | Customer cancels and wants source and data | Stop schedules → export data → revoke access → transition; optional eligible buyout | Gap — Rights stated in P02; price/formula, timeline, access transfer, deletion and licence checklist missing. |
| 33 | 100 enquiries in short period, single owner approving | Screen duplicates/spam → lead review queue → owner approves every substantive draft | Gap — Owner capacity, prioritisation, service response targets and safe load-shedding not quantified. |
| 34 | Monthly report claims 20 hours saved equals cash savings | Compare baseline, measured time and actual cash effects separately → Quality review | Gap — Measurement principle explicit; no standard baseline/report schema or acceptance targets per service. |
| 35 | Customer issues an instruction outside delegated permissions | Hold action → check scope/authorisation → obtain needed approval | Covered — P01/P04 and blueprint prohibit implied authority and require execution-time check. |
| 36 | Profit-funded community expenditure in a loss year | No profit contribution; suitable approved in-kind work only; every payment owner-approved | Gap — P06 clear, Finance department and P03 stale wording says percentage undecided; accounting confirmation still pending. |

### Consolidated findings and proposed order of resolution

1. **Commercial capacity and unit economics — critical.** The four indicative entry points (£49 one-off, £199/£499/£1,499 monthly) are not approved prices. Define each by managed functions, included setup, volume, review, minor changes, monitoring, support and training; separate large builds, third-party costs, excess usage, onboarding and exit. Include direct costs, human oversight (including presales), shared overhead, VAT/accounting treatment and contingency. Do not promise an unlimited outsourced department or claim margins on assumed costs.
2. **Service catalogue and reusable playbooks — critical.** Existing pillars define capabilities and boundaries, not deployable services. Launch a deliberately small common-service catalogue rather than every possible bespoke workflow. Define versioned scope, ownership, duties, inputs, tool/permission boundaries, deliverables, volume allowances, exception paths, recovery, quality acceptance and repeatable reporting. Reuse approved configurations, never customer confidential data. Sell agreed business functions as P04 requires; align the workforce offer's agent-count language.
3. **Enquiry routing, service ownership and handoffs — critical.** Connect public goal identifiers to service IDs, lead manager, optional support and fallback queue. Clarify Sales pre-contract activity, lead manager response ownership, Client Services onboarding/account management, Operations & Quality delivery accountability and Technology system maintenance. Use one enquiry/workspace identity and explicit lifecycle/acceptance states. Approve any revised routing allocation through normal owner review; do not assume every department must participate.
4. **Owner approval throughput and boundary consistency — critical.** Owner approves substantive responses per section 5.2; keep version-bound approvals, no expiry approval, no autonomous COO conflict decision. Measure owner review load, define queue priority and available human capacity, allow only explicitly approved recurring low-risk operations as already provided in blueprint; any new standing permissions need owner decisions. Align stale COO/organisation/department framework wording with later authority rules and formalise multi-owner decision rules when needed. No new authority by this review.
5. **Risk tiers and service limits — critical.** Publish only validated launch scopes. Gate regulated work, consequential decisions, safeguarding, client data access, costly/live actions and unsupported tools behind appropriate authorisation/human expertise. Define permitted/disallowed outputs, abuse screening, incident response and escalation per service.
6. **Service continuity and costs — critical.** Specify fallback, fault responsibility, service hours, recovery targets, safe reconciliation/idempotency, vendor failure and cost ceilings, exception handling and manual alternatives. P04 distinguishes AI availability from human support and requires correction of our own mistakes without extra charge; model that cost.
7. **Evidence, onboarding and exit — important.** Baseline and measurement templates distinguish hours released from cash savings, forecast from observed results. Scope and permissions are accepted before activation; draft standard contract/exit/buyout methodology, export/revocation and licensing checklists before launch. No implementation or external offer until appropriate approval.
8. **Community and document consistency — important.** P06 and master blueprint specify 5% of annual net profit after tax subject to accountant confirmation (aim 10% when sustainable); older Finance/P03 wording still says percentage pending. Preserve actual policy and align wording; define eligibility and capacity for in-kind work. No allocation or accounting determination made here.

### Illustrative economics stress calculation — not a vendor quote or validated margin

Assume £30/hour of human-equivalent review/delivery cost and hypothetical other direct costs. Pricing is provisional. The residual is before shared overhead, acquisition, tax/VAT and any not-included setup/support; do not present it as profit or approved package scope.

| Price scenario | Hours | Other direct costs | Illustrative direct cost | Residual |
| --- | ---: | ---: | ---: | ---: |
| £49 one-off | 0.75 | £5.00 | £27.50 | £21.50 |
| £199 managed | 2 | £40.00 | £100.00 | £99.00 |
| £199 stress | 5 | £65.00 | £215.00 | £-16.00 |
| £499 | 6 | £130.00 | £310.00 | £189.00 |
| £1,499 | 20 | £400.00 | £1000.00 | £499.00 |

Solo plumber example (hypothetical assumptions: 22 workdays/month, 3-minute calls, 40% missed): 220 incoming calls, 88 missed, 264 AI minutes if only missed calls are handled; 660 AI minutes if all calls are handled. Actual call duration, provider charges, forwarding, support and booking tool costs must be researched for a quote. A £199 package may be viable at limited usage but not automatically for full call coverage or complex builds.

Owner approval load: 10 enquiries/day for 22 days = 220 per month. At 5 minutes of review each, 18.3 hours/month; 15 minutes each, 55 hours/month, before other owner work. Establish capacity and review quality through trials; no silent/automatic approvals. Acknowledgement, routine processing and any standing-authorised actions remain within explicit existing limits.

### Status and recommended next decision

Prioritise the commercial capacity/price model together with a small number of complete service catalogue entries and delivery playbooks. Then rerun affected internal cases, quantify expected customer value and cost, align inconsistent documents, and obtain owner approval of evidence and remaining risks before technical implementation. Website form UX is deferred. This preliminary review is not an independent review, approval of package prices, completion of Gate A, or permission to build.

### Owner review — Gap 1 and Gap 2

Gap 1 commercial policy agreed in [Business Operating System section 9.1](../09-OPERATIONS/BUSINESS-OPERATING-SYSTEM.md); exact service costs, limits and pricing validation remain outstanding.

Gap 2 closed as a duplicate business-planning requirement, not a separate pre-build catalogue exercise. Owner confirms the dashboard will be the central source of truth for customer-specific approved scope, department/role assignments, schedules and triggers, tracked tasks, permissions, results, costs and approval records. Software generates/schedules work from approved customer requirements and activates authorised workflows; AI workers operate when needed rather than relying on remembered conversations. Persist instructions, tasks and schedules across role/model replacement. Use reusable approved templates and technology as appropriate, without cross-customer confidential data. Existing operating blueprint sections 4–6 and 8 already require these capabilities. No need to predefine hundreds of service playbooks or publish an internal service catalogue; service-specific scope, cost, acceptance and safe operating instructions must still be defined and approved before quoting/activating each service, with technical design and verification carried into dashboard planning. No new separate business gap or application is required. This clarification supersedes the earlier suggestion to develop an exhaustive or independent catalogue before system design; it does not remove per-service cost validation or safety requirements.

### Gap 8 document consistency review — 26 December 2026

Reviewed the 34 Markdown documents at the starting repository revision. Aligned the older COO, organisation, universal department and collaboration authority wording with the master blueprint; aligned Community Fund wording in the company, Finance, P03 and P05 with P06; aligned the workforce offer with managed functions rather than agent counts; clarified departmental enquiry handling, governance oversight, customer-specific service records, support/contract/commercial policy references and internally led validation. Known conflicting descriptions have been corrected; this is a documentation consistency review, not independent operational validation. Gap 1 pricing policy agreed (costs/allowances to validate), Gap 2 duplicate closed, Gap 3 owner-controlled unassigned queue, Gap 4 prioritised approval capacity, Gap 5 oversight view, Gap 6 tailored support, Gap 7 flexible contracts. See the current Business Operating System. Prior observations above remain historical evidence rather than current unresolved policy statements. Gate A and Gate B remain outstanding; no implementation authority or verified profitability is implied.

### Post-alignment recheck — 26 December 2026

Re-read all 34 Markdown documents at commit `dc482b4319628909ae6da6bbc55b38a5506cc959`. Checked previously identified conflicting authority, fund, agent-count and routing wording in active requirements (historical scenario findings excluded from stale-wording scan); no recurrence found. All 124 checked relative Markdown links and referenced headings resolve against the repository tree. This is a document consistency check, not an independent implementation review.

Re-traced scenarios 01–36 against the updated decisions. Existing business-policy routes are now defined for all 36; 16 have explicit policy-level paths and 20 still need service-specific terms, cost/volume, governance, human capacity or implementation evidence as appropriate. The latter are planned validation work, not 20 new standalone business decisions. Added eight scenarios:

| ID | Scenario | Recheck outcome |
| --- | --- | --- |
| 37 | New standard customer accepted proposal but not paid | New policy gap — payment timing before activation |
| 38 | Monthly membership payment fails with essential service active | New policy gap — overdue handling |
| 39 | Customer prepaid and requests refund/cancellation before or after setup | New policy gap — cancellation/refund handling and transparent terms |
| 40 | Large bespoke project requires significant cash outlay | New policy gap — deposit/milestone terms before committing resources |
| 41 | Unsuitable or unvalidated request | Policy path — defer or refuse, recommend alternative |
| 42 | Owner unavailable during a serious incident | Policy path — alert, pause affected work, no automatic restart |
| 43 | Recurring usage surge beyond agreed allowance | Policy path — warning, agreed fallback, approval for changes |
| 44 | Public AI unavailable and routing unclear | Policy path — plain enquiry form, owner allocation queue |

These four new payment-related cases expose one remaining business-policy question: payment timing (one-off, rolling monthly and bespoke milestones), failed/overdue payment treatment including safe continuity, and fair cancellation/refund handling. Finance owns payment reconciliation and the existing owner approval rules apply. Proposed for owner discussion: upfront standard one-off and monthly payments; individually agreed deposits/milestones for larger work; clear notification and reasonable opportunity to resolve nonpayment; no surprise charges or abrupt interruption of essential services; human review of disputed payments and refunds. No payment policy or legal terms are approved by this recheck. Do not infer payment authorisation from customer acceptance or assume revenue is collected.

Remaining planned work: actual supplier and human delivery cost/capacity validation and final package allowances/prices; architecture for dashboard, AI roles, integrations, storage and permissions; service-specific scope/acceptance and contract wording; independent validation and both delivery gates. Detailed website form/UX remains deferred. No code or external workflows executed. No claim of live operation, final financial viability, Gate A/B sign-off or implementation readiness.
