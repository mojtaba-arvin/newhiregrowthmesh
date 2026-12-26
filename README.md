# New-hire growth workspace

A role-aware onboarding and ramp-up workspace that helps new employees understand what matters in their role, find the people and knowledge they need, identify learning needs, and make progress through an agreed onboarding journey visible.

Starting a new role involves more than completing administrative tasks. New hires must understand team practices, navigate organizational knowledge, build relationships, and learn how their work connects to current projects. Relevant information is often distributed across documents, people, systems, and informal conversations. This workspace is intended to make that transition easier to navigate without replacing managers, mentors, HR teams, or the employee's own judgment.

## Product at a glance

The concept brings together four connected areas:

- **Contextual onboarding:** organize guidance around a person's role, team, manager, work context, and current projects.
- **Knowledge discovery:** help new hires find relevant policies, playbooks, product information, project context, and internal learning resources.
- **People connections:** make relevant teammates, subject-matter experts, mentors, and points of contact easier to discover.
- **Growth and progress:** surface role-related skills to learn, suggested next steps, and progress against an agreed ramp-up plan.

The intended outcome is clearer expectations, less time spent searching for basic context, more useful conversations, and a shared view of onboarding progress.

## Who it is for

- **New hires:** understand priorities, find trusted information, identify who can help, and navigate a manageable ramp-up plan.
- **Managers and team leads:** provide role-specific context, agree on expectations, and see where support or clarification may be needed.
- **Mentors and teammates:** contribute guidance and connect new colleagues to relevant knowledge and people.
- **People / HR and enablement teams:** coordinate repeatable onboarding experiences while respecting team and role differences.

## Product boundaries

This is a product concept and discovery-stage repository. It does not yet select a technical architecture, data model, integration strategy, deployment model, commercial model, or final name.

The workspace is intended to support onboarding and learning—not to make employment decisions. It must not rank employee worth, infer sensitive personal traits, make promotion or termination recommendations, or automatically judge performance. Managers and employees retain responsibility for goals, feedback, and decisions.

Employee information must be handled with purpose limitation, data minimization, clear access boundaries, explainable recommendations, and appropriate retention. A user's access to source information must be respected when that information is surfaced.

## Product documentation

- [Product overview](docs/product-overview.md)
- [Capability scope](docs/capability-scope.md)
- [Key user journeys](docs/user-journeys.md)
- [Competitive landscape](docs/competitive-landscape.md)
- [Naming status](docs/naming-status.md)
- [Product discovery questions](docs/product-discovery-questions.md)
- [Documentation index](docs/documentation-index.md)

## Current status

The product definition is intentionally exploratory. The documents describe the problem space, intended users, candidate capabilities, boundaries, and questions that need validation. They are not a commitment to build every listed capability or to adopt a particular implementation.

## Feedback and discovery

The next useful evidence is direct feedback from recent hires, managers, mentors, and people-operations teams about where onboarding breaks down, what context is difficult to find, which activities are genuinely role-specific, and how progress should be discussed without turning it into employee surveillance.


## Engineering governance and repository baseline

This repository retains its inherited engineering policies, automated checks, and repository-operating guidance. The preserved baseline documentation is available in the [engineering reference](docs/bootstrap-template-reference.md); it is distinct from this product's identity and product scope.

- [Agent operating instructions](AGENTS.md) and the [public Skill catalog](.agents/skills/README.md).
- [Gateway operation routing](docs/gateway-operation-routing.md) for privileged GitHub operations and branch lifecycle actions.
- [Pending Work recovery and Auto-merge lifecycle](docs/architecture/pending-work-recovery.md) for repository-owned work-state rules.

Privileged GitHub operations use the configured Gateway's Issue Inbox. A dedicated Gateway tool is not required: requests are submitted and read through the authenticated GitHub integration. If a direct connector action is missing, that is not a tooling blocker; route the operation through Gateway when the catalog and permissions allow it.
