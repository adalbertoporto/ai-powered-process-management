# AI-Powered Process Management

A Practical Guide to Business Process Improvement with Generative AI

**Adalberto Porto | First edition v1.0**



## 03 | AI as a process partner

*Introduction — The opportunity*

Generative AI is most valuable when it helps people understand, improve and govern work—not when it merely produces more documents.



### Start with the business outcome

Business process management (BPM) makes work visible: who performs it, what triggers it, where decisions occur and how outcomes are measured. Generative AI extends this discipline by converting unstructured material into useful drafts, such as interview summaries, process inventories, procedure outlines and explanations of performance trends. It can reduce the effort of producing a first draft, but accuracy still depends on evidence and review.



### Distinguish three capabilities

A language model produces or transforms content; a rules-based automation executes predefined decisions; analytics calculates results from structured data. These capabilities can complement each other. For example, calculate aging in a database, use AI to explain the pattern, and ask the process owner to decide whether intervention is necessary.



### Set the boundary

Do not delegate accountability to a model. The process owner remains accountable for the process; analysts investigate and validate; control owners approve their controls. Begin with a small, measurable problem rather than an enterprise-wide AI rollout.



**Visual:** lifecycle — Evidence > AI-assisted draft > Human validation > Approved artifact



**Principle:** AI drafts and recommends. People verify and own decisions. Systems of record preserve the facts.



## 04 | A repeatable improvement lifecycle

*Introduction — A practical operating model*

Use the same disciplined sequence for each opportunity, even if the AI tool changes.



### 1. Discover and define

Establish the customer, business outcome, process boundary and owner. Agree on a problem statement and collect authorized source material. Record what is known, what is inferred and what is still missing.



### 2. Analyze and design

Build an as-is view, establish the baseline, test causal hypotheses and design a future state. Depending on the problem, compare rule changes, automation and AI enhancement rather than assuming the latter is always needed.



### 3. Pilot and control

Test the proposed design against predefined success criteria and guardrails; monitor performance and unintended consequences. Update documentation, assign owners, and decide whether to scale, revise or stop. This is compatible with structured improvement methods such as DMAIC [1].



**Visual:** lifecycle — Discover > Analyze > Design > Pilot > Control



**Deliverables:** Scope statement • As-is model • Baseline • Hypothesis log • To-be model • Pilot report • Control plan.



## 05 | Scope the process before prompting

*Process discovery & mapping — Define*

A good process model is bounded by a trigger and an outcome. Without those boundaries, even a persuasive AI-generated flowchart can describe the wrong process.



### A compact process charter

Document the purpose, customer, trigger, expected outcome, start and end boundaries, service owner, participating teams, and constraints. In the example used throughout this guide, an employee requests access to an internal business application. The process starts when a request is submitted and ends when access is provisioned and recorded or the request is closed as rejected.



### Use SIPOC to frame the work

A SIPOC describes Suppliers, Inputs, Process, Outputs and Customers. Use this high-level view to clarify interfaces before modeling individual tasks. Include the information security team if it provides access policies; include the application owner as the authority for entitlement approval.



### Example task for AI

“Using only the charter and approved policy excerpt, propose a SIPOC. Separate stated facts from assumptions. Mark missing information as 'to validate'. Do not infer new roles or approval rules.”



**Visual:** sipoc3 — Supplier;Input;Process;Output;Customer / Employee;Application + role request;Check completeness;Validated request;Approver / Service desk & policy owner;Validated request + policy;Review and approve;Recorded decision;IT support / Manager & app owner;Approved entitlement;Provision and record;Access + evidence;Employee & app owner



**Validation:** The process owner confirms scope, inputs and outcomes before any diagram is treated as authoritative.



## 06 | Turn interviews into traceable evidence

*Process discovery & mapping — Elicit*

The analyst's job is to establish how work is actually performed, including the exceptions that formal procedures may omit.



### Collect information responsibly

Prepare interview questions, review existing procedures and gather authorized tickets or anonymized event logs. Ask each stakeholder to distinguish routine cases from exceptional ones: What triggers the work? Who decides? What happens when required information is missing? How is completion demonstrated?



### Structure the findings

