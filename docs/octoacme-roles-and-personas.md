# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## QA / Release Manager

### Role Summary
The QA / Release Manager owns release readiness and coordinates evidence that the planned change is understood, tested, reversible, and ready to deploy. This role may be a named position for complex or regulated releases, or shared between a QA lead and Project Manager for smaller releases.

### Responsibilities and Decision Rights
- Define and coordinate the release test strategy and quality gates
- Collect and review test evidence, smoke-test results, approvals, and release notes
- Verify that rollback or mitigation plans are documented and actionable
- Confirm that acceptance criteria and release prerequisites are met
- May recommend delaying or rolling back a release when readiness criteria are not satisfied

### Goals
- Deliver reliable releases with minimal customer impact
- Make release readiness evidence visible and auditable
- Ensure testing and rollback plans are complete before deployment

### Typical Communication and Artifacts
- Release readiness reviews
- Test and release checklists
- Release notes and rollback plans
- Deployment status updates

### Interactions and Handoffs
- **Developers:** receive completed implementation, test evidence, migration guidance, and known risks.
- **Product Managers:** confirm scope, acceptance, and customer-facing changes.
- **Project Managers:** coordinate windows, dependencies, approvals, communications, and escalation.
- **QA/Testing:** align test coverage, acceptance verification, and defect status.
- **Stakeholders:** communicate release timing, expected impact, and support requirements.

**When needed:** Start defining release ownership during planning and assign it before execution for any production release; use a named owner for high-risk or cross-team releases.

---

## UX / Design

### Role Summary
UX / Design translates customer needs into usable flows and prototypes, and ensures usability is represented in planning and acceptance criteria. This role is named when sustained experience design is needed and otherwise shared among Product, research, or delivery team members.

### Responsibilities and Decision Rights
- Research users and translate insights into flows, wireframes, and prototypes
- Define usability and accessibility acceptance criteria
- Evaluate design quality and recommend improvements before implementation
- Partner on scope trade-offs that affect user experience
- Own the approved interaction and visual design within the agreed product scope

### Goals
- Improve usability, accessibility, and customer understanding
- Reduce rework caused by unclear or untested experience decisions
- Produce design decisions that are feasible and measurable

### Typical Communication and Artifacts
- Discovery findings, journey maps, and prototypes
- Wireframes, design specifications, and accessibility criteria
- Usability reviews and design handoffs

### Interactions and Handoffs
- **Developers:** provide implementation specifications and resolve feasibility constraints together.
- **Product Managers:** validate customer problems, priorities, and value trade-offs.
- **Project Managers:** surface design dependencies, review timelines, and track decisions.
- **QA/Testing:** agree on usability and accessibility acceptance checks.
- **Stakeholders:** present proposed experiences and obtain approvals as required.

**When needed:** Engage during initiation or discovery and remain involved through implementation when customer workflows, interfaces, or accessibility are in scope.

---

## Security Lead

### Role Summary
The Security Lead defines security expectations, evaluates threats and sensitive dependencies, and guides remediation. The role should be named for security-sensitive work and may otherwise be shared with a designated security reviewer or engineering lead.

### Responsibilities and Decision Rights
- Define applicable security requirements and review threat models
- Identify sensitive dependencies, vulnerabilities, and residual risks
- Guide prioritization and remediation of security findings
- Recommend escalation or release conditions when risk is unacceptable
- Confirm that required security evidence and approvals are complete

### Goals
- Reduce security risk without blocking necessary delivery
- Make security ownership and residual risk explicit
- Improve secure design and remediation consistency

### Typical Communication and Artifacts
- Threat models and security requirements
- Vulnerability and remediation reviews
- Security approvals and risk escalations

### Interactions and Handoffs
- **Developers:** advise on secure design and verify remediation of findings.
- **Product Managers:** explain risk and support prioritization trade-offs.
- **Project Managers:** add security work and dependencies to plans and escalate unresolved risk.
- **QA/Testing:** align security test coverage and acceptance evidence.
- **Stakeholders:** communicate material residual risk and require approval when policy or impact warrants it.

**When needed:** Assign for projects involving sensitive data, authentication, external integrations, regulated environments, or elevated threat exposure.

---

## Data Analyst

### Role Summary
The Data Analyst defines how success will be measured, validates metrics and instrumentation, and interprets outcomes. This role is named for data-intensive initiatives and shared with Product or engineering for smaller projects.

