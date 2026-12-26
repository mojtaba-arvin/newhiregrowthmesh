# Capability scope

This document separates the product's intended problem areas from capabilities that still require discovery. Inclusion here indicates a candidate capability, not a committed implementation.

## Candidate capability areas

### 1. Role-aware onboarding context

Potential capabilities:

- Present an onboarding path based on role, team, manager, work context, and agreed responsibilities.
- Explain the purpose and expected outcome of each onboarding activity.
- Distinguish organization-wide essentials from team-specific and role-specific guidance.
- Allow managers and employees to adapt the sequence when priorities or responsibilities change.
- Make the owner and review date of important guidance visible.

### 2. Organizational knowledge discovery

Potential capabilities:

- Help users locate relevant policies, playbooks, product documentation, team practices, and project context.
- Present a concise explanation of why a resource may be relevant.
- Link to the authoritative source rather than silently copying uncontrolled content.
- Show source attribution and freshness information where available.
- Identify when no reliable answer is available and direct the employee to an appropriate person.

Candidate knowledge sources and integrations are undecided. Any future connector must preserve source permissions, access revocation, and applicable retention requirements.

### 3. People and relationship discovery

Potential capabilities:

- Explain team structures and responsibilities relevant to the new hire.
- Surface likely points of contact for a topic based on explicit ownership or approved organizational information.
- Suggest introductions to teammates, mentors, or subject-matter experts.
- Clarify why a person is suggested and avoid implying that the person has agreed to provide support.
- Let employees and managers correct inaccurate or outdated relationship information.

The product should not infer private relationships, personal characteristics, or availability from incidental activity.

### 4. Skill and learning guidance

Potential capabilities:

- Describe role-related knowledge and skills that may be useful for the employee's agreed responsibilities.
- Connect learning resources to specific work tasks or goals.
- Surface possible learning gaps as questions for discussion.
- Let employees and managers confirm, dismiss, or revise suggested learning priorities.
- Track agreed learning activities without presenting completion as proof of competence.

Skill definitions, evidence standards, and any assessment method remain open questions. The product must not infer capability or performance from passive monitoring.

### 5. Shared ramp-up progress

Potential capabilities:

- Show agreed milestones, activities, owners, and target dates.
- Distinguish not started, in progress, completed, blocked, and intentionally deferred work.
- Capture employee-reported confidence or questions when voluntarily provided.
- Highlight missing context, access, or support as process issues.
- Provide a shared view that the employee and manager can discuss and correct.

Progress should be contextual and descriptive. Avoid a single readiness score, hidden ranking, or automated employment recommendation.

## Explicit exclusions

The current product concept does not include:

- Applicant tracking, candidate sourcing, recruiting, or offer management.
- Payroll, benefits administration, time tracking, or employee-record administration.
- Automated performance reviews, promotion decisions, compensation recommendations, or termination decisions.
- Employee surveillance, keystroke or activity monitoring, sentiment inference, or productivity scoring.
- Personality profiling, sensitive-trait inference, or opaque employee ranking.
- A replacement for the organization's LMS, HRIS, identity provider, project-management system, or knowledge repository.
- Automatic changes to HR records, access permissions, job assignments, or manager relationships.
- A guarantee that a person is competent or fully productive because tasks were completed.

## Capability maturity

| Area | Current status | Evidence needed |
|---|---|---|
| Role-aware onboarding | Concept | Interviews and examples of role-specific onboarding plans |
| Knowledge discovery | Concept | Resource-finding tasks, source permissions, freshness and trust requirements |
| People discovery | Concept | Validated ownership data and employee expectations about introductions |
| Skill guidance | Concept | Role-specific skill frameworks and acceptable human review |
| Progress visibility | Concept | Shared definitions of milestones, blockers, and useful progress signals |

## Cross-cutting quality requirements

- Clear purpose and user benefit for every collected data element.
- Least-privilege access and source-permission enforcement.
- Explainable suggestions with source links and correction paths.
- Human confirmation for goals, skill priorities, and consequential interpretations.
- Accessibility and usability for different work arrangements and levels of digital confidence.
- Localization and organizational terminology support, if validated as necessary.
- Data minimization, retention limits, deletion workflows, and auditability appropriate to the eventual context.

## Open product boundary

It remains undecided whether the best initial product is a focused new-hire guide, a manager-led onboarding workspace, a knowledge and people discovery layer, or a combination. Discovery should identify one narrow workflow with clear value before the capability set is expanded.