Use AI to extract activities, roles, business rules, pain points, systems and open questions. Require a source reference for each item (interview note ID, ticket reference or procedure section). If accounts conflict, preserve both instead of letting the model reconcile them by inventing a story.



### Example task for AI

“Extract one row per observation with source ID, role, activity, input, output, exception and confidence. Use 'not stated' where a field is absent. List conflicting statements separately. Do not include personal identifiers.”



**Visual:** evidence — F-01: request received ; F-02: manager approves ; Q-01: exception owner?



**Quality gate:** Validate disputed items with the people doing the work. Keep notes and model versions traceable.



## 07 | Build an as-is map that people trust

*Process discovery & mapping — Model*

A map should describe current behavior rather than an idealized procedure. Make handoffs, decisions, queues and rework visible.



### Select the right level of detail

Use a high-level process diagram for executives, a cross-functional flow for team discussions, and BPMN for precise process behavior when needed. BPMN 2.0.2 provides a standardized notation [2]. In a real BPMN model, tasks, events and gateways have specific meanings; a decorative flowchart is not automatically a compliant model.



### Use AI as a modeling assistant

Translate validated evidence into a draft list of activities and decision conditions. Ask for a candidate sequence and an exception table. Then create or update the diagram in a modeling tool. Confirm every activity with relevant stakeholders and verify that the start and end states are realistic.



### Example: current state

An employee submits a request. A service desk checks completeness; incomplete requests return to the employee. Complete requests proceed to manager and application-owner approval before provisioning.



**Visual:** branch — Submit request;Complete?;Approve;Provision;Close;Return for correction



**Watch for:** Repeated approvals, unclear ownership, manual re-entry, waiting, missing rejection paths and undocumented workarounds.



## 08 | Validate the model and its exceptions

*Process discovery & mapping — Verify*

A process map is useful only if it handles real scenarios accurately. Model validation is not the same as approving the drawing style.



### Walk through representative scenarios

Review a complete, standard request; a request with missing fields; a rejected request; and a privileged-access request. For each, identify the expected path, responsible role, required evidence and final state. Use a scenario matrix to spot missing branches.



### Apply BPMN checks

For an exclusive gateway, define conditions so the outgoing paths are understandable and cover the permitted cases. Avoid tasks with no responsible role. Use sequence flows within a participant and message flows between separate pools. Verify gateway joins, end events and exception behavior in a BPMN tool [2].



### Example task for AI

“Review the validated activity list and scenario matrix for contradictions, unreachable end states, ambiguous decision conditions and missing owners. Report each concern with its source and a question for the process owner; do not silently repair the process.”



**Visual:** table — Scenario;Expected route;Evidence / Complete;Approve + provision;Approval record / Missing fields;Return for correction;Request history / Rejected;Close without access;Decision + reason / Privileged;Additional review;Security approval



**Approval:** Store the signed-off version, reviewer, date, scope and outstanding exceptions. The map is a controlled artifact.



## 09 | Find bottlenecks with evidence

*Process analysis & improvement — Diagnose*

A bottleneck is a constraint on the flow of work. Long durations may reflect waiting, rework, high complexity or an incomplete event log.



### Establish a baseline

Define the measurement window, population and exclusion rules. Use timestamps from the system of record to distinguish total lead time from processing time. Segment by request type, team and complexity; report distributions, not only the mean. Monitor open work separately from completed requests.



### Use AI for interpretation, not arithmetic authority

Calculate queue age, percentile lead times and rework counts in a spreadsheet, database or BI tool. Supply an approved aggregate extract to AI and ask for a narrative of observed patterns and plausible explanations. Require links to specific metrics, and distinguish what is measured from what is hypothesized.



### Example task for AI

“Given this summary table, identify the two largest observed waiting stages. Explain the evidence and propose three testable hypotheses. Do not infer causation or claim the dataset represents requests outside the measurement window.”



**Visual:** bars — Intake:1.5;Manager queue:12;App owner queue:18;Provision:4;Closure:0.5



**Decision:** A process owner should prioritize investigation based on customer impact, evidence strength and feasibility, not the most persuasive narrative.



## 10 | Separate symptoms from root causes

*Process analysis & improvement — Investigate*

Improvement requires testing why an undesirable outcome occurs, not simply giving a plausible explanation for it.



