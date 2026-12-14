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

## QA Lead / Test Manager

### Role Summary
QA Leads define quality expectations and testing strategy across a project. They coordinate test planning and execution, help teams meet acceptance criteria, and provide clear release-quality signals.

### Responsibilities
- Define test strategy, coverage, quality gates, and acceptance checks
- Coordinate manual and automated test activities
- Track defects, test status, and unresolved quality risks
- Collaborate on testability during planning and design
- Recommend go/no-go quality decisions to delivery leadership

### Goals
- Prevent defects and detect issues early
- Provide consistent, evidence-based release readiness information
- Improve test coverage and reduce quality-related rework

### Typical Communication
- Test plans and quality-risk updates
- Defect triage and release readiness reviews
- Test status in sprint planning, standups, and delivery syncs

### Interactions with Existing Roles
- Works with Product Managers to clarify and validate acceptance criteria.
- Partners with Developers on testability, defect reproduction, and resolution.
- Coordinates with Project Managers on quality risks, testing capacity, and release readiness.
- Collaborates with Stakeholders on acceptance needs and significant quality trade-offs.

---

## Release Manager

### Role Summary
Release Managers coordinate planned deployments and the activities required to release software safely. They ensure release decisions are informed, documented, and communicated.

### Responsibilities
- Plan release windows and coordinate release activities
- Confirm release prerequisites and rollback readiness
- Facilitate go/no-go decisions with delivery and stakeholder leads
- Communicate release scope, timing, and status
- Track post-release verification and follow-up actions

### Goals
- Deliver releases predictably and with minimal disruption
- Make release readiness and risks visible
- Establish clear ownership for deployment and rollback decisions

### Typical Communication
- Release plans, checklists, and go/no-go reviews
- Deployment schedules and stakeholder announcements
- Post-release verification summaries

### Interactions with Existing Roles
- Works with Project Managers on schedules, dependencies, and release risks.
- Coordinates with Product Managers on release scope and stakeholder priorities.
- Confirms build readiness and deployment needs with Developers.
- Uses QA Lead evidence and defect status to inform release decisions.
- Coordinates with Support / Operations Leads on monitoring and operational handoffs.

---

## Scrum Master / Delivery Lead

### Role Summary
Scrum Masters and Delivery Leads improve team flow and remove delivery impediments. They facilitate the agreed delivery practices while helping the team and leadership resolve dependencies and improve continuously.

### Responsibilities
- Facilitate sprint or iteration ceremonies
- Remove team-level blockers and escalate unresolved impediments
- Improve workflow, delivery practices, and team health
- Help maintain a visible, prioritized backlog and realistic commitments
- Coordinate cross-team delivery dependencies

### Goals
- Increase sustainable delivery flow
- Reduce preventable delays and team-level blockers
- Strengthen accountability and continuous improvement

### Typical Communication
- Standups, planning, reviews, and retrospectives
- Dependency and blocker updates
- Delivery-flow and improvement metrics

### Interactions with Existing Roles
- Partners with Project Managers on cross-team dependencies, risks, and escalations.
- Supports Developers in maintaining flow and addressing delivery impediments.
- Works with Product Managers to refine backlog readiness and align work with outcomes.
- Brings QA, UX, and other delivery perspectives into ceremonies when they affect readiness or flow.

---

## UX/UI Designer

### Role Summary
UX/UI Designers lead customer-centered design for products and features. They translate user needs into usable interaction designs and validate them with users and delivery teams.

### Responsibilities
- Conduct or synthesize user research
- Create interaction flows, wireframes, prototypes, and visual guidance
- Validate usability and accessibility needs
- Collaborate on acceptance criteria from a user perspective
- Identify design risks and trade-offs early

### Goals
- Improve usability, accessibility, and customer value
- Reduce costly design changes during implementation
- Ensure the delivered experience matches validated user needs

### Typical Communication
- Design reviews and usability findings
- Prototypes and interaction specifications
- Accessibility and acceptance criteria discussions

### Interactions with Existing Roles
- Works with Product Managers to understand customer problems and desired outcomes.
- Partners with Developers on implementation feasibility and design-system constraints.
- Defines usability checks and acceptance details with the QA Lead.
- Consults with Project Managers on design work, dependencies, and review needs.

---

## Business Analyst

### Role Summary
Business Analysts clarify requirements and translate business needs into shared, testable understanding. They help resolve ambiguities between stakeholder expectations and delivery plans.

### Responsibilities
- Analyze business problems and current-state processes
- Document requirements, rules, constraints, and edge cases
- Facilitate requirement refinement and stakeholder validation
- Trace requirements to planned work and acceptance criteria
- Identify gaps, assumptions, and process dependencies

### Goals
- Reduce ambiguity and requirement churn
- Improve traceability from business needs to delivered outcomes
- Ensure stakeholder decisions are represented in delivery plans

### Typical Communication
- Requirements and process documents
- Refinement and decision workshops
- Requirement traceability and change summaries

### Interactions with Existing Roles
- Works with Product Managers to clarify the problem, scope, and expected value.
- Partners with Developers to explain business rules and resolve implementation questions.
- Validates requirements and edge cases with Stakeholders.
- Collaborates with the QA Lead to ensure requirements are measurable and testable.
- Highlights requirement-related risks and dependencies to Project Managers.

---

## Security Lead

### Role Summary
Security Leads establish security expectations and advise teams on risk throughout delivery. They help ensure threats and vulnerabilities are addressed before and after release.

### Responsibilities
- Define applicable security requirements and threat models
- Review architecture, implementation, and third-party dependencies
- Coordinate vulnerability remediation and security exceptions
- Advise on security quality gates and incident readiness
- Track high-priority security risks and residual exposure

### Goals
- Reduce avoidable security risk
- Integrate security review into normal delivery
- Make security decisions and exceptions explicit

### Typical Communication
- Threat models and security review findings
- Vulnerability triage and remediation plans
- Security readiness reports and incident coordination

### Interactions with Existing Roles
- Advises Developers on secure design and implementation.
- Works with the QA Lead to define security testing and validate remediation.
- Reports release-blocking or accepted security risks to Project Managers.
- Coordinates with Release Managers on security-sensitive deployment steps.
- Partners with Support / Operations Leads on monitoring and incident response.

---

## Support / Operations Lead

### Role Summary
Support / Operations Leads ensure products are supportable and operable after release. They prepare support teams, monitoring, runbooks, and incident practices so delivery handoffs are complete.

### Responsibilities
- Plan operational readiness and support coverage
- Define monitoring, alerting, runbooks, and escalation paths
- Prepare support teams for known issues and customer impact
- Coordinate incident response and post-incident follow-up
- Provide operational feedback to delivery teams

### Goals
- Improve service reliability and operational readiness
- Reduce incident response time and support confusion
- Close feedback loops between operations, support, and delivery

### Typical Communication
- Operational readiness reviews
- Support handoffs and known-issue summaries
- Incident updates and retrospectives

### Interactions with Existing Roles
- Works with Release Managers and Developers on deployment, observability, and rollback readiness.
- Coordinates with the QA Lead on known issues, support scenarios, and verification gaps.
- Provides release impacts and operational risks to Project Managers and Stakeholders.
- Shares production patterns and incidents with Product Managers for prioritization.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

