---
name: implement-story
description: Fetch a Story from GitHub Issues by its number and implement its acceptance criteria in the frontend, skipping Out of Scope items and criteria that need backend changes, then open a pull request. Use whenever the user asks to implement, build, pick up or work on a story or ticket (for example "implement #7").
---

# Implement Story

Fetch a Story from GitHub with the `gh` CLI, implement its in-scope acceptance criteria (ACs) in this repository's frontend, and raise a pull request.

## Input

The ticket number (`#N`) comes from the user's prompt. If the prompt does not name a ticket, ask the user for one with the ask_user tool. Never guess or pick a ticket.

## Step 1: Read project context

Read `README.md`, `AGENTS.md` and `docs/api-contract.md` before making changes. The frontend is a single `index.html` (plain HTML, CSS and vanilla JavaScript, no frameworks or build tools). The backend is maintained separately.

## Step 2: Fetch the Story (read-only)

Run from the repository root:

```bash
gh issue view <N> --json number,title,body,url,state
```

- If the issue is closed, or is an Epic rather than a Story, tell the user and stop. The only exception is when they say to continue.
- Save a copy to `.backlog/tickets/story-<N>-<slug>.md` for reference. `.backlog/` is git-ignored, so never stage it.
- Parse these sections from the body: Acceptance Criteria (`ACxx`), Out of Scope, Technical Notes, Testing Notes.

## Step 3: Decide the scope

Build a table of every AC with a verdict before writing code:

| Verdict | Rule |
|---|---|
| **Implement** | The AC can be met by frontend code alone. |
| **Exclude: out of scope** | The AC, or part of it, matches anything listed under Out of Scope. |
| **Exclude: backend** | Meeting the AC needs behaviour the backend does not already provide per `docs/api-contract.md` (new message types, fields, validation, persistence, server-side rules). Do not implement backend logic in the frontend. |

Rules:
- An AC that only consumes behaviour already documented in `docs/api-contract.md` is frontend work, not backend work.
- If an AC is partly in scope, implement only the in-scope part and note the split.
- Show the table to the user in chat and proceed. Pause only if a verdict is genuinely ambiguous.

## Step 4: Implement

- Create a descriptive feature branch first, for example `feature/story-<N>-<slug>`. Never work on `main`.
- Make focused changes to `index.html` only, unless documentation needs updating.
- Follow the Backend Contract section of `AGENTS.md`, including treating every `state` message as a full snapshot, keeping votes private until revealed, and never sending `userId`.
- Honour the Technical Notes. Surface errors rather than hiding them.
- Do not add dependencies, frameworks or extra files for the app.

## Step 5: Verify

- Open `index.html` in a browser and walk through each implemented AC, using the Testing Notes as a guide.
- Check responsive layout, keyboard usability and state transitions.
- Test WebSocket flows against the documented contract where an AC depends on them. Use two browser tabs for multi-user behaviour.
- Fix any failures before continuing.

## Step 6: Pull request

Follow the `create-pull-request` skill and the Git section of `AGENTS.md`:

1. Run `git status` and stage only task-related files. Exclude `.backlog/`, `transcripts/` and unrelated untracked files.
2. Commit with an imperative-mood message, for example `Implement room join flow (#5)`.
3. Push the branch and open the PR with `gh pr create`.

The PR body must contain:
- A summary referencing the story (`Closes #<N>` only if every AC is implemented, otherwise `Refs #<N>`).
- **Implemented ACs**: a list of the ACs delivered.
- **Excluded ACs**: a list of the ACs left out, each with its reason (out of scope or needs backend changes).
- **Testing performed**: what was checked in the browser.

## Final report

Reply briefly with the PR link, the implemented ACs, the excluded ACs with reasons, and the testing done.