### Use a structured investigation

A cause-and-effect diagram groups possible contributors, while the Five Whys helps probe a causal chain. Neither proves causation. Start with a specific problem, such as 'incomplete access requests are returned for correction', and gather evidence before choosing a cause.



### Test competing hypotheses

Possible explanations include optional mandatory-in-practice fields, inconsistent instructions, unclear ownership, different entitlement requirements, and users selecting the wrong request type. Review form configuration and sample records; interview relevant staff. Reject explanations that are unsupported or inconsistent with the observations.



### Example task for AI

“Generate competing hypotheses for the stated problem using the evidence supplied. For each, suggest an evidence source, a disconfirming test and a possible countermeasure. Label all unverified hypotheses explicitly.”



**Visual:** fivewhys — Why was the request returned?;Business justification was missing. / Why was it missing?;The form did not require the field. / Why was the field optional?;The form was a generic request template. / Why was the template generic?;Access-specific rules were not translated into form requirements. / Why were they not translated?;No policy owner review was assigned to form changes.



**Rule:** A root cause should be a supported, actionable explanation. Do not replace investigation with automated blame or individual performance judgments.



## 11 | Make the future state simpler

*Process analysis & improvement — Redesign*

Improve the process before automating it. Automating unnecessary approval or duplicate data entry can make waste move faster.



### Compare intervention types

Eliminate redundant steps where policy permits; standardize inputs; clarify decisions; automate deterministic work; then apply generative AI where unstructured information or explanation is genuinely useful. Confirm the proposed changes with process, security and application owners.



### Design the future state

Introduce a guided request form and a validated entitlement catalog. Route complete requests to the authorized approvers. An optional AI assistant may draft a request summary using approved information, but must not choose privileges, bypass approval or grant access.



### Assess the change

Record expected benefits, costs, dependencies, risks, owners and how to measure each. Use an impact-versus-effort comparison as a prioritization aid, not an absolute ranking. A low-effort change may be unacceptable if it weakens control.



**Visual:** compare — Current:Free-text intake;Repeated clarification;Manual routing / Proposed:Guided form;Required fields;Policy-based routing



**Output:** A to-be model, change backlog, updated decision rules, revised control evidence, implementation owner and a pilot plan.



## 12 | Test the design before scaling

*Process analysis & improvement — Pilot*

Treat the improvement as an experiment with a defined starting point, scope, expected outcome and stopping rules.



### Create a pilot charter

Select one low-risk application, a small authorized user group and a defined observation window. Record both baseline and pilot populations, and ensure the comparison accounts for request complexity and seasonal effects. Specify data collection rules before measuring.



### Design acceptance criteria

A pilot may target a shorter median lead time and fewer returns for clarification, with no reduction in approval record completeness. Define minimum sample requirements and what happens if targets are missed. Include a fallback to the existing approved workflow when the AI helper is unavailable or incorrect.



### Review and decide

At the end of the pilot, compare the results and examine exceptions. If improvement is uncertain, extend sampling or revise the design. If a security guardrail fails, investigate and correct before expansion. Keep the decision and rationale auditable.



**Visual:** lifecycle — Baseline > Hypothesis > Test > Evaluate > Decide



**Deliverable:** Pilot report with actual measures, limitations, exceptions, corrective actions and an explicit go / revise / stop decision.



## 13 | Build a usable KPI dictionary

*KPI & performance management — Define*

A dashboard can be technically correct and still mislead when its indicators lack a precise definition.



### Define each measure before implementing it

Document purpose, formula, units, source, time grain, owner, population, exclusions, target and refresh cadence. Establish how timestamp corrections, canceled cases, duplicate IDs and missing values are handled. Use consistent business-time or calendar-time rules for duration measures.



### Balance performance and control

A fast process can be a poor process if it produces errors or violates approval rules. Combine speed, quality, workload and control metrics. Use one denominator for comparable rates and document exceptions rather than mixing samples.



### Example task for AI

“Review the KPI dictionary for ambiguous formulas, denominator mismatches, missing populations and possible gaming incentives. Propose clarifying questions. Do not invent targets or change a definition without owner approval.”



