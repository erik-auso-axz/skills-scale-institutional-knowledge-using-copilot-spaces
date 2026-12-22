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

## Additional delivery personas

Projects may assign any of the following personas when their scope, risk, or organizational context requires them. Responsibilities may be shared or assigned to an existing role, but the accountable owner should be explicit in the project plan.

### Decision and escalation boundaries

| Topic | Accountable decision owner | Escalate to |
| --- | --- | --- |
| Product scope and priority | Product Manager | Sponsor or Product Lead for major outcome or priority conflicts |
| Schedule, dependencies, and delivery coordination | Project Manager | Product Lead, dependent teams, or Sponsor based on impact |
| Delivery process and team impediments | Scrum Master / Delivery Facilitator | Project Manager for cross-team or schedule issues |
| UX, accessibility, and interaction direction | UX / Design Lead | Product Manager for trade-offs against outcomes |
| Architecture and technical approach | Engineering Lead / Technical Lead | Project Manager and Product Manager for feasibility or schedule trade-offs |
| Quality gates and acceptance evidence | QA / Test Lead | Product Manager for scope exceptions; Project Manager for release impact |
| Security requirements and remediation priority | Security Lead / Security Champion | Engineering Lead and Project Manager; Sponsor or Security on-call for incidents |
| Release timing and operational go/no-go | Release Manager / Operations Lead | Project Manager and Product Manager for customer or business impact |
| Business requirements and process rules | Business Analyst / Business Lead | Product Manager or Sponsor for unresolved policy or priority conflicts |
| Customer-impact communications and support readiness | Support / Customer Success Representative | Project Manager and Product Manager for release or support escalations |

Accountable owners make or recommend the decision within their domain. Advisory roles provide evidence and options but do not silently transfer ownership. Cross-domain conflicts follow the existing escalation paths: team or delivery lead, Project Manager, Product Lead or Sponsor, and the security incident process when applicable.

## Scrum Master / Delivery Facilitator

### Role Summary
The Scrum Master or Delivery Facilitator helps the team maintain healthy delivery flow, facilitates agreed ceremonies, and removes impediments.

### Responsibilities
- Facilitate sprint planning, standups, reviews, and retrospectives
- Surface blockers, team dependencies, and delivery risks
- Coach the team on process usage and continuous improvement
- Protect the team from avoidable interruptions while preserving stakeholder alignment

### Goals
- Improve predictability and sustainable delivery pace
- Increase collaboration and remove recurring impediments
- Encourage self-organization and blameless learning

### Typical Communication
- Daily team facilitation and retrospective notes
- Impediment and dependency updates
- Delivery flow and improvement recommendations

### Interactions with existing roles
- Partners with the Project Manager on schedules, dependencies, risks, and escalations
- Supports the Product Manager by ensuring backlog items are ready for team discussion
- Works with Developers and QA to remove team-level blockers and improve Definition of Done

---

## UX / Design Lead

### Role Summary
The UX / Design Lead owns usability, accessibility, interaction quality, and visual consistency for the product.

### Responsibilities
- Lead discovery, user flows, prototypes, and usability validation
- Translate research and customer needs into design requirements
- Define accessibility and interaction standards
- Collaborate on acceptance criteria and review implementation for design fidelity

### Goals
- Deliver usable, accessible, and consistent experiences
- Reduce rework caused by unclear or unvalidated interaction decisions
- Increase confidence in solution usability before and after release

### Typical Communication
- Design reviews and prototypes
- Research findings and usability feedback
- Accessibility criteria and implementation guidance

### Interactions with existing roles
- Works with the Product Manager to turn customer outcomes into validated experience requirements
- Partners with Developers on feasible implementation and with QA on usability and accessibility acceptance
- Supplies the Project Manager with design dependencies and review milestones

---

## Engineering Lead / Technical Lead

### Role Summary
The Engineering Lead provides technical direction, guides architecture decisions, and represents delivery feasibility.

### Responsibilities
- Define and communicate architecture and technical approach
- Identify technical dependencies and risks
- Guide implementation standards and design reviews
- Coordinate technical trade-offs with delivery and product stakeholders

### Goals
- Maintain a reliable, secure, and maintainable technical foundation
- Improve delivery feasibility and reduce architectural rework
- Build consistent engineering practices across teams

### Typical Communication
- Technical design and architecture documents
- Design and code review facilitation
- Technical risk and dependency updates

