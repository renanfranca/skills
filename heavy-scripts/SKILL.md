---
name: heavy-scripts
description: Make a heavy script (full checks, test suites, builds, mutation runs) start in a CPU group of its own, so it uses a free machine in full and shares a busy one evenly with other projects. Use when creating or changing such a script, or when running a heavy command that is not in a group yet.
---

# Heavy Scripts

Linux divides the CPU between groups before it divides it between processes. Without a group, the project with more processes takes almost everything. In groups of equal weight, two busy projects get about half each, and a project alone still gets the whole machine.

## The rule

The heavy script enters the group by itself. Its callers (npm, Git hooks, agent hooks, a person in a terminal) stay as they are, so no path into the script escapes the rule.

`scripts/cpu-share.sh` in this skill is the only implementation. Copy it unchanged to the project, keep it executable, and choose the case:

| The heavy command is | What to do |
| --- | --- |
| a Node script of the project | Copy `scripts/cpu-group.mjs` next to `cpu-share.sh` (use `.ts` with types if the project asks for TypeScript) and call `enterOwnCpuGroup()` before anything else in the entry point |
| a bash script of the project | Put the `if` block of `cpu-share.sh`, without its last line, right after `set` |
| a tool of someone else, or several commands joined in `package.json` | Put `scripts/cpu-share.sh` before it: `"test:unit": "scripts/cpu-share.sh vitest run"` |

For a single command that has no script, run `systemd-run --user --scope -p CPUWeight=100 <command>`.

## Details that matter

- In Node, call the function only when the file is the entry point, never on import, and before reading standard input. It starts the script again in the same process, so arguments, input, directory and exit code are kept. `process.execve` needs Node 22.15 or 23.11 at least.
- `CPU_SHARE_GROUP` marks what is already in a group. Heavy scripts started by another one inherit it and stay in the same group. Keep this name in every project.
- Without a systemd user session, as in CI, the script runs normally and prints `running without its own CPU group`.
- Do not limit cores with `taskset` or `CPUQuota`, and do not use `CPUWeight=idle`. The first two also apply when the machine is free; the last one can stop the work when it is not.
- Leave out scripts that measure time.
- The group shares CPU only, not memory or disk. Tests must still tolerate running slower.

## Check it

1. Run the script and look for its group: `systemctl --user list-units 'cpu-share*'`.
2. Confirm that its exit code is the same on success and on failure.
3. If the project tests its scripts, put a fake `systemd-run` first on `PATH` and check that each heavy script calls it.