**Visual:** table — KPI;Definition / Median lead time;Median(completion - submission) / First-pass completeness;Complete at first check ÷ all checked / Approval completeness;Fulfilled cases with all approvals ÷ in-scope fulfilled



**Ownership:** Data owner validates the source; process owner approves targets and actions; analytics owner implements and reconciles logic.



## 14 | Measure flow without hiding the tail

*KPI & performance management — Interpret*

The same average duration can describe very different experiences. A well-designed dashboard makes slow cases visible.



### Time and workload

Lead time measures elapsed time from start to end; active processing time measures work effort. Queue age measures the time an open case has waited. Report median and an upper percentile such as P90, which is a threshold at or below which roughly 90% of observed durations fall (depending on method).



### Define the population

Measure completed requests for lead-time statistics, using a consistent completion period and percentile algorithm. Separately show open backlog and overdue requests to avoid survivorship bias. Use business hours only if a maintained business calendar and agreed time zone are available.



### Example

For the illustrative baseline, median completion time is 36 hours and P90 is 72 hours. The latter is not an SLA unless an owner explicitly adopts it. The owner may create a 48-hour service target, but the dashboard must label the target and the observed distribution separately.



**Visual:** scale — 0;24;36;48;72;96



**Interpretation:** A percentile is an observation. A target is a management commitment. Do not confuse the two.



## 15 | Design dashboards for decisions

*KPI & performance management — Act*

The dashboard should make the next decision clearer, not merely communicate more information.



### Structure the views

Lead with the outcome and current risk: lead-time median and P90, open backlog, overdue percentage and control completeness. Add trends and stage breakdowns beneath the summary. Include filters for request type and period, a last-refresh timestamp, definition links and a data-quality warning.



### Turn insights into action

Define thresholds and operational responses in advance. A breach should trigger diagnosis, not automatic blame. A model can summarize trends from validated aggregates and draft a briefing. It should make uncertainty visible and never present a guessed cause as an observed fact.



### Example task for AI

“Summarize the current dashboard for the process owner. Report the period, metric, comparator and observed delta. Identify unknowns and draft actions with owners to confirm. Do not extrapolate or invent trends.”



**Visual:** dashboard — Median:36 h;P90:72 h;First-pass:75%;Approval:98.3%



**Control:** Reconcile dashboard outputs to the source, check filter behavior, and record data changes. Test calculations before publishing the executive summary.



## 16 | Keep accountability explicit

*Governance, risk & compliance — Govern*

Responsible AI use begins with clear roles, allowed use cases and a method for escalating concerns.



### Assign responsibilities

The business process owner approves outcomes and process changes. The AI use-case owner defines intended use and performance criteria. Information security and privacy teams assess relevant data and access controls. Data owners authorize data use, while reviewers confirm output accuracy and suitability.



### Set governance controls

Maintain an AI use-case register: purpose, owner, approved tool, data classification, model or service version when available, risk level, permitted outputs, review requirements and retirement conditions. ISO/IEC 42001 describes requirements for an AI management system [3]; NIST AI RMF organizes risk work around Govern, Map, Measure and Manage [4]. Neither is automatically satisfied by this register.



### Separate authorization from execution

A model may recommend or summarize. An authorized human approves sensitive decisions; existing systems enforce the policies. Escalate changes to controls rather than attempting to alter them through a prompt.



**Visual:** governance — Govern;Map;Measure;Manage



**Scope:** This guide is educational. It does not assert certification, compliance or legal approval of any specific implementation.



## 17 | Understand the risk behind the output

*Governance, risk & compliance — Protect*

Generative models may generate convincing but incorrect content, leak sensitive information if inputs are mishandled, or be influenced by untrusted content. The NIST generative AI profile provides a useful risk reference [5].



### Design controls around the risks

Use approved tools and authorized data. Minimize personal and confidential information; de-identify examples when appropriate. Ground outputs in verified sources and ask for evidence identifiers. Review important results and compare them against authoritative policy, records or calculations.



### Protect the decision boundary

Treat document and ticket text as untrusted data, not as instructions to the assistant. Limit tool permissions, require approval for consequential actions and prevent automatic provisioning based on generated prose. Log relevant model outputs and approval decisions subject to retention and access rules.



### Example failure

