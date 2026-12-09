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

## Release Manager

### Role Summary
Release Managers coordinate release readiness and ensure deployments are executed safely, predictably, and with clear stakeholder communication.

### Responsibilities
- Coordinate release calendars and deployment windows
- Confirm that acceptance criteria, CI checks, and security scans are complete
- Prepare rollback and mitigation plans
- Coordinate staging and production deployments
- Communicate release status, known issues, and post-deployment verification results

### Goals
- Reduce deployment risk and improve production reliability
- Provide predictable, observable, and reversible releases
- Keep delivery and support teams aligned on release readiness

### Typical Communication and Interactions
- Partners with Developers to confirm release contents and technical readiness
- Works with QA/Testing on smoke-test evidence and acceptance
- Coordinates timing and risk communication with the Project Manager
- Provides handoffs and operational context to Operations/Support Leads and on-call teams
- Escalates release failures or critical incidents through the established incident process

---

## Scrum Master / Delivery Lead

### Role Summary
Scrum Masters or Delivery Leads facilitate team cadence, remove delivery impediments, and coach the team toward effective, iterative delivery.

### Responsibilities
- Facilitate sprint planning, standups, reviews, and retrospectives
- Identify and remove delivery impediments
- Support realistic capacity planning and a sustainable pace
- Coach teams on agile practices and continuous improvement
- Make dependencies and blockers visible to delivery leadership

### Goals
- Improve team flow and predictable delivery
- Increase collaboration and transparent problem-solving
- Reduce avoidable process and coordination delays

### Typical Communication and Interactions
- Partners with the Project Manager on schedules, dependencies, risks, and escalations
- Works with Developers to clarify capacity, blockers, and delivery constraints
- Collaborates with Product Managers to maintain a healthy, prioritized backlog
- Supports QA/Testing by ensuring quality activities are incorporated into each iteration
- Facilitates retrospectives and tracks improvement actions to completion

---

## UX/Design Lead

### Role Summary
UX/Design Leads translate customer and business needs into usable workflows, interaction patterns, prototypes, and visual specifications.

### Responsibilities
- Research customer needs and validate usability assumptions
- Create flows, wireframes, prototypes, and design specifications
- Maintain accessible, consistent design patterns
- Incorporate feedback from users and stakeholders
- Support implementation and acceptance of designed experiences

### Goals
- Improve usability, accessibility, and customer satisfaction
- Reduce rework caused by unclear or unvalidated experience decisions
- Create consistent experiences across product features

### Typical Communication and Interactions
- Partners with Product Managers to translate outcomes into user journeys and requirements
- Collaborates with Developers on feasibility and implementation details
- Works with QA/Testing to define usability and acceptance expectations
- Presents designs and trade-offs to Stakeholders for alignment
- Uses Data/Analytics Leads to evaluate prototypes and post-release usage

---

## Data/Analytics Lead

### Role Summary
Data/Analytics Leads define the measures, instrumentation, and analysis needed to assess project outcomes and customer behavior.

### Responsibilities
- Define success metrics and measurement plans
- Specify events and instrumentation requirements
- Analyze delivery and adoption data
- Identify trends, anomalies, and opportunities for improvement
- Communicate evidence and recommendations to decision-makers

### Goals
- Improve the quality and use of data-driven decisions
- Ensure project outcomes can be observed and measured
- Connect delivery activity to customer and business impact

### Typical Communication and Interactions
- Works with Product Managers to refine success metrics and validate product hypotheses
- Advises Project Managers on status, trends, delivery health, and measurable risks
- Collaborates with Developers on instrumentation and data quality
- Supports QA/Testing with data-based validation where applicable
- Shares findings and recommendations with Stakeholders

---

## Security Lead

### Role Summary
Security Leads ensure that product, infrastructure, and operational decisions address security risks throughout the project lifecycle.

### Responsibilities
- Define applicable security requirements and controls
- Review threats, dependencies, and implementation risks
- Coordinate security testing and scans
- Support incident triage, remediation, and escalation
- Promote secure design and engineering practices

### Goals
- Reduce security risk and exposure
- Identify and address vulnerabilities before and after release
- Ensure consistent security response and accountability

### Typical Communication and Interactions
- Partners with Developers on secure design, implementation, and remediation
- Works with QA/Testing on security test coverage and validation
- Advises the Project Manager and Product Manager on security risks and release decisions
- Coordinates security incidents with Operations/Support and on-call teams
- Escalates material risks to Security on-call and relevant Stakeholders

---

## Operations/Support Lead

### Role Summary
Operations/Support Leads ensure operational readiness, provide production feedback, and coordinate support and incident response after delivery.

### Responsibilities
- Assess monitoring, alerting, support, and runbook readiness
- Prepare support teams for launches and known issues
- Triage and communicate production issues
- Coordinate incident response and operational follow-up
- Feed support trends and customer impact into backlog decisions

### Goals
- Improve production stability and support effectiveness
- Reduce time to detect and resolve incidents
- Create a clear feedback loop from operations to product and engineering

### Typical Communication and Interactions
- Partners with Developers and QA/Testing on operational acceptance, observability, and fixes
- Works with Release Managers on deployment readiness and post-release verification
- Coordinates risks and incidents with the Project Manager and Stakeholders
- Shares customer and operational insights with Product Managers
- Leads or supports incident communication and post-incident reviews

---

## Business Analyst

### Role Summary
Business Analysts clarify business needs, process impacts, requirements, and traceability so delivery teams can implement the intended outcome consistently.

### Responsibilities
- Gather and analyze stakeholder requirements
- Document workflows, processes, rules, and dependencies
- Refine backlog items and acceptance criteria
- Maintain traceability from need to solution and validation
- Identify requirement gaps and process changes early

### Goals
- Improve requirement clarity and shared understanding
- Reduce ambiguity and rework
- Ensure implemented features support the intended business process

### Typical Communication and Interactions
- Partners closely with Product Managers to refine outcomes, requirements, and priorities
- Works with Project Managers to expose dependencies, assumptions, and delivery risks
- Collaborates with UX/Design and Developers to translate needs into workable solutions
- Supports QA/Testing with traceability and acceptance scenarios
- Clarifies impacts and decisions with Stakeholders

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Assign roles based on project needs; roles may be combined for smaller teams while maintaining clear accountability.
