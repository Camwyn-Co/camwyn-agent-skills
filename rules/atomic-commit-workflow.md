# Atomic Commit Workflow

## Purpose
Makes atomic, TDD-ordered commits the default for substantive coding work, without the user having to prompt for it mid-flow.

## Activation Trigger
Applies automatically to: new features, non-trivial refactors, and any bug fix where a regression test is feasible.

Does **not** apply to: one-line fixes, config/typo/formatting-only changes, or anything where a test isn't feasible (pure copy edits, trivial CSS tweaks). Those stay a single commit — running the full sequence on trivial work is its own kind of slop.

## The Sequence
Cut a commit at the end of each phase as it completes — do not batch phases and do not wait to be asked. If a phase is genuinely empty (no docs needed, nothing to scaffold), skip it silently rather than forcing an empty commit.

1. **Docs / spec** (`docs:`) — the pre-build description of what's being added and why: interface shape, function signatures, README/comment updates describing intended behavior. Written before any code exists. If `auto-scope` already fired for this task, write this commit against its named IN set rather than re-discovering files — the scope brief and the docs commit are separate artifacts (ephemeral vs. durable) but shouldn't duplicate discovery.
2. **Scaffolding / config** (`chore:` or `build:`) — new files, directories, config entries, dependency additions, stub functions that let the tests in step 3 exist syntactically. No behavior yet.
3. **Tests (red)** (`test:`) — the failing test(s) for the behavior, written against the scaffolding. Confirm they fail for the *right* reason before committing.
4. **Implementation (green)** (`feat:` or `fix:`) — the minimum code to make step 3's tests pass. This is normally the milestone/capstone commit for `obsidian-live-sync` purposes (see below).
5. **Refactor** (`refactor:`) — cleanup of the code from step 4 once it's green: dedup, rename, restructure. Only if needed; skip if step 4 was already clean.
6. **Adaptation** (`fix:` or `refactor:`, scoped to the affected area) — fallout in *other* existing files/call sites that the new behavior touches. If this surfaces behavior that itself needs a regression test, loop back to step 3 for that slice rather than folding an untested change in here.

## Interaction with `obsidian-live-sync`
Only the true capstone commit (usually step 4, or step 5/6 if either is what actually completes the milestone) should trigger a new `Worklog.md` milestone entry. Steps 1-3 and any non-capstone step 5/6 commits are **supporting commits** that roll up under that milestone block, per the existing "1-Milestone-per-Rollup" lifecycle — they must not each spawn their own Worklog entry.

## Interaction with `git-writing`
Every commit in the sequence still follows the anti-slop voice and Conventional Commits format from `git-writing.md`. Atomic sequencing is about *what* goes in each commit; git-writing governs *how it's described*.
