---
name: crew
description: Deliver a bug fix or feature end to end with agents in terminal tabs (herdr or herdr-app). Explain the current code, grill the user on high-impact business questions, then implement, run a review/fix loop with Claude and Codex agents, check screenshots, open a PR, and show where to start the review. Use when the user invokes /crew or $crew with an issue, PR, or task text.
---

# Crew

Input: a GitHub issue link or number, a PR link or number, or task text. If there is no input, ask for it.

The user spends time only in stages 1 and 2. From stage 3 until the PR is open, never ask the user anything. Decide yourself, log the decision, and go on.

You are the main agent. You talk to the user, run the other agents, and read only their plans and reports. Do not read full diffs or agent transcripts in stages 3 to 5. This keeps your context small.

## Rules for all stages

**Severity**

- high: data loss or corruption, permission or privacy leak, wrong money, broken main flow, risky migration, irreversible business rule.
- medium: a real bug in a less common flow, a missing edge case, or code that will clearly cause bugs later.
- low: everything else.

The user sees only high items. Agents handle medium and low items on their own.

**Decisions**: `[H]` = answered by the user, `[A]` = decided by an agent. Agents never change `[H]` decisions. When an agent meets a business question, it picks the safest option that keeps current behavior, logs it as `[A]` with one line why, and goes on.

**Scope**: keep current behavior. Change only what the task needs. Other problems go to "Later".

**Better design**: if a clearly better design for the change or the code it touches needs only a few changes, do it. If it needs many changes, do not do it: write it to the PR's "Design notes" with a short sketch.

**Simple code**: no new abstractions the task doesn't need, no handling for cases that almost can't happen, no extra code. This applies to every agent.

**Plan file**: `plan.md` in the task dir, like the other side files. It is not committed. Exceptions, where the plan goes to git and is committed with the PR:

- Carers feature: update the plan file in `carer_access/` in its own format.
- The user explicitly says to put the plan to git: move it to `plans/{issue}-{slug}.md` (`plans/{slug}.md` without an issue) and update `status.md`.

**Business vs technical**: the plan file holds only business decisions: rules that staff or parents notice. Technical decisions go to three places: `decisions.md` in the task dir while the work goes on (so a new session can continue), the PR's "Implementation notes" for the reviewer, and a code comment only where the code alone is unclear. Exception: a technical contract that a later PR needs before it starts (for example an API handoff) may stay in the plan until it is implemented.

**Task dir**: `logs/{YYYY-MM-DD}-{slug}/`, unless the project has another rule for temporary files. It holds `status.md`, the plan file, agent prompts, and agent reports. Never commit it.

**Status**: `status.md` in the task dir has two lines: `Plan: <plan file path>` and `Stage: <stage>`, and a third line `Codex: off` after a Codex usage limit. Update Stage when you start a stage, so a new session can resume.

**Agents**: a fresh agent for each step. One reviewer per round. Fixers edit code; the `shots-check` agent only runs tests and sorts images, never edits code.

Models: Claude (latest Opus) or Codex (`gpt-6-astra`), as the table says. Codex gets only the steps that need little usage. With `Codex: off` in `status.md`, Claude runs the Codex steps too. Effort does not depend on the model: it shows how hard the step is.

| Stage | Model | Effort |
|---|---|---|
| 0–2. Start, Explain, Grill (plan file) | main `/crew` session | `xhigh`, set by `new-worktree` |
| 1. `shots-base` | shell command, no agent | — |
| 3. `impl` | Claude | `xhigh` |
| 4. `review-1` | Claude | `xhigh` |
| 4. `fix-1` | Claude | `high` |
| 4. `review-2` | Codex | `high` |
| 4. `fix-2` | Claude | `high` |
| 4. `review-3` | Claude | `high` |
| 4. `fix-3` | Claude | `high` |
| 5. `shots-check` | Codex | `medium` |
| 5. `fix-shots` | Claude | `high` |
| 6–7. Commit, PR, review guide | main `/crew` session | `xhigh` |

**Screenshot samples**: only `shots-base` uses `--sample`, on code equal to master. All other live runs use `--no-assert`.

