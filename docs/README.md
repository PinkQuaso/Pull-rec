# OctoAcme Project Management Docs

Welcome to OctoAcme's centralized project management documentation. This folder contains the processes, templates, and guidance that enable our teams to deliver projects consistently, with clarity, and alignment across stakeholders.

## About OctoAcme's Approach

OctoAcme follows a structured, lifecycle-based approach to project management grounded in five core principles:

- **Customer-first prioritization:** Every decision prioritizes customer value and usability
- **Iterative delivery:** Work flows in small, testable increments to reduce risk and accelerate feedback
- **Clear ownership:** Projects have named Project Managers and Product Leads who own execution and outcomes
- **Data-informed decisions:** Success is measured through defined metrics; improvements are evidence-based
- **Psychological safety:** Teams are encouraged to share feedback, identify risks, and learn continuously

### Project Lifecycle

All OctoAcme projects progress through five phases, each with clear deliverables, decision gates, and communication touchpoints:

1. **Initiation** – Validate business needs, define success metrics, and secure stakeholder alignment via a lightweight Project One-pager
2. **Planning** – Break work into shippable increments with prioritized backlogs, clear acceptance criteria, and a Definition of Done
3. **Execution** – Build, test, and review work through structured team rhythms (daily standups, weekly syncs, sprint planning) and quality gates
4. **Release** – Deploy to production with pre-release validation, smoke testing, rollback playbooks, and stakeholder communication
5. **Close & Retrospective** – Capture learnings, convert them into actionable improvement items, and feed insights back into future planning

### Key Workflows & Communication

- **Daily standups** (15 min) focus on progress, blockers, and dependencies
- **Weekly delivery syncs** track progress updates and escalate flagged risks
- **Pull requests** are kept small (≤400 lines) with automated testing, linting, and required approvals before merge
- **Risk Register** tracks all project risks with ID, description, impact, mitigation status, and owner
- **Weekly status templates** capture progress, next steps, risks, decisions required, and escalations
- **Three-level escalation** (Team → PM → Product Lead → Sponsor) ensures blockers surface and resolve promptly

### Quality & Testing Standards

Every release meets these quality gates:

- Unit tests for new logic
- Integration tests where applicable
- End-to-end smoke tests for critical flows
- Security scanning in CI
- Manual QA for feature acceptance when needed

Quality is maintained through small, testable increments and continuous validation, reducing risk and accelerating feedback loops.

### Core Roles & Accountability

Three personas drive accountability and execution:

- **Project Managers** coordinate schedules, risks, and communications to deliver on time and within scope
- **Product Managers** define what should be built by prioritizing the backlog and measuring outcomes
- **Developers** implement features to meet acceptance criteria while maintaining code quality and identifying technical risks

---

## Documentation Index

Use the links below to find process-specific guidance for different phases of project execution:

### Getting Started
- **[Project Management Overview](octoacme-project-management-overview.md)** – Concise introduction to OctoAcme's approach, roles, and key artifacts. *Start here for onboarding.*

### Project Initiation
- **[Project Initiation Guide](octoacme-project-initiation.md)** – Steps to validate business needs, define success metrics, align stakeholders, and create a Project One-pager. Use this when kicking off a new project or feature.

### Project Planning
- **[Project Planning](octoacme-project-planning.md)** – Turn an approved initiative into an actionable plan, backlog, and milestone map. Includes risk identification and Definition of Done guidance.

### Execution & Delivery
- **[Execution & Tracking](octoacme-execution-and-tracking.md)** – Day-to-day guidance on team rhythm, workflow, quality gates, metrics, and blocker escalation. Reference this during sprint execution.

### Risk & Stakeholder Communication
- **[Risk Management & Communication](octoacme-risks-and-communication.md)** – How to identify, assess, monitor, and communicate risks and dependencies. Includes Risk Register template and escalation paths.

### Release & Deployment
- **[Release & Deployment Guide](octoacme-release-and-deployment.md)** – Standardized checklists for release types, pre-release requirements, deployment steps, rollback playbooks, and release notes.

### Learning & Continuous Improvement
- **[Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)** – How to run retrospectives, capture learnings, and convert them into actionable improvement items with clear owners and timelines.

### Roles & Personas
- **[Roles and Personas](octoacme-roles-and-personas.md)** – Detailed definitions of Project Manager, Product Manager, Developer, and other key roles, including responsibilities, goals, and typical communication patterns.

---

## How to Use These Docs

### For Onboarding
1. Start with the [Project Management Overview](octoacme-project-management-overview.md) to understand our principles and lifecycle
2. Review the [Roles and Personas](octoacme-roles-and-personas.md) to understand your role and how it connects to others
3. Bookmark this README and refer to it as you encounter each phase of a project

### For Project Execution
1. **Starting a new project?** → Use [Project Initiation Guide](octoacme-project-initiation.md) and [Project Planning](octoacme-project-planning.md)
2. **In active delivery?** → Reference [Execution & Tracking](octoacme-execution-and-tracking.md) and [Risk Management & Communication](octoacme-risks-and-communication.md) during your weekly syncs
3. **Preparing for release?** → Use the [Release & Deployment Guide](octoacme-release-and-deployment.md)
4. **Project complete?** → Follow [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) to capture lessons learned

### For Process Improvements
- Found a gap or have a suggestion? Use the [Add Content to Project Management Process Docs](.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml) issue template to propose updates
- Process improvements are reviewed, validated with stakeholders, and incorporated into this living documentation
- Small, iterative refinements to our processes keep them relevant and practical

---

## Key Artifacts & Templates

Across all OctoAcme projects, you'll create and maintain these artifacts:

| Artifact | Purpose | Phase |
|----------|---------|-------|
| **Project One-pager** | Problem statement, goals, success metrics, stakeholders, timeline | Initiation |
| **Project Charter** | Approved project plan with scope, resources, risks, dependencies | Planning |
| **Prioritized Backlog** | Ranked list of work items with acceptance criteria and estimates | Planning / Execution |
| **Risk Register** | Ongoing tracking of project risks with mitigation plans | All phases |
| **Release Plan** | Timeline, milestones, dependencies, release checklist | Planning / Release |
| **Release Notes** | Summary of changes, deployment steps, migration guidance, known issues | Release |
| **Retrospective Notes** | Learnings, action items with owners and due dates | Close |

---

## Questions or Feedback?

These docs are living artifacts. If you have questions, spot inconsistencies, or want to suggest improvements:

1. **Ask in Slack/Teams** – Quick questions about how to apply a process
2. **File an issue** – Use the [Add Content to Project Management Process Docs](.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml) template for structured feedback
3. **Contribute a PR** – Propose changes directly to the docs you maintain

Keep these docs up to date as you add new processes, refine existing ones, and learn what works best for your teams.

---

*Last updated: 2026-03-30*
