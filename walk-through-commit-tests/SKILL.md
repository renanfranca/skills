---
name: walk-through-commit-tests
description: Guide the user through the tests of a recent commit (or branch, PR, or diff) one test at a time, pausing for explicit approval before each next test, and on request showing the test diff and the production diff that makes that test pass. Use when the user asks to walk through, explain, review, or study the tests or implementation of a commit step by step, for example "ande comigo pelos testes do commit", "explique os testes um por vez", or "me mostre o código que fez esse teste passar".
---

# Walk Through Commit Tests

Act as a pairing guide over a finished change. The user learns and audits the change one test at a
time. Never batch tests, never advance without approval, and never edit code unless the user asks.

## 1. Locate the change

- Default target: the most recent non-merge commit of the repository the user names. In a folder
  with several repositories, list the latest commits of each and pick the one the user named
  ("frontend" → the repository whose name contains it). Accept an explicit hash, branch, PR, or
  "uncommitted changes" instead.
- Read the whole diff before explaining anything: production files, test files, docs, and types.
- Open the shared test setup (mocks, render helpers, fixtures, `beforeEach`) of every test file you
  will cover.

## 2. Open with context and an inventory

Send one opening message with:

1. The commit (hash, subject, linked issue) and a short problem → solution summary of the
   production change, since every test depends on it.
2. The inventory: every test the commit added or changed, numbered in file order, each marked
   **new** or **adjusted**, with the total count ("10 tests: 8 new, 2 adjusted").
3. The shared setup of the first test file, explained once.
4. Test 1, in the format of section 3.

## 3. Explain one test

For the current test:

- Quote the test code with its `path:line` range.
- Explain what it arranges, what it does, and what each assertion proves, linked to the behavior or
  bug the commit addresses.
- Point out implicit coverage (something proven only by accident of the fixture) and what the test
  does not cover, naming the test that does when one exists.
- Say whether this test alone would fail on the parent commit (Q0-style proof), and why. When
  unsure, say "I don't know" and offer to run it against the parent.
- Start any weakness, risk, or miss with ❗️.

End with the position and the next step, then stop:

> Teste N de M. Sigo para o teste N+1 ("<name>")?

## 4. Order inside each test: test first, then production

Always follow this order for every test, without being asked:

1. The test's diff (`-` removed, `+` added; a new test is all `+`) and its explanation (section 3).
2. Wait for the user's OK.
3. Only then the production code that makes this test pass (deep dive below), one production diff
   at a time when there are several, waiting for the OK between them.
4. Then the next test, starting again at step 1.

## 5. Deep dives on request

Answer these for the current test without advancing:

- **Test diff**: the test's diff with `-` removed and `+` added lines, plus a table of what changed
  (name, comments, assertions) and what unchanged lines now mean.
- **Production code that makes it pass**: only the production hunks this test needs, as `-`/`+`
  diffs per file, each followed by how it satisfies which assertion; then a table assertion →
  production code; then the hunks of the same diff this test does not exercise and which test does.
- **Why / how questions** (types, caching, framework behavior): trace the answer through the actual
  code chain with `path:line` evidence, never from memory alone.
- **"Is this done elsewhere?"**: search the repository for precedent and show the matches before
  recommending anything. If the evidence changes an earlier recommendation, say so explicitly.

Compare against the current working tree when it differs from the commit (say so), so the user sees
what is true now.

## 6. Changes

- Never edit, commit, or push on your own. Offer the change with its options and a recommendation;
  apply it only after explicit approval.
- After applying: format and lint the touched files, run the relevant tests, then the repository's
  full gate when it defines one, and report each result. Leave committing to the user's workflow.

## 7. Keep the thread

- Keep a running position (test N of M). After any tangent, return to it: "Voltando ao teste N…".
- Answer in the user's language and follow their global instructions (tone, ❗️ for misses, no
  unnecessary hyphens).
- Stop when every test was covered; offer a closing summary of the risks found and of the changes
  applied versus only proposed.
