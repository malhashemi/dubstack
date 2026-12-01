# The support process

Agree the process with the user before changing anything on GitHub: what each mark means, the acceptance rule, and which existing labels go. Then apply it, and change the repository's files through its usual pull request flow.

Keep the process as small as the repository's dependents need. Each mark should change what someone does: what a reporter expects, what a dependent plans, or what the maintainers work on next. Prefer GitHub's built-in marks over labels, so the decision shows where GitHub shows it and can be filtered.

## What marks an issue

Check what the repository can use with the API (see [GitHub mechanics](github.md)), since availability differs by owner and changes over time:

- **Kind:** the issue types Bug and Feature. Available on personal and organization repositories.
- **Decision and progress:** issue statuses, where available. Backlog is undecided, Todo is accepted, In progress and In review are being built, and Done, Not planned, and Duplicate close the issue. Statuses are a public preview, so the contributing guide describes what each status means rather than how it is set. Without statuses, use an `accepted` label for accepted issues and the close reasons `not planned` and `duplicate`.
- **Waiting on the reporter:** a `needs-info` label. The issue stays undecided until the reporter answers.
- **Urgency and size:** the issue fields Priority and Effort. Priority orders accepted work, with Urgent meaning a dependent is blocked. Effort is the maintainers' estimate. Fields belong to the repository's owner, personal account or organization, and are managed in the owner's settings, so a repository can lack either. When Priority or Effort is missing, offer to add it there. Without Priority, a `blocking` label marks a blocked dependent. Without Effort, the estimate stays on the triage page.
- **Security:** a `security` label for issues that weaken a security boundary. It says what kind of problem the issue is, not how urgent it is, so it stays a label alongside Priority.
- **Release:** a milestone per coming release, holding the accepted issues planned for it.

Only maintainers set statuses, fields, labels, and milestones. Reporters say in the issue body that they are blocked or that an issue is a security problem, and the maintainers mark it when they agree.

Remove GitHub's default labels that these marks replace, such as `bug`, `enhancement`, `duplicate`, `wontfix`, `invalid`, and `question`. Keep labels that tools or automation depend on. Ask before deleting a label that is already on issues.

## The acceptance rule

The rule is the user's. Draft it from what the project is and who depends on it, and agree it with them. A bug is usually accepted when it happens on a supported version, with security bugs first. Feature rules depend on the project. For example, a framework that other teams' apps build on might accept a feature only when more than one app could use it, it fits the settled architecture, and an app cannot reasonably build it with today's extension points. Everything else belongs in the app.

## The contributing guide

Write the process in `CONTRIBUTING.md`, in the root, `docs/`, or `.github/`. It is where projects conventionally say how to file issues and how they are decided, and where agents look before filing. GitHub links it from the new issue and pull request forms, the repository sidebar, and a tab beside the README. When the repository already keeps its process in another file, continue there rather than moving it unasked. When the project does not take pull requests from outside, say so in the guide.

The guide covers:

- **Filing:** search open and closed issues first. File one problem per issue, with the area first in the title. From the command line, pass the body as a file, for example `gh issue create --repo <owner>/<repo> --type Bug --title "<area>: <problem>" --body-file bug.md`. Setting the type needs push access to the repository; reporters without it leave out `--type` but keep `--title` and `--body-file`, so `gh` does not prompt, and triage sets the type. `gh` creates the issue before it sets the type, so after an error, check whether the issue exists before filing it again. Give the body sections for each kind, the same as the web forms: for a bug, versions, the reporting app or context, what happens, what should happen, and impact; for a feature, the reporting app or context, the problem, the workaround today, why it belongs here, and an optional suggested shape.
- **How decisions are made:** the acceptance rule, and a table of what each mark means on the issue.
- **Security reports:** where a security problem goes. A public repository uses private vulnerability reporting and a `SECURITY.md`.
- **What is changing:** link where dependents see what is planned (the milestones), what will not happen (the issues closed as not planned), and what was released (the repository's changelog or release notes). Link the release mechanism the repository already has. When it has none, tell the user that dependents cannot see what each release contains; setting one up is separate work.
- **Reopening:** a not-planned issue can be reopened with new facts, not because someone asks again.

Add a `SUPPORT.md` only when the project has places to ask for help other than issues, such as Discussions or a chat. It says where to ask questions and points to the contributing guide for bugs and features.

## Issue forms

Add a web form for each kind that sets its type and has the same sections as the command-line body, and turn off blank issues. Forms shape only the web page: the command line skips their required fields, types, and labels, which is why the contributing guide gives the command-line version and triage sets a missing type.

## Telling dependents' agents

Agents that file issues follow the process only when their instructions point to it. Give the user a message in a Markdown code block for each dependent agent's session or instructions: read the contributing guide before filing, search first, set the type when they have access, use the body sections, and leave marks to the maintainers.