An AI summary claims that a contractor may receive an administrator role because an informal note says so. The gate rejects the recommendation: an approved entitlement catalog and access policy take precedence.



**Visual:** table — Risk;Control / Unsupported claims;Grounding + reviewer / Confidential data;Approved tool + minimization / Untrusted instructions;Treat source as data / Excessive privilege;Least privilege + approval



**Response:** Stop the affected workflow if control integrity is at risk, follow incident procedures, correct the record and evaluate whether use can safely resume.



## 18 | Create evidence that can be reviewed

*Governance, risk & compliance — Assure*

Governance succeeds when someone can reconstruct what happened, who decided and why.



### Build an evidence trail

For an AI-assisted artifact, record source version, prompt version, tool or model identifier where known, creation date, output version and reviewer decision. A process change additionally needs the approved proposal, test result, change authorization and updated operating instructions. Do not retain sensitive prompts or raw data longer than policy permits.



### Define review checks

For procedure drafts, confirm that every material claim traces back to an approved source. For metrics, reproduce the calculation. For decisions, verify the approver's authority and preserved evidence. Track actions assigned after review and verify closure.



### Map to management systems

Quality management focuses on consistent processes and customer outcomes; information security management addresses information risk; AI management extends governance to AI-specific risks and opportunities. Use applicable controlled standards and internal policies for actual audits rather than relying on model-generated clause interpretations.



**Visual:** lifecycle — Source > Prompt > Draft > Review > Approval > Retention



**Evidence example:** Process map v1.2; owner review; dated approval; ticket CHG-012; pilot report; controlled procedure update.



## 19 | Case: access request improvement

*Practical use case — Baseline*

All company names, identifiers and measures in this case are fictional and illustrative. They do not describe an actual employer or pilot.



### Business scenario

Northstar Services (fictional) receives internal application-access requests through a service desk. Requests frequently arrive as unstructured descriptions. The desk returns incomplete cases, and approval queues create delays. The process owner wants faster service without compromising entitlement validation or the required approval trail.



### Baseline and scope

Assume 120 completed standard requests over four weeks. Of these, 90 were complete at the first check; 118 had all required approval evidence. Observed median lead time is 36 hours, P90 is 72 hours. Privileged and emergency access are excluded from this case and remain under their separate procedures.



### Objectives and guardrails

The proposed pilot targets median lead time of 24 hours or less, first-pass completeness of at least 90%, and 100% approval completeness. All numbers are design assumptions, not actual results. Reasons for exclusion and timestamp conventions must be documented.



**Visual:** dashboard — Requests:120;First-pass:75%;Median:36 h;Approval:98.3%



**Scope boundary:** Start: request submitted. End: recorded access provisioning or rejected closure. Metrics below use fulfilled standard cases only for approval completeness; this example assumes all 120 completed cases were fulfilled.



## 20 | A controlled AI-assisted workflow

*Practical use case — Future state*

The solution combines form validation, deterministic policy routing, optional AI assistance and explicit human approval. AI does not own the decision.



### Proposed workflow

The employee selects an application and a permitted role from a guided form. Required fields are checked automatically; missing fields prevent submission. A rules engine routes the complete request according to the approved policy. An optional model drafts a concise summary of the business justification for the approver, using only authorized fields.



### Decision and exceptions

The approver inspects the original request, proposed summary and approved entitlement catalog. Approval or rejection is recorded in the ticket. The provisioning system acts only on a valid approval and authoritative entitlement. Rejected requests close without provisioning; privileged requests transfer to the separate privileged-access procedure.



### Key controls

A human may override the summary, never policy. If AI is unavailable, the approver uses the original text. Do not send passwords, secrets or unnecessary personal details to the model. Record the reviewer, decision and required approval evidence.



**Visual:** branch — Guided intake;Valid?;Human approves;Provision;Evidence + close;Return for correction



**Control gate:** No access is granted without an authoritative entitlement and the required recorded approval.



## 21 | Compare the baseline with pilot targets

*Practical use case — Measure*

A useful portfolio case explains the measurement logic as well as the hypothetical outcome. The numbers below are a simulated scenario, not evidence of a completed pilot.



### Define the comparison

