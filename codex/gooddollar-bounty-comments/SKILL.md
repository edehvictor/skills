---
name: gooddollar-bounty-comments
description: Generate GoodDollar bounty claim and handoff comments for open source contribution workflows. Use when the user says "Write Claim", "Write Handoff", asks to claim a GoodDollar bounty issue, provides a GoodDollar GitHub issue or PR link for bounty analysis, or needs a formatted handoff comment from local git changes, commits, tests, and PR context.
---

# GoodDollar Bounty Comments

## Overview

Use this skill to produce copy-paste-ready GoodDollar bounty comments for contributor work. The two supported commands are `Write Claim` and `Write Handoff`.

The user is the contributor `@edehvictor`. Preserve the exact template structure for the requested command. Output the final comment only unless the user explicitly asks for explanation.

## Context Gathering

For `Write Claim` with a GitHub issue or PR link:

1. Read the linked issue or PR.
2. Identify the bounty feature/widget name, parent issue, plan issue, linked AI PR, branch name, package boundaries, required commands, acceptance criteria, Storybook requirements, and Playwright requirements.
3. If an AI PR is linked, inspect its summary, changed files, visible implementation notes, and any draft evidence.
4. Identify 2 or 3 likely production-readiness gaps. Favor concrete GoodDollar concerns:
   - widget behavior or state management gaps
   - SDK usage, wallet, chain, pending, success, failure, empty, loading, or error states
   - GoodWalletV2 UI spacing, typography, form, list, mobile, or desktop alignment
   - Storybook coverage for required states
   - Playwright coverage for main flows and screenshots
   - PR description evidence or linked issue gaps

For `Write Handoff` in a local repository:

1. Inspect the current branch, latest commit, PR number if available, git status, recent commits, and git diff.
2. Read changed files enough to understand actual fixes. Do not invent fixes.
3. Check package paths, tests, Storybook stories, screenshots, and evidence files.
4. Use command output if available from the current thread. If not available, infer cautiously from files and say when a command could not be verified.
5. Include the latest commit hash from `git rev-parse --short HEAD` when available.
6. Leave the PR field blank for the user to fill if no PR number can be determined.

Useful local commands when available:

```sh
git status --short
git branch --show-current
git log --oneline -5
git rev-parse --short HEAD
git diff --stat
git diff
```

## Command: Write Claim

When the user says `Write Claim`, analyze the issue, linked PR, or provided context and output exactly this structure:

```markdown
### Claim: Contributor Role
**Contributor:** @edehvictor
**ETA:** 12-24 hours from now

### Plan
- [ ] Check out the branch locally and set up the environment.
- [ ] Audit the implementation against the feature spec and execution plan.
- [ ] Fix gaps in:
  - [specific feature, behavior, SDK, or state management gap found in context]
  - [specific UI alignment, GoodWalletV2, desktop, or mobile styling gap]
  - [specific missing Storybook/Playwright/test evidence gap]
- [ ] Run `pnpm install`, `pnpm build`, `pnpm lint`, and required test commands.
- [ ] Post the official handoff comment and prepare the branch for human review.

### Initial Assessment
I have reviewed the current state of this issue/PR. The core structure is present, but there are clear implementation gaps I will fix regarding [1-2 specific technical gaps based on the issue or AI draft].

I am taking ownership of this now and will have it production-ready shortly!
```

Rules:

- Replace all bracketed placeholders with specific context.
- Keep the checklist wording unchanged except for the three nested gap bullets.
- Mention concrete issue/PR numbers in the assessment when useful.
- If the issue has no linked AI PR, write the assessment from the issue requirements and say the first task is to locate or confirm the AI branch.
- Do not add extra sections, greetings, or commentary.

## Command: Write Handoff

When the user says `Write Handoff`, analyze the local branch, diff, latest commit, and available test evidence. Output exactly this structure:

```markdown
## Handoff Comment
**Contributor:** @edehvictor
**PR:** #[PR number or blank]
**Commit:** [latest commit hash]

### Fixed:
- [logic or functional fix found in the code changes]
- [UI/UX or GoodWalletV2 alignment fix found in the code changes]
- [edge case, chain, wallet, loading, empty, error, or failure handling fix found in the code changes]
- [specific Playwright/Storybook tests or stories added/updated]

### Verified:
- [tested scenario 1]: Passed ✅
- [tested scenario 2]: Passed ✅
- [tested scenario 3]: Passed ✅

### Evidence:
- The tests now cover the required smoke tests from the parent plan. Running `pnpm test:demo tests/widgets/[widget-folder]` will verify the key flows and UI states.

### Remaining Risks:
- None. The component strictly follows the architectural boundaries outlined in the spec and aligns with GoodWalletV2 design patterns.
```

Rules:

- Replace all bracketed placeholders with actual local evidence.
- Use the exact latest short commit hash when available.
- If no PR number is discoverable, keep `**PR:** #` so the user can fill it.
- If a required command was not run or failed, do not claim `Passed ✅`. Write the actual result in the same bullet style.
- Keep `Remaining Risks` as `None...` only when local evidence supports it. Otherwise replace that bullet with concise risk details.
- Keep the `Evidence` command path specific, for example `tests/widgets/streaming-widget`.
- Do not list fixes that are not present in the diff or commit history.

## GoodDollar Review Priorities

When choosing what to mention, prioritize GoodDollar bounty expectations:

- The PR solves the parent issue and plan issue.
- Feature-specific code stays in the requested package boundary.
- Existing repo patterns and GoodWalletV2 design conventions are respected.
- Main happy paths and important edge/error states work.
- Storybook covers required visual states.
- Playwright covers main flows and current screenshots.
- Desktop and mobile layouts are usable.
- PR description links source issues and includes evidence.
- Required commands are accounted for:

```sh
pnpm install
pnpm build
pnpm lint
pnpm test:demo tests/widgets/<widget-folder>
```
