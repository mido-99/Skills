---
name: candidate-issue
description: Vet a GitHub issue before starting work on it in an open-source repo. Checks that the issue is still open, unclaimed and not already fixed by a PR, whether the solution is still open for the contributor to design or already prescribed in the thread, and whether to go direct (the default) or ask a maintainer first because the PR hinges on their decision. Use when the user names an issue number as a first target, asks "is this issue safe to take", "is it clear or do I need to ask maintainers", "is someone already on this", or runs a routine of picking up the next candidate issue. Read-only; it never edits code or posts comments.
---

<!-- TEMPLATE: fill every {{PLACEHOLDER}} from the repo's CONTRIBUTING / PR template / CI (see new-project.md Step 1 for the list); change no other line. Delete this banner when done. -->

# candidate-issue

Decide whether an issue is worth starting and how to start it. Read-only: use `gh` and the local checkout, do not write code, and do not post comments unless the user says so.

Input: an issue number, plus the repo if it is not the current checkout (`gh repo view --json nameWithOwner`).

## 0. Disqualify docs-only and trivial issues

Cheap pass first: `gh issue view N --json number,title,labels,body`. The goal is non-trivial code work, so skip these without running the timeline or PR searches, with one line of reason.

- **`skip (docs)`**: the fix touches only docs pages or {{DOCS_ONLY_PATHS}}, README/CONTRIBUTING, or comments. A `documentation` label is a strong hint, but check the substance. A code change that also needs a docs update is not docs-only.
- **`skip (trivial)`**: typo, rename, wording, a one-line constant or guard with no new test surface, a lint fix, or a dependency or version bump.
- `good first issue` is neutral. Those are often trivial, so judge them on substance.
- Borderline (looks trivial but the real cause may run deeper): do not disqualify. Note it and continue.

When vetting a batch, apply this step to the whole list first and report the disqualified ones as a single collapsed line ("skipped N: #a docs, #b trivial, ..."). Only the survivors get the full report.

## 1. Is it still available?

Run these in parallel and read the results, do not rely on a summary from an earlier exploration:

```bash
gh issue view N --repo OWNER/REPO --comments --json number,title,state,stateReason,author,labels,assignees,createdAt,updatedAt,closedAt,body,comments,closedByPullRequestsReferences
gh api repos/OWNER/REPO/issues/N/timeline --paginate --jq '.[] | select(.event=="cross-referenced" or .event=="referenced" or .event=="connected" or .event=="closed" or .event=="assigned" or .event=="labeled") | {event, actor: .actor.login, at: .created_at, src: (.source.issue | {n: .number, title, state, pr: (.pull_request != null)}), label: .label.name}'
gh pr list --repo OWNER/REPO --state all --search "N in:title,body" --json number,title,state,author,createdAt,url
```

Then, for every PR or issue that the timeline or search surfaces:

- Open the PR (`gh pr view M --json state,mergedAt,title,body,files`). A PR only *mentioning* the issue is not a fix. Check its `Closes #N` line and whether its files touch the code the issue is about.
- Merged PR with `Closes #N` while the issue is still open means the issue is stale: report it.
- Merged PR that only references the issue, such as an `xfail` pointing at it, means the maintainers know about the bug and a test is waiting for the fix. Verify that test exists on the current main before saying so.
- Open or draft PR covering the same code means someone is already on it: check the author, the age and the last activity.
- Assignee, or a comment like "I'll take this", means it is claimed: check how old that is.

Also search related issues (`gh issue list --state all --search "<symbol name>"`) for design discussions that constrain the fix.

## 2. Is the solution still open?

Read the full comment thread, not just the body. The goal is a PR whose approach the contributor designs and gets credit for, so classify the solution space:

- **Open:** the problem is confirmed but nobody has spelled out the fix or settled the design. Rank these first.
- **Partly open:** the direction is agreed but real design choices remain (API shape, algorithm, scope). Rank next.
- **Prescribed:** a maintainer or commenter already wrote the fix (exact call to use, guard to change, checklist to follow). Still takeable, but rank it lower: there is little room to stand out. Quote the line that prescribes it.
- **Maintainer is building it:** a maintainer has an open PR or branch implementing it, even partially or as a notebook. Rank lowest.

Do not discard prescribed issues; they go down the list.

## 3. Is the target clear?

Open the code the issue points at and check the claim against it. Do not trust the issue text alone. The default is to go direct.

- **Go direct:** the problem is real and confirmed (reproducer, exact cause, or a maintainer agreeing). Open design is fine: the contributor proposes the design in the PR itself.
- **Ask first (rare):** the PR hinges on a decision only maintainers can make, such as whether a feature should be public API at all or which of several behaviors becomes a default or serialization format. Another trigger is that it overlaps a design a maintainer is actively reworking. An open design question on its own is not a reason to ask.
- **Skip:** closed, fixed, claimed by an active contributor, or blocked by an open PR.

Size it (small, medium, large) by the number of files and the amount of new test surface.

## 4. Report

Give the user a short verdict, not a survey:

- Verdict: `go`, `ask first`, or `skip`.
- Solution space: `open`, `partly open`, `prescribed` (with the quote), or `maintainer building`.
- The facts behind it: state, last activity date, comments, assignees, linked PRs (number, state, what each one actually covers).
- The design choices the contributor gets to make, and the approach you would propose.
- Only for `ask first`: draft the comment, naming the specific decision needed, and let the user post it.

When vetting several issues, rank them by solution space first, then alignment with recent repo work, then impact.

If the verdict is `go`, suggest the next step (branch name, files to touch, tests to add) but stop there until the user asks for implementation.
