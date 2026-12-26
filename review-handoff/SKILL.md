---
name: review-handoff
description: Critically review work that another agent session implemented from a plan-handoff ExecPlan, judging plan conformance, deviations, unnecessary work, and simplification opportunities, then propose fixes without editing anything. Manual workflow for the session that wrote the plan; use only when the user invokes /review-handoff or explicitly asks for review-handoff.
disable-model-invocation: true
---

# Review Handoff

Review what the executor session delivered against the ExecPlan this session planned. This skill only reviews: it never edits files, switches branches with a dirty worktree, commits, or pushes. Fixes happen only after the user approves them.

## Locate the work

Reread everything from disk; do not trust the conversation's memory of the plan.

- Identify the ExecPlan path from this session. If it is unknown, look in `.agent/execplans/` and ask when more than one candidate fits.
- Identify the executor's branch from the user's message, the current branch, or `git branch --sort=-committerdate`. Ask if it stays ambiguous.
- Find the base with `git merge-base` against the default branch and read the full diff and commit list of the branch.
- Read the ExecPlan as the executor left it, especially Progress, Surprises & Discoveries, Decision Log, and Outcomes. Declared deviations live there.

## Investigate freely, read only

Read any file, search the codebase, and use `git log`, `git show`, and `git blame` whenever it sharpens a finding. Look beyond the diff: check whether new code duplicates something that already exists, and whether callers or documentation that the change affects were left behind. Follow the repository's instructions on where to confirm language or platform facts.

## Verify when in doubt

Do not rerun the validation by ritual. Run commands only when one of these holds:

1. There is no evidence that the plan's final validation passed.
2. The code changed after the executor validated it.
3. The review raised a concrete doubt about a behavior.
4. The user asked.

Prefer the narrowest command that settles the doubt over the full suite. When a test fails, rerun it before calling it a defect, since some suites have load-sensitive tests; report a failure that does not reproduce as possible flakiness. Do not run commands that change tracked files.

## Review

Judge the work on these axes, in order:

1. **Conformance**: every acceptance criterion in the plan has evidence in the diff (a test, code, or documentation), and no planned step is missing.
2. **Deviations**: what differs from the plan, whether the Decision Log records it, and whether it is justified.
3. **Unnecessary work**: code, tests, abstractions, options, or documentation that the plan did not require and that the behavior does not need.
4. **Simplification**: what could express the same behavior with less code or fewer concepts, without changing observable behavior or public contracts.
5. **Correctness**: bugs you noticed along the way. This is not an exhaustive bug hunt.

Be critical, but never invent findings. "No findings" is a valid result for any axis. Every finding needs `file:line` evidence and a concrete reason; drop anything you cannot support. Do not report style preferences that the repository does not establish.

## Report

Reply in the user's language, in this order:

1. **Verdict**: ready for a pull request, ready after fixes, or needs rework, in one or two sentences.
2. **Validation run**: `none`, or each command with its result and why it ran.
3. **Findings**: numbered, most important first. Each has its axis, `file:line`, the problem, and a concrete proposal.
4. **Next step**: ask which findings to apply. Suggest fixing small ones in this session after approval, and planning larger ones with the `plan-handoff` skill.

Then end the turn and wait for the user's decision.
