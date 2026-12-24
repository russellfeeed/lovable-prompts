# The hybrid Lovable development playbook

**For Lovable users who want to reduce development costs without moving their entire application away from Lovable.**

You don't need to be an experienced developer or know Git commands to get started. Use Lovable for the backend, database, authentication and in-app AI, and an external coding agent for suitable frontend changes, tests and documentation. GitHub keeps the two working on the same codebase.

```text
Lovable  <---->  GitHub (main)  <---- pull request ----  Coding agent (feature branch)
```

The `main` branch is assumed throughout this guide; substitute the actual integration branch if your project uses another one.

## 1. Connect your Lovable project to GitHub

- Create a free [GitHub account](https://github.com/) if you don't already have one.
- In your existing Lovable project, open **More → Developer → Git → GitHub** (or use the chat's **+** menu and choose **Project → GitHub**).
- Add a GitHub connection if needed and follow the authorisation steps. A workspace owner or admin may need to do this for you.
- Connect the project to the appropriate account or organisation. Lovable creates a repository (a shared, versioned home for your code) and begins synchronising changes.
- Open **View on GitHub** and check that your application files are there. Copy the repository URL from the browser.

Keep your application repository private, especially if it is for a client. Use the repository belonging to your application, **not** this public prompt collection.

See [Lovable's GitHub integration guide](https://docs.lovable.dev/integrations/github) for current connection and sync instructions.

## 2. Prepare the handover in Lovable

Open the [Developer Handover prompt](prompts/developer-handover.md), copy its entire contents (the **Raw** button is useful), and paste it into your Lovable project's chat.

Ask Lovable to carry out the prompt. It should inspect your project and create:

- `DEVELOPER_HANDOVER.md`: how your application works, who can change what, and how to build, test and collaborate.
- `AGENTS.md`: instructions that help compatible coding agents discover the handover rules.

Review Lovable's output, resolve any unknowns that matter and check both files appear in GitHub. Do not proceed until the GitHub version is up to date. Keep the two documents current as your application evolves.

## 3. Open your second coding agent

If you already have a ChatGPT subscription, **Codex** is one option to explore. Claude Code, Cursor and other coding agents with repository access are alternatives.

**An easy cloud-based route with Codex:**

1. Open [ChatGPT](https://chatgpt.com/) and choose Codex or its cloud coding environment where available.
2. Connect your GitHub account and grant access to your application repository only.
3. Select the repository (or create/select an environment containing it). If using a default environment, ask Codex to check out the repository by its URL.
4. Allow the agent to prepare the development environment using the project's documented dependencies, without granting production credentials.

Alternatively, use a local coding agent or editor such as VS Code: choose **Clone Repository**, paste the GitHub URL, sign in if prompted, and open the downloaded project folder. Then start your coding agent in that folder.

You want an agent that can inspect and edit the actual code, run checks and prepare changes for GitHub, not just a chatbot that suggests code snippets.

See [Codex Cloud's quickstart](https://learn.chatgpt.com/docs/cloud) for the current setup. Availability, costs and interface labels depend on the tool and subscription.

## 4. Ask the agent to familiarise itself with your application

Copy this into the **new coding agent**, replacing the example with your application's GitHub URL:

```text
We are going to develop a Lovable application together using GitHub.

Application repository: [PASTE YOUR GITHUB REPOSITORY URL]

Fetch or clone the repository if it is not already available.
Check that you have the latest integration branch. Read AGENTS.md
and DEVELOPER_HANDOVER.md in full, including any protected areas
and collaboration ground rules.

Familiarise yourself with the application, its business purpose,
architecture, technology stack, pages, components, frontend/backend
interfaces, dependencies and development/test instructions.

Identify how we can run and test the application safely. Explain
any missing information or configuration needed and whether any
development or test activity could affect production services.

Summarise your understanding in plain English, confirm which areas
you are permitted to change and suggest a suitable small first task.

Do not change code or configuration, create a branch, access production
data or make any commits yet. Wait for my instructions.
```

Review the response. If the agent cannot access the repository or find the handover documents, resolve that before allowing it to make changes.

## 5. Make your first change

Choose a small, low-risk, frontend-only change, such as improving mobile layout, fixing a typo in the interface or improving an empty-state message.

Copy this task prompt into the coding agent and substitute your own change:

```text
I would like you to [DESCRIBE THE CHANGE AND EXPECTED RESULT].

Follow AGENTS.md and DEVELOPER_HANDOVER.md.
Start from the latest integration branch and create a new feature
or fix branch for this task.

Keep changes focused. Do not change the backend, database,
authentication, AI integration or protected files. If a backend
change is needed, stop and explain what Lovable needs to do.

Implement the change and run the relevant build, lint and tests
using a safe development environment. Explain any checks you
could not complete.

Show me what changed, any risks, test results and preview screenshots
where possible. Commit and push the feature branch and prepare a
pull request for my review if your environment supports this.

Do not merge into main or deploy to production without my approval.
```

A branch is a separate working copy of the code. A pull request (PR) is a proposed set of changes you can review before combining it with the shared version.

## 6. Review, merge and return to Lovable

1. Review the change in the coding agent. Ask it to explain the **diff** (the lines added or removed), show evidence of tests, and fix any problems.
2. Open the pull request on GitHub. Check the changed files and successful checks. If in doubt, leave it unmerged and ask for help.
3. When happy, approve and merge the pull request into the integration branch on GitHub.
4. Open Lovable. Check that it is synchronising the integration branch and that its Git status shows the same version as GitHub.
5. Preview the application in Lovable, test the change and related functionality, and review security findings where available. Publish only when ready and when you understand whether your project has any automatic deployment workflow.

Lovable synchronises one selected branch at a time. If changes are missing or there is a sync conflict, stop and investigate rather than overwriting either copy. Do not use live customer data for testing or assume a preview has a separate database.

## 7. Establish a cost-effective daily routine

| Use Lovable for | Use the external coding agent for |
| --- | --- |
| Backend business logic and integrations | Frontend features within existing contracts |
| Database schema, migrations and security policies | Layout, styling and accessibility |
| Authentication, secrets and permissions | Frontend bug fixes and validation |
| In-app AI and model integrations | Tests, documentation and code investigation |

- Avoid asking both agents to change the same files simultaneously.
- Before each new task, start with the latest shared code and create a fresh branch.
- If the external agent needs a backend capability, ask it to describe the required interface and acceptance criteria. Give that request to Lovable, wait for the changes to sync, then return to the external agent.
- Keep secrets and customer data out of prompts and GitHub. Do not weaken controls to get a build working.
- Review and test every change; documentation alone does not enforce the boundaries.
- Compare Lovable credits, external agent usage and your own review time. External development can reduce Lovable credit consumption, but agent subscriptions, hosting, databases and in-app AI may still cost money.

**The goal isn't to replace Lovable. It's to reserve its credits for the work where it adds the most value, while using your preferred coding agent for other suitable tasks.**

Start with small changes, gain confidence in the process, and expand the scope only when you are comfortable reviewing and testing the results.

---

[Back to the prompt catalogue](README.md)
