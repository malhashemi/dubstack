---
name: issue-triage
description: Triage a repository's undecided GitHub issues with the user, and set up the support process they depend on. Each issue is researched against the code, explained plainly with its impact, and decided by the user on a page, then the decisions are applied on GitHub with replies. Use when the user asks to triage issues, decide which to accept or decline, or set up or change how people and agents file issues and learn what is planned.
---

# Issue Triage

The maintainers decide what the project takes on. Help them decide each undecided issue quickly and well, and leave every reporter with a clear answer: what was decided, why, and what to do next. The people and apps that depend on the project, including their agents, need the same clarity before they file: how to file, how decisions are made, and where to see what is planned, released, and not planned.

That takes two things: a **support process** for the repository, set up once and revised when it changes, and **triage**, which repeats whenever undecided issues collect. Triage needs a process, so check for one first.

## Scope and authority

Infer the repository from the request and working directory, and work with the GitHub CLI.

Invocation authorizes reading issues and code, researching, and preparing the page. Changes on GitHub follow the user's decisions: apply the support process after the user agrees to it, and apply only the triage decisions the user returned. An issue the user left undecided stays as it is. Replies and closes are public, so post each one as the user approved it.

## The support process

Read what the repository has: its contributing guide, usually `CONTRIBUTING.md`, any `SUPPORT.md`, the issue forms, labels, issue types, statuses, issue fields, and milestones. A process is in place when it says how to file each kind of issue, from the web and from the command line, what rule decides acceptance, and how a decision shows on the issue.

<important if="the repository has no support process, or the user asks to set up or change one">
Read [the support process](references/process.md) before proposing one.
</important>

## Triage

### Take the snapshot

Undecided issues are the open ones without a decision: not accepted, not waiting on a reporter who has yet to answer a `needs-info` question, and not already carried by a goal, as an issue with a `stage:` label or its sub-issues are. Open issues already accepted are not re-triaged. Include accepted issues no goal carries that are still open in the milestone of a version that has already been released, so the user can reschedule them.

Save the snapshot, with each issue's body, comments, and current marks, where the researchers can read it. Issues filed while the user decides join the page through the same research and writing.

### Research each issue

Researchers judge each issue against the code and the repository's acceptance rule, not against how the issue is phrased. Start them in fresh contexts with [the researcher brief](references/researcher-brief.md), the acceptance rule as the repository states it, the snapshot, and their range of issues. Split the issues among researchers by how many there are, following your standing guidance on models and delegation. Researchers write their findings to files and change nothing in the repository or on GitHub.

Check every file covers its range before building on it. Reconcile duplicates across ranges, so that two issues do not each name the other as the original.

### Explain each issue plainly

The user decides from the page, often quickly and across areas they do not hold in mind. For each issue, have whoever your setup names for user-facing writing produce, or write it yourself when it names no one:

- **A plain headline**, saying what changes for whom rather than the engineer's title.
- **A plain explanation** a newcomer to the codebase follows, with an everyday comparison where it helps.
- **If we do it** and **if we don't**: what each choice means for the project and for the reporter. For a decline, that is what the reporter builds instead.
- **The risk of leaving it**, only where a real one exists.
- **The recommendation's reason**, in one plain sentence.

The writer works only from the issue and the researchers' checked findings, and adds no consequence or risk the findings do not support. Spot-check the result against the findings.

### The decision page

Use `visualize-html` for the page. When the project has a Dossier tree, recorded in its `AGENTS.md`, follow that entry's synchronization instructions and publish the page there under `triage/<YYYY-MM-DD>/`. Otherwise keep it local. Each card carries:

- the plain copy first, with the original title, the researcher's reasoning, and its file references collapsed beneath it;
- the recommendation, and controls for each decision the process allows: accept, decline, needs info, or duplicate;
- for an accepted issue, the scheduling the process records, such as a milestone, priority, and effort, with the researcher's estimate filled in;
- for a decline, needs info, or duplicate, the reply, editable, and for a duplicate the original issue, editable. When one of these lacks its reply or original, the card asks for it and returns the issue as undecided until it is given;
- an optional note to the agent.

Put security-relevant issues first. Let the user filter by type, area, recommendation, security, and whether an issue is decided or differs from the recommendation, and accept the recommendation for every visible undecided card at once.

The returned decisions say what to apply to each issue on GitHub: the decision, its exact reply, the original for a duplicate, and the scheduling and labels. They separate recommendations kept as proposed from changed ones and from issues left undecided, and they quote edited replies and notes.

Check the page in a browser before handing it to the user, including a decision and its returned text.

### Apply the decisions

Read [GitHub mechanics](references/github.md) before applying, for the commands statuses and fields need.

Before writing to an issue, read it again. When its title, body, marks, or comments changed since the snapshot, other than by this round's own writes, leave it and bring it back to the user with what changed: another maintainer may have decided it, or the reporter added facts. Otherwise post the reply first and keep the comment URL `gh` returns, then apply the type, decision, scheduling, and labels, and close declined and duplicate issues as the process says. When resuming an interrupted round, check which replies are already posted before posting any, and finish those issues' remaining steps.

Verify on GitHub that each issue shows what the user decided: its state and close reason, the original for a duplicate, its status, fields, milestone, and labels, and the reply as approved.

## Completion

Setting up the process is complete when the user has agreed it, it is on GitHub and in the repository as agreed, and the message for dependents' agents is ready.

A triage round is complete when every issue the user decided shows that decision on GitHub, each reply is posted as approved, undecided issues are untouched, and issues that changed since the snapshot are back with the user. Report what was applied, with counts per decision, and anything that failed with its reason. Recommendations on a page are not decisions, and a page the user has not returned is not a finished round.