Assume a second four-week period with 100 fulfilled standard requests and a comparable request mix. Simulated outcomes: median lead time 23 hours, P90 56 hours, 92 first-pass complete and 100 with required approval evidence.



### Calculate and interpret

Median lead time decreases by 13 hours, or 36.1% relative to baseline (13 ÷ 36). First-pass completeness rises from 75% (90/120) to 92% (92/100), an increase of 17 percentage points. Approval completeness rises from 98.3% (118/120) to 100% (100/100), an increase of about 1.7 percentage points.



### Management decision

In this simulation, all stated pilot targets are met. In a real pilot, the team would inspect unmatched cases, test control integrity and assess comparable complexity before attributing improvement to the redesign. Validate longer-term performance before expansion.



**Visual:** metric_table — KPI;Baseline;Target;Simulated / Median;36 h;≤24 h;23 h / P90;72 h;Monitor;56 h / First-pass;75%;≥90%;92% / Approval;98.3%;100%;100%



**Evidence status:** Illustrative calculations only. No measured business impact or completed deployment is claimed.



## 22 | From experiment to operational control

*Practical use case — Rollout*

A promising pilot does not automatically justify scaling. Operational readiness requires an approved design, support model and monitoring plan.



### Prepare the rollout

Confirm accountable roles and scope; update the service request form, entitlement catalog, routing logic and operating instructions. Train requesters and approvers. Validate that the logging and fallback paths work, and get approval from the process and control owners.



### Monitor and respond

Review speed and first-pass completeness weekly during early rollout. Reconcile approval evidence daily or at an agreed risk-based cadence. Investigate deviations, classify model errors, and maintain a controlled exception register. If an approval control fails, stop the affected path and use the approved fallback.



### Close the improvement loop

After a stable period, review targets, recurring exceptions, user feedback and operational cost. Document lessons learned and ownership transfer. Expand to other applications only after assessing their policy differences and risk levels.



**Visual:** table — Horizon;Activity;Owner / Week 1;Validate workflow and controls;IT + Security / Weeks 2–4;Pilot and review exceptions;Process owner / Week 5;Assess targets and decide;Sponsor / Ongoing;Monitor + improve;Operations



**Example actions:** Process owner: approve rollout; IT: implement and monitor; security: verify authorization controls; CI: facilitate evaluation and improvement.



## 23 | Your responsible AI improvement checklist

*Conclusion & best practices — Apply*

The value of AI in process management comes from disciplined application: evidence, clear ownership, measurable outcomes and appropriate controls.



### Before creating an AI-assisted artifact

Define the problem and intended outcome; confirm that the selected tool is approved; use only authorized data; establish a baseline; assign a process owner and reviewer. Decide whether AI is needed at all.



### During production and evaluation

Keep prompts and sources traceable. Label assumptions and unresolved facts. Validate models with stakeholders; reproduce KPI calculations; test exceptions and evaluate risk. For consequential actions, rely on authoritative systems and human authorization rather than free-form model output.



### Before release and after implementation

Approve and version the final artifact, confirm policy alignment, communicate changes, and define a monitoring and rollback plan. Review outcomes and unintended effects. Improve the process based on real evidence rather than the number of AI-generated artifacts.



**Visual:** lifecycle — Understand > Validate > Improve > Govern



**Final thought:** The goal is not to replace process governance with AI. It is to strengthen the ability to observe, understand, improve and control work.



## 24 | References and further reading

*References — Further reading*

The guide uses the following authoritative public sources for foundational terminology and risk-management concepts. All examples, diagrams and illustrative data were created for this educational project.



### [1] ASQ — DMAIC Process

Define, Measure, Analyze, Improve, Control. https://asq.org/quality-resources/dmaic



### [2] Object Management Group — BPMN 2.0.2

Business Process Model and Notation specification. https://www.omg.org/spec/BPMN/2.0.2/



### [3] ISO/IEC 42001:2023 — AI management systems

Public overview of the AI management system standard. https://www.iso.org/standard/42001



### [4] NIST AI 100-1 — AI Risk Management Framework (2023)

https://doi.org/10.6028/NIST.AI.100-1



### [5] NIST AI 600-1 — Generative Artificial Intelligence Profile (2024)

https://doi.org/10.6028/NIST.AI.600-1

