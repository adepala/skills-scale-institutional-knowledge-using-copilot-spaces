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

## UX/Design Leads

### Role Summary
UX/Design Leads lead user research, interaction design, visual design, and accessibility work. They ensure that solutions are usable, inclusive, and grounded in customer needs.

### Responsibilities
- Plan and conduct user research and usability testing
- Create and review flows, prototypes, and accessibility requirements
- Establish design patterns and validate the final experience
- Communicate design decisions and rationale to delivery teams

### Goals
- Improve usability, accessibility, and customer satisfaction
- Keep the experience consistent across product surfaces
- Resolve design questions early to reduce rework

### Typical Communication
- Discovery sessions and design critiques
- User research findings and design specifications
- Usability reviews with Developers and stakeholders

### Interactions with Existing Roles
- With **Product Managers**, UX/Design Leads clarify problems, propose solutions, and validate priorities and success measures.
- With **Developers**, they provide design specifications, review implementation feasibility and visual quality, and resolve interaction questions.
- With **Project Managers**, they identify design dependencies, review schedules, and participate in scope and milestone decisions.

---

## QA/Test Leads

### Role Summary
QA/Test Leads define testing strategy and quality gates across the product lifecycle. They establish confidence that releases meet functional, regression, usability, and reliability expectations.

### Responsibilities
- Define test plans, acceptance evidence, and quality metrics
- Maintain automated and manual regression coverage
- Identify quality risks and participate in release readiness reviews
- Coordinate defect triage and verify remediation

### Goals
- Prevent defects from reaching production
- Increase test coverage and release confidence
- Improve feedback speed for the delivery team

### Typical Communication
- Test plans and defect reports
- Sprint acceptance reviews and quality-readiness checks
- Release go/no-go and risk discussions

### Interactions with Existing Roles
- With **Product Managers**, QA/Test Leads clarify acceptance criteria and escalate product-quality tradeoffs.
- With **Developers**, they review testability, reproduce defects, and coordinate fixes and automation.
- With **Project Managers**, they report quality status, dependencies, and release blockers in plans and status updates.

---

## DevOps/Release Managers

### Role Summary
DevOps/Release Managers own deployment automation, environment readiness, release coordination, observability, and rollback planning. They make delivery repeatable and safe.

### Responsibilities
- Maintain CI/CD pipelines and deployment tooling
- Coordinate environment, capacity, monitoring, and rollback readiness
- Define release procedures and operational acceptance criteria
- Support incident prevention and production recovery

### Goals
- Reduce deployment risk and lead time
- Improve system reliability and operational visibility
- Create repeatable, reversible release processes

### Typical Communication
- Release plans and deployment checklists
- Environment and capacity status
- Operational readiness reviews and incident follow-ups

### Interactions with Existing Roles
- With **Product Managers**, DevOps/Release Managers explain release constraints and align deployment timing with product needs.
- With **Developers**, they define infrastructure and observability requirements and support safe implementation and recovery.
- With **Project Managers**, they report release dependencies, critical path risks, and schedule impacts.

---

## Security/Compliance Leads

### Role Summary
Security/Compliance Leads set security and compliance expectations, assess material risks, and guide remediation. They help teams deliver without introducing unacceptable security or regulatory exposure.

### Responsibilities
- Define security and compliance requirements
- Review designs, threats, exceptions, and remediation plans
- Track required approvals, audits, and release blockers
- Provide security guidance and incident coordination

### Goals
- Prevent or reduce exploitable and compliance risks
- Embed security decisions throughout delivery
- Maintain documented, reviewable evidence of control

### Typical Communication
- Threat models and risk assessments
- Compliance requirements and approval records
- Security review and remediation status

### Interactions with Existing Roles
- With **Product Managers**, they explain constraints and tradeoffs that affect scope, prioritization, and customer commitments.
- With **Developers**, they review implementations, advise on secure patterns, and verify remediation.
- With **Project Managers**, they identify approval dependencies and escalate unresolved risks or release blockers.

---

## Data/Analytics Leads

### Role Summary
Data/Analytics Leads define measurement plans, instrumentation, and success reporting. They turn project outcomes into reliable evidence for prioritization and improvement.

### Responsibilities
- Define metrics, hypotheses, and measurement plans
- Review event schemas and data-quality requirements
- Build or guide dashboards and outcome analyses
- Communicate findings and limitations to stakeholders

### Goals
- Establish trustworthy product and delivery measures
- Improve the speed and quality of outcome decisions
- Close the loop from instrumented release to learning

### Typical Communication
- Measurement plans and metric definitions
- Data-quality reviews and experiment designs
- Dashboards and outcome reports

### Interactions with Existing Roles
- With **Product Managers**, they define success metrics, validate hypotheses, and report product outcomes.
- With **Developers**, they specify instrumentation needs and address event design or data-quality issues.
- With **Project Managers**, they identify reporting dependencies and provide timely evidence for decisions and retrospectives.

---

## Customer/Support Representatives

### Role Summary
Customer/Support Representatives represent customer experience and operational readiness. They bring real-world feedback, support constraints, and adoption risks into planning and delivery.

### Responsibilities
- Summarize customer feedback and recurring support issues
- Review workflows and materials for supportability
- Help validate scenarios and assist with release communication
- Monitor adoption and customer-impact indicators

### Goals
- Improve customer confidence and supportability
- Detect usability and operational issues earlier
- Accelerate feedback between customers and delivery teams

### Typical Communication
- Customer feedback summaries and issue trends
- Support-readiness reviews and known-issue lists
- Release notes and adoption feedback

### Interactions with Existing Roles
- With **Product Managers**, they provide evidence of customer needs and help validate prioritization and outcome measures.
- With **Developers** and **QA/Test Leads**, they clarify realistic scenarios, reproduce customer issues, and verify fixes.
- With **Project Managers**, they surface adoption, support capacity, and customer-impact risks for schedules and status reporting.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