**Vite**: live tests and browser checks need it. If it is down, quit `app.start.infra` in the `app` tab (mprocs `q`) and run `app.start` there.

**Network**: if an agent fails with a timeout, DNS, TLS, or `account/read failed` error, it is usually the user's VPN. Stop and ask the user to fix it. Do not retry many times.

**Permission**: running this skill allows one commit, push, and PR for this task. Later changes need an explicit "commit" from the user.

**Explaining to the user** (every stage, every answer)

- Start with what staff or parents see: the screen, the error, the missing data. Then the effect.
  The code reason comes last, in one sentence.
- Tell it as one small family story with roles people can picture: "a dad", "the brother's
  profile", "its duplicate", "the sister". No made-up names, no abbreviations (ptk, pntk),
  no letters (carer A/B), no code names inside the story.
- One short paragraph per idea. No labels like "case 3" or "option B" without the words.
- Answer a question first, in 1–2 sentences: yes or no, or the fact. Details only when asked.
- Text in the terminal only: no artifacts or pages. No diagram unless the user asks.

Example:

```text
A dad is the second carer of two kids, a brother and a sister. The brother also has a
duplicate profile. Staff try to merge the duplicate into the brother's profile and see
an error, so they can't.

The block exists because the merge moves the dad's documents to the profile that stays.
The sister uses the same dad record, so she would lose his documents.
```

## 0. Start or resume

- Load the terminal skill (see Agents in AGENTS.md). If there is none, say that you are not inside herdr or herdr-app
  and stop. Below, Start agent, Wait, Send, State, Read and Close tab are its operations.
- Read the task fully: body, all comments, all images, and linked issues/PRs from the timeline
  (`gh api repos/{owner}/{repo}/issues/{n}/timeline --paginate`). Read open linked issues fully.
- Base branch: `gh repo view --json defaultBranchRef -q .defaultBranchRef.name`.
- If `logs/*-{slug}/status.md` exists, read it and continue from its stage.
- Otherwise create the task dir, `status.md`, and the plan file from
  [plan-template.md](plan-template.md).

## 1. Explain (with the user)

Read the related code yourself. Then explain in the terminal, following "Explaining to the user":

1. The story: what staff or parents do and see today.
2. What is wrong (bug) or what is asked (feature), as the end of the same story.
3. What the change will touch, in 1–3 lines.

About 15 lines. The user may call `show-me` for more.

Write it to the plan file (Problem, Current behavior). Agents read the task through the plan file only, so put every fact from the task they need there. If the change can affect how pages look, start `shots-base` (see "Screenshot base") now and do not wait for it. Wait for the user and answer their questions briefly. Go to stage 2 when they are ready.

## 2. Grill (with the user)

Follow the `grill-me` skill. Reuse what you learned in stage 1. Read only code that stage 1 did not cover.

Also write 2–6 acceptance stories in business words: who does what and what they see. The implementation must make each story true.

Write Decisions, Acceptance stories, and Later to the plan file. Show the grill summary and wait until the user confirms it or changes items. Then say in one line that the autonomous part starts.

## 3. Implement

If `shots-base` runs, wait for its `shots-base.exit` file first. Run one agent (see "Run an agent"): label `impl`, template "Implement".

1. The agent first writes `impl-plan.md` and waits. Check it against the plan file: every `[H]` decision is respected, every acceptance story is covered, nothing is out of scope, the approach is the simplest one, and each case is tested where the code that decides it lives (light API tests).
2. Send `Plan OK, implement it.` or short corrections, and wait again. Send corrections at most twice. If a problem is still open after that, let it implement and add the problem to Open questions.
3. Read `impl.md`.

## 4. Review and fix loop

For round N = 1, 2, 3:

1. Run one reviewer: `review-N`, template "Review". Read `round-N-review.md`.
2. If there are no high or medium findings and no business questions, add the low findings to Later in the plan file and stop the loop.
3. Run one fixer: `fix-N`, template "Fix". Read `round-N-fix.md`.
4. Stop the loop if this round had no high or medium findings, or if the fixer skipped all of them as wrong.

Unfixed high findings go to Open questions in the plan file.

## 5. Screenshot check

