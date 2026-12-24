Create a comprehensive `DEVELOPER_HANDOVER.md` document in the root of this project's GitHub repository.

The purpose of this document is to enable Lovable, human developers and external AI coding agents (including OpenAI Codex, Claude Code and GitHub Copilot) to collaborate safely, efficiently and consistently on this project through its GitHub repository.

This must be a living, project-specific document, based on an inspection of the existing codebase, architecture, integrations, dependencies and configuration. Avoid generic guidance where project-specific information is available.

## 1. Project overview

Document:
- Project purpose and business objectives.
- Technology stack.
- Application architecture.
- Key directories and their responsibilities.
- External services and integrations.
- Authentication and authorisation mechanisms.
- Hosting and deployment arrangements.
- Development, test and production environments.

## 2. Division of responsibilities

Establish Lovable as the primary development environment for:

- Backend functionality.
- Database schema changes and migrations.
- Row Level Security (RLS) policies.
- Supabase Edge Functions.
- Authentication and authorisation changes.
- AI models, prompts, agents and AI integrations.
- Secrets and environment configuration.
- Backend integrations and scheduled jobs.
- Security-sensitive architectural changes.

Human developers and external AI coding agents may work independently on:

- Frontend components and pages.
- UI/UX improvements.
- Styling and responsive design.
- Accessibility improvements.
- Frontend validation.
- Client-side performance improvements.
- Tests.
- Documentation.
- Non-breaking frontend refactoring.
- Bug fixes that fall within these boundaries.

Where a change spans these responsibilities, developers must document the required backend changes and refer them to Lovable rather than independently modifying protected functionality.

Identify the specific files, directories and configuration areas within this repository that are considered protected, shared or unrestricted.

## 3. GitHub collaboration and branching

Define a consistent GitHub workflow:

- Treat `main` as the stable integration branch and the branch synchronised with Lovable, unless the project uses a different configuration.
- External developers and AI coding agents must not commit directly to `main`.
- Create a dedicated branch for each feature, bug fix or development task.
- Always start work from an up-to-date version of the integration branch.
- Use descriptive branch names, for example:
  - `feature/customer-search`
  - `fix/invoice-validation`
  - `refactor/dashboard-components`
  - `docs/developer-guide`
- Make small, logical commits with meaningful commit messages.
- Submit changes through pull requests.
- Resolve merge conflicts carefully without discarding other contributors' work.
- Require appropriate review and successful checks before merging.
- Do not force-push, rewrite shared history or bypass configured branch protections.
- Delete development branches once their changes have been successfully merged.

Explain how changes merged through GitHub become available to Lovable and how to confirm that synchronisation has completed.

Avoid concurrent Lovable and external development on overlapping areas of the application.

## 4. AI coding agent ground rules

All external AI coding agents must:

- Read this document before undertaking any development work.
- Inspect the existing implementation before proposing changes.
- Check the current branch, repository status and recent commits.
- Respect the division of responsibilities and protected areas.
- Follow established architectural patterns and coding conventions.
- Make the smallest reasonable change to satisfy the task.
- Reuse existing components, utilities and services where appropriate.
- Avoid unrelated refactoring or unsolicited architectural changes.
- Never overwrite, revert or remove another contributor's work without explicit approval.
- Never assume that an undocumented API, database field or service exists.
- Stop and request clarification if requirements conflict with the established architecture or development boundaries.
- Never merge their own pull requests without explicit authorisation.
- Report any changes required outside their permitted scope.

Agents must not treat access to a file or service as permission to modify it.

## 5. Database and API contracts

Document the boundaries between frontend and backend, including:

- Database tables and their intended purposes.
- Important relationships.
- Edge Function interfaces.
- API endpoints and expected request and response structures.
- Authentication requirements.
- Generated database types.
- Error-handling conventions.

External developers must not independently change these contracts.

Where frontend functionality requires a new or amended backend capability, the developer should produce a clear change request for Lovable, including the proposed interface and acceptance criteria.

## 6. Development environment

Provide practical, verified instructions for:

- Cloning the repository.
- Installing dependencies.
- Installing the required runtime and tooling versions.
- Configuring a local development environment.
- Starting the application locally.
- Building the application.
- Running linting, type checking and automated tests.
- Troubleshooting common development issues.

Document required environment variable names and their purposes, but never include actual credentials, tokens or secret values.

Clearly identify whether local development connects to shared or production services and the restrictions that apply.

## 7. Coding standards

Document the project's existing conventions for:

- TypeScript and JavaScript.
- React components.
- Directory and file organisation.
- Naming conventions.
- State management.
- Data fetching and caching.
- Error handling.
- Logging.
- Styling and design system.
- Accessibility.
- Responsive layouts.
- Dependency management.

New functionality should be consistent with the existing application rather than introducing competing frameworks, libraries or architectural patterns.

## 8. Security and data protection

Establish mandatory rules covering:

- Protection of customer and personal data.
- Secrets and credentials management.
- Least-privilege access.
- Authentication and authorisation.
- Row Level Security.
- Input validation.
- Dependency vulnerabilities.
- Logging and prevention of sensitive data exposure.
- Use of production data during development.
- Prohibition of destructive operations without explicit approval.

Do not introduce workarounds that weaken existing security controls.

## 9. Testing and quality gates

Define the minimum checks required before a pull request can be considered ready:

- Successful application build.
- TypeScript type checking.
- Linting.
- Relevant automated tests.
- Regression testing of affected functionality.
- Verification of responsive behaviour where applicable.
- Review of security and data protection implications.

Clearly distinguish between checks that are already implemented and those that are recommended for future implementation.

## 10. Pull request requirements

Every pull request should include:

- Summary of the change.
- Business or technical rationale.
- Description of affected functionality.
- Key files or components changed.
- Testing undertaken and results.
- Screenshots for significant UI changes.
- Known limitations or outstanding issues.
- Security and deployment implications.
- Any associated backend change requests for Lovable.

## 11. Deployment and release management

Document:

- The current deployment process.
- How GitHub changes interact with Lovable.
- Whether merging automatically triggers any deployments.
- The distinction between development, preview and production environments.
- Release approval requirements.
- Post-deployment verification.
- Rollback and recovery procedures.

Merging code and releasing it to production should be treated as separate decisions where the platform permits.

## 12. Documentation and ongoing maintenance

This document must remain the authoritative development collaboration guide for the project.

It should be updated whenever there is a material change to:

- Architecture.
- Technology stack.
- Development responsibilities.
- Database or API contracts.
- Development workflow.
- Deployment processes.
- Security controls.

Create a short root-level `AGENTS.md` file, or update it if one already exists, instructing AI coding agents to read and comply with `DEVELOPER_HANDOVER.md` before undertaking any work.

## Acceptance criteria

The resulting documentation must:

- Be specific to this project and its current implementation.
- Be understandable by both human developers and AI coding agents.
- Clearly define what contributors may and may not modify.
- Provide actionable development and collaboration instructions.
- Distinguish existing controls from proposed improvements.
- Explicitly identify any assumptions, unknowns or areas requiring clarification.
- Contain no credentials or sensitive customer information.

For this task, only create or update the documentation files. Do not modify application code, database schemas, configuration, deployment settings, GitHub branch protection rules or infrastructure.

On completion, provide a summary of the documents created and highlight any gaps in the current development or collaboration arrangements that require attention.