### Responsibilities and Decision Rights
- Create and maintain the measurement plan and metric definitions
- Validate data quality, instrumentation, and attribution assumptions
- Analyze delivery and product outcomes against success criteria
- Recommend evidence-based follow-up actions and experiments
- Own interpretation of agreed project metrics, while Product owns prioritization decisions

### Goals
- Connect project activity to measurable outcomes
- Improve confidence in product decisions and reporting
- Detect data-quality issues before they affect decisions

### Typical Communication and Artifacts
- Measurement and instrumentation plans
- Dashboards and experiment or outcome analyses
- Success-metric reviews and learning summaries

### Interactions and Handoffs
- **Developers:** specify event or telemetry needs and validate implementation.
- **Product Managers:** define success hypotheses and use findings for prioritization.
- **Project Managers:** include measurement milestones and dependencies in plans.
- **QA/Testing:** verify instrumentation and relevant data-quality conditions.
- **Stakeholders:** provide concise evidence of outcomes and caveats.

**When needed:** Engage during planning when success depends on usage, behavioral, operational, or financial measurements, and continue through outcome evaluation.

---

## Support / Customer Operations

### Role Summary
Support / Customer Operations represents operational and customer impacts, prepares teams and users for change, and supports incident readiness. This role is named for customer-facing or operationally significant releases and may be shared across support and operations teams otherwise.

### Responsibilities and Decision Rights
- Identify customer, support, documentation, and training impacts
- Prepare escalation paths, support guidance, and operational runbooks
- Verify that support and operations teams can handle expected volume and incidents
- Recommend release readiness actions based on customer or operational risk
- Own support preparation and frontline escalation coordination within agreed scope

### Goals
- Improve adoption and reduce avoidable customer friction
- Ensure support teams can diagnose and escalate issues quickly
- Surface operational risks before and after release

### Typical Communication and Artifacts
- Support readiness reviews
- Help content, training, and runbooks
- Customer-impact summaries and escalation matrices

### Interactions and Handoffs
- **Developers:** receive known issues, troubleshooting guidance, fixes, and technical escalation paths.
- **Product Managers:** align messaging, documentation, priorities, and customer feedback.
- **Project Managers:** coordinate readiness activities, dependencies, and release communications.
- **QA/Testing:** validate support scenarios and document known issues or workarounds.
- **Stakeholders:** communicate customer impact and gather operational or customer commitments.

**When needed:** Include for customer-facing launches, material workflow changes, support-process changes, or releases likely to generate incidents or high support volume.

---

## Executive Sponsor

### Role Summary
The Executive Sponsor confirms strategic alignment and provides authority for major trade-offs or escalations. This role is normally named for initiatives that require executive sponsorship or material organizational investment.

### Responsibilities and Decision Rights
- Confirm that the project remains aligned with organizational priorities
- Approve or reject major scope, investment, and strategic trade-offs
- Resolve escalations that exceed delivery-team authority
- Remove organizational barriers and reinforce sponsorship commitments
- Hold Product and Project leadership accountable for presenting evidence, options, and impact

### Goals
- Maintain strategic alignment and executive confidence
- Enable timely decisions on high-impact trade-offs
- Protect outcomes from avoidable organizational delay

### Typical Communication and Artifacts
- Executive briefings and decision requests
- Strategic milestone updates
- Escalation summaries with options and impact assessments

### Interactions and Handoffs
- **Developers:** receive relevant constraints and major decisions without bypassing delivery ownership.
- **Product Managers:** obtain evidence on outcomes, options, and product trade-offs.
- **Project Managers:** receive delivery status, risks, decisions needed, and escalation context.
- **QA/Testing:** receive any material quality or release-risk implications that require executive decision.
- **Stakeholders:** align affected groups on approved direction and commitments.

**When needed:** Assign for major initiatives, material funding or scope decisions, cross-organization commitments, or sponsor-level escalation points.

---

## Role Assignment Guidance

A role should be assigned when the work is part of a project risk, quality gate, customer commitment, or approval point—not merely because a persona exists. Assign a named person for complex or high-impact responsibilities, and document a shared owner with an accountable individual for smaller projects. The Project Manager maintains the responsibility map, while the Product Manager remains accountable for value and prioritization. Avoid overlapping decision rights by recording the accountable role and required handoffs in the project plan.

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