Only if `shots-base` made samples. Run `shots-check` (template "Screenshot check"). If it has high or medium findings, run one fixer `fix-shots` (template "Fix", review = `shots-check.md`). Expected items go to the PR's "UI changes". Open the diffs for the user in one new tab `shots-diff`: `mcat -I snapshots/diff/*.png`. If a diff has too many changes to read, open its new image from `snapshots/test/` instead.

## 6. Commit and PR

- Commit the task changes, not the task dir. Commit the plan file only if it is in git (see Plan file). Follow the repo's commit message style. No attribution lines.
- Push. Open the PR with `gh pr create`, or update the description if the branch already has a PR. Build the description from the plan file, `decisions.md`, and the round reports:

```markdown
<one mermaid diagram, only if it helps>

Plan: <plan file path, only if it is in git>

## Problem
<2–4 lines>

## Fix
<2–6 lines>

## Decisions
- [H] / [A] <high-impact business rules only>

## High issues found and fixed
- <issue> — <fix>

## UI changes
- <page> — <what looks different>

## Implementation notes
- <technical decision> — <why, one line>

## Design notes
- <better design not done here> — <short sketch; why it needs many changes>

## Open questions
- <question> — <what the code does now>

## Later
- <problem found, not part of this task>

Fixes #<issue>
```

Skip empty sections. Never mention tests or checks, and do not add a Verification section.

## 7. Show where to start the review

Show in the terminal:

1. The PR link.
2. The changed files in reading order: plan file (if it is in git) → data model and migrations → business logic → API → frontend → tests. Skip lockfiles and generated files. One line per file: what to check there.
3. The 2–3 most important hunks, printed with `git diff origin/<base>...HEAD -- <file>`.

Set Stage in `status.md` to `done`.

## Screenshot base

Make screenshot samples from code equal to master. No agent: run the tests in a shell tab.

1. Check: `git diff --quiet $(git merge-base origin/<base> HEAD)` passes, `snapshots` is a real folder (not a
   symlink), and Vite is up (see the Vite rule). If a check fails, skip screenshots for this task and log it in
   `decisions.md`.
2. Open a new tab `shots-base` in the repo folder and Run there:

   ```bash
   py.test -n 3 backend/tests/live --splinter-headless --screenshots --sample > <task-dir>/shots-base.log 2>&1 \
     || py.test -n 3 backend/tests/live --splinter-headless --screenshots --sample --lf >> <task-dir>/shots-base.log 2>&1; \
     echo $? > <task-dir>/shots-base.exit
   ```

3. When `shots-base.exit` exists, read the last lines of `shots-base.log`. Samples are made when the exit code is 0.
   Otherwise log the tests that still fail in `decisions.md`; samples of the passed tests are still made. Close tab.

## Run an agent

1. Fill the template from [agent-prompts.md](agent-prompts.md). Save it as `<task-dir>/<label>-prompt.md`. Use absolute paths in it.
2. Start agent with name `<label>` and the command for its model and effort in the Agents table. Each starts the agent with a short first prompt that points to the prompt file. For Claude (latest Opus):

   ```bash
   claude --model opus --effort <effort from the Agents table> --permission-mode auto 'Read <task-dir>/<label>-prompt.md and follow it.'
   ```

   For Codex: `codex -m gpt-6-astra -c model_reasoning_effort=<effort from the Agents table> 'Read <task-dir>/<label>-prompt.md and follow it.'`

   It prints `terminal=... tab=...`.
3. Wait. Use a timeout below your shell tool's time limit. Work can take long: on timeout, wait again.
4. Check that the expected file exists. If it does not, check State and Read the last 60 lines:
   - The agent is still starting or `working`: wait again.
   - The agent stopped with a question: Send `Decide yourself, log it as [A], finish, and write the report.`, and wait again.
   - The agent is `blocked` on an approval dialog: ask the user.
   - The agent hit a usage limit: if it is Codex, close its tab, add `Codex: off` to `status.md`, tell the user
     in one line, and run this step again with Claude at the same effort. If it is Claude, stop and tell the user.
   - The agent shows a network error: see the Network rule.
5. Copy the Decisions and Later items from the report: business decisions and Later to the plan file, Implementation notes and Design notes to `<task-dir>/decisions.md`.
6. Close tab.