### Interactions with existing roles
- Aligns with the Product Manager on scope trade-offs and the Project Manager on technical dependencies and schedules
- Supports Developers through technical guidance and review
- Coordinates with QA on testability and with Security on secure implementation

---

## QA / Test Lead

### Role Summary
The QA / Test Lead defines the quality strategy and verifies that delivered work meets functional and non-functional acceptance criteria.

### Responsibilities
- Define test strategy, coverage, and release-quality gates
- Clarify acceptance criteria and edge cases
- Coordinate unit, integration, end-to-end, and manual test activities
- Report quality risks and validate fixes before release

### Goals
- Prevent defects from reaching customers
- Make quality status visible and measurable
- Improve testability and release confidence

### Typical Communication
- Test plans and quality reports
- Acceptance criteria reviews
- Defect, coverage, and release-readiness updates

### Interactions with existing roles
- Partners with the Product Manager to clarify expected behavior and with Developers to build testable solutions
- Works with the UX / Design Lead on usability and accessibility validation
- Provides the Project Manager with quality risks and release evidence

---

## Security Lead / Security Champion

### Role Summary
The Security Lead or Security Champion identifies security requirements, supports threat assessment, and promotes secure delivery practices.

### Responsibilities
- Identify relevant security requirements and threats
- Review architecture and implementation for security risks
- Coordinate vulnerability triage and required remediation
- Support incident response and security-related release checks

### Goals
- Reduce security risk and attack surface
- Improve security ownership within delivery teams
- Ensure identified vulnerabilities have accountable remediation

### Typical Communication
- Security assessments and threat models
- Vulnerability and remediation reports
- Incident and escalation updates

### Interactions with existing roles
- Advises the Engineering Lead and Developers on secure design and implementation
- Works with the Product Manager on risk trade-offs and with the Project Manager on mitigation plans
- Coordinates release concerns with the Release Manager / Operations Lead and QA

---

## Release Manager / Operations Lead

### Role Summary
The Release Manager or Operations Lead coordinates deployment readiness, release execution, observability, and rollback planning.

### Responsibilities
- Maintain release plans and deployment schedules
- Coordinate environment readiness and release approvals
- Verify smoke tests, monitoring, rollback, and recovery procedures
- Communicate release status to operations and support stakeholders

### Goals
- Increase deployment reliability and reduce recovery time
- Make release readiness and operational ownership explicit
- Improve coordination across technical and business stakeholders

### Typical Communication
- Release checklists and deployment plans
- Go/no-go and post-deployment reports
- Rollback and incident coordination

### Interactions with existing roles
- Partners with the Project Manager on release timing and stakeholder communication
- Confirms test and quality evidence with QA and technical readiness with the Engineering Lead
- Coordinates operational feedback with Support / Customer Success and security response with the Security Lead

---

## Business Analyst / Business Lead

### Role Summary
The Business Analyst or Business Lead translates business needs into actionable requirements and validates that delivery produces the intended outcome.

### Responsibilities
- Gather and analyze business requirements and constraints
- Define process flows, rules, and success measures
- Facilitate clarification between stakeholders and delivery teams
- Validate delivered behavior and support outcome measurement

### Goals
- Improve requirement clarity and traceability
- Reduce ambiguity in business rules and stakeholder expectations
- Strengthen alignment between delivered capabilities and business outcomes

### Typical Communication
- Requirements and process documentation
- Stakeholder workshops and decision records
- Business validation and outcome reports

### Interactions with existing roles
- Works with the Product Manager to clarify outcomes and priorities
- Supplies Developers and QA with detailed rules and edge cases
- Supports the Project Manager with stakeholder decisions and requirement dependencies

---

## Support / Customer Success Representative

### Role Summary
The Support / Customer Success Representative represents customer experience and operational readiness, bringing feedback and known issues into planning and delivery.

### Responsibilities
- Represent recurring customer problems and support trends
- Help prepare support documentation, training, and readiness activities
- Communicate known issues and release impact
- Validate that solutions address customer needs

### Goals
- Improve the operational readiness of releases
- Reduce avoidable customer impact and support demand
- Create a fast feedback loop from customers to the delivery team

### Typical Communication
- Customer feedback and support trend reports
- Release readiness and known-issue updates
- Support enablement materials

### Interactions with existing roles
- Provides customer evidence and feedback to the Product Manager
- Coordinates documentation and go-live readiness with the Release Manager / Operations Lead
- Partners with QA on issue reproduction and with the Project Manager on communication and escalation

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Assign an owner for each persona used by a project, and document whether responsibilities are dedicated or shared.

