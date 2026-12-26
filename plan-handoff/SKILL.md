---
name: plan-handoff
description: Plan a repository change as an ExecPlan with implement-execplan and plan-behavioral-acceptance, stop for user approval, then print a short handoff that another agent session executes through branch creation, implementation, a commit with commit-the-changes, and git push. Manual workflow; use only when the user invokes /plan-handoff or explicitly asks for plan-handoff.
disable-model-invocation: true
---

# Plan Handoff

Plan the requested work in this session and hand execution to a new session that the user opens. This session only plans: it never creates branches, implements, commits, or pushes.

## Language

Talk to the user in the language their instructions (e.g. `CLAUDE.md`, `AGENTS.md`, or `GEMINI.md`) require, even though this skill, the ExecPlan skills, and the handoff are written in English. The handoff keeps its first line in Brazilian Portuguese so the executor session also replies in that language.

## Check the starting state

Before planning, inspect the repository:

- Confirm the working directory is inside a Git repository and record its root.
- Record the current branch and run `git status --porcelain --untracked-files=all`.
- If the worktree already has changes, warn the user: the executor accepts only the ExecPlan as a pending change and will stop otherwise. Ask whether to continue.
- If `.agent/execplans/` is ignored by Git (`git check-ignore`), warn the user that the plan would not be committed, and ask how to proceed.

## Plan

1. Load and follow `implement-execplan` and `plan-behavioral-acceptance`.
2. Research the repository as those skills require. Do not edit anything other than the plan file.
3. Write the ExecPlan to `.agent/execplans/<context>.md`, where `<context>` is a short lowercase English name for the work.
4. Make sure the plan states the final validation commands, because the executor commits only after they pass.

## Stop for approval

Summarize the plan in a few lines with its path, then stop and ask the user to approve it. Apply requested changes to the plan file and ask again. Do not print the handoff before explicit approval.

## Print the handoff

After approval, print the handoff below in one code block, with the placeholders filled. Do not copy plan content into it; the ExecPlan is the single source of truth. Then end the turn.

```
Responda em português do Brasil durante toda esta sessão, mesmo que esta mensagem esteja em inglês. Código, commits e arquivos seguem o idioma do projeto.

Execute the ExecPlan at `<plan path>` in the repository `<repository root>`.

This message is my explicit request, in this session, to create a branch, commit with the commit-the-changes skill, and push with `git push`.

1. Run `git status --porcelain --untracked-files=all`. The only expected pending change is `<plan path>`, and it belongs to this work. If anything else appears, stop and ask me. Otherwise, use the create-git-branch skill to create the branch for this work; the plan file moves with it.
2. Implement the whole plan with the implement-execplan and tdd-behavior-autonomous-quiet skills, keeping the ExecPlan progress current.
3. Before each commit, including commits made during step 2, run the reviews that the repository's instructions require for the changed files and fix their findings. Do the last review before the final validation, then run the final validation listed in the ExecPlan. If it fails, stop and report.
4. Commit with the commit-the-changes skill, without AI attribution. Before pushing, confirm the current branch is not `main` or `master`, HEAD is not detached, and there are no uncommitted changes. Then push with `git push`, or `git push -u origin <branch>` when the branch has no upstream. Never force push. If any step fails, stop and report.
5. Report the branch name, the commits created, and the push result.
```
