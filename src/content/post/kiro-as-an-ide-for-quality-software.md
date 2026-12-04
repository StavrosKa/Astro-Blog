---
title: "Kiro as an IDE for Quality Software: A Mid-Build Review"
description: "A first-hand look at spec-driven development, property tests, mutation checks and credit costs in Kiro, from building a Kiroween 2026 entry. Written on 24 November, not as a final verdict."
publishDate: "2026-12-04"
tags: ["kiro", "kiroween", "testing", "ai-tools", "building"]
draft: false
pinned: false
---

> *“Kiro writes the code. Somebody else has to read it.”*

I'm building **Garden of Echoes**, a webcam game played with the hands, as an entry for the Kiroween 2026 hackathon. The rules say the project must be built with Kiro, so I used it for everything that is code, and I wanted to know whether it could produce software I would trust.

This is a mid-build review. The numbers are from 24 November 2026, the project is not finished, and the verdict is partial.

---

## 🧭 How the Work Is Split

**Kiro writes all the code, specs, tests and hooks.** I don't write code. A separate Claude session writes the steering files and the task prompts, and reviews what Kiro produced by reading it from disk against the spec. I decide, and I run the camera tests by hand.

So this is a review of Kiro inside a workflow with a second pair of eyes. Some of what looks like Kiro's quality is the review loop, and I try to say which is which.

![Kiro writes spec and code, Claude reviews, fixes go into new commits](/images/review-loop.svg)

---

## 📋 Spec-Driven Development

Each part of the game is a spec with three files: requirements, design, tasks. Nothing is coded until all three are reviewed.

The `world-view` spec has 16 requirements with 142 acceptance criteria. Requirements went through three review rounds and the design through one before any code existed. Each round is its own commit. A test reads every criterion id and every row of a coverage table, and fails if an id has no test, a manual step or a written reason. At the last count, 196 rows covered the 142 ids.

This paid off twice. At a stop in marrow-input task 7.1, I suspected the design's rule for a circle touching a cell edge missed some cases. Kiro confirmed it with a worked example in exact binary fractions and offered three ways to fix it, and I chose one. In world-view task 4, Kiro found that two requirements about a fade could not both hold, and stopped.

---

## 🧪 Property Tests and Mutation Checks

Rules like "the hit area never leaves the reachable region" are properties over ranges of input, so they are fast-check tests. On 24 November the repo had 113 test files and 1,543 tests. On 4 December it has 226 test files and roughly 1,770 `it(` and `test(` calls (a rough count, not a test run).

A property test that has never failed proves little. So for the named invariants, Kiro also runs a **mutation check**: it copies the source, breaks it in a small way, runs the tests, and the tests must fail. The script restores the file and compares SHA-256 hashes before and after.

What this caught:

- In the settings store, 57 of 58 mutants were detected on the first run. The survivor ignored a change of motion level. No test had changed only that field, and one was added.
- All 8 lock and glide mutants were killed, including a fixed 1/60 s cap and a re-lock from the live head.
- One travel mutant was equivalent. It gave the same number in 2,000,000 random pairs, and Kiro said so instead of writing a test that can't fail.

It also cost time. Task 14 ran 81 and 58 mutants for its two modules, and in world-view task 4 four mutant runs hit a 20-minute limit while a failing input shrank. I then capped mutations: three to five per named property, about ten per task, none for UI or copy.

Five real bugs are recorded in `docs/bugs-found.md`. One came from a property test (the travel fade), one from an end-to-end step (a number rounding above 1), one from a script that compared two ways of finding a grid cell at every size from 1 to 256, one from sweeping a placement property's input generator over 120 seeds after the commit was already pushed, and one from my own test generator, which drew a segment of about 3e-19 ms. Every fix went into a **new commit**. I never rewrite history, because the record of what was wrong is useful to the next reviewer.

---

## ✋ Stops by Difficulty

On 17 November I asked for prompts without stops for simple tasks. A hard task, such as placement or travel, makes Kiro reply with the files it will touch and the rules it found, then stop before code. A simple task has no stop. Kiro stops anyway if the spec contradicts itself, if it needs a new tuning value or dependency, or if a failing test is ambiguous.

The stop on 7.1 above is why I keep stops on hard tasks.

---

## 💳 What It Cost

I have 4,000 bonus credits for the hackathon. By 17 November I had used 1,471 with roughly a tenth of the work done, which was the moment I stopped saying cost didn't matter. On 24 November the counter was at **3,415.57 of 4,000**. On 29 November it was at **3,918.35**.

The model picker shows multipliers: Haiku 5.5 at 0.06x, Sonnet 5.5 at 1.3x, Opus 5.5 at 2x, Auto at 1x. What I measured, by commit:

- **Opus at Max effort:** 123 credits for half of one task (7.2).
- **Sonnet at High effort:** 544 credits for 7 commits (tasks 11 to 13), about 78 each.
- **Sonnet at Medium:** 83.5 credits for 6 commits in a night batch, and about 28 per commit for the first two world-view tasks.
- **Haiku at Medium:** 19.55 credits for 5 commits (task 16.3 to 16.6), about 4 each. The whole garden-level spec up to design cost about 7.4 credits.
- **Garden-level task 13, the camera play:** about 71 credits on the account page, against about 60 reported by the sessions.

![Credits per commit, by model setting](/images/credits-per-commit.svg)

The tasks differ, so don't read these as a benchmark. Session figures also run low: against the account page, they under-counted by a factor of between about 1.2 and about 2.2, depending on the window. On 22 November I moved all remaining work to Haiku Medium. I can't see a drop in quality from Haiku in the world-view tasks, but that judgment comes from review, not a benchmark. The garden-level camera play, built on Haiku, is the exception. On 29 November I was not happy with it, and the manual hand checks for it have not been run yet.

---

## 😤 Friction

- **Allow prompts.** Kiro once wrote a test harness to the system temp folder and asked me to approve every write. Throwaway files now go in a git-ignored `.scratch/` inside the repo.
- **Encoding.** On 22 November a Haiku run rewrote a task list through Windows PowerShell 5.1, which read UTF-8 as Windows-1252 and wrote it back with a byte order mark. 49 lines turned into mojibake. I restored the file from git, and every prompt now says to write files with the editor tool only.
- **Rules followed too literally.** My steering file bans magic numbers. Kiro obeyed by writing `TUNING.nearPlane / TUNING.nearPlane` where it meant `1`. Review caught it.
- **Flaky end-to-end tests.** One Playwright test failed on a loaded machine because four round trips sat inside a timed hold. It passed five runs in a row after the fix. A 5-second timeout also failed once while two dev servers were running.
- **Stale spec text.** Kiro noticed outdated sentences after a spec change and reported them, but did not fix text outside the task. That is the right call, but someone still has to fix them.
- **Long journals.** Kiro writes a detailed journal entry per task, 2,078 lines on 24 November and 3,032 lines on 4 December. It is honest and checkable, and it takes time to read.

The biggest gap is one no test could close. On my real camera, the hold on a target never completed, because pose frames came at 4 to 7 per second. The fix was a GPU delegate, which cut median inference from 64.7 ms to 29.7 ms on my machine. After a measurement, Kiro made the change in one 22-minute session.

---

## 🤖 What I'd Tell Another Builder

- **Review the spec, not just the code.** The two best finds were contradictions in prose.
- **Make tests prove they can fail.** A mutation check costs credits and time, so cap it and aim it at the invariants.
- **Match the model to the task.** Pay for effort where the design is hard. Let a cheap model do the well-specified work.
- **Fix forward.** New commits for every correction keep the history honest.
- **Keep throwaway files inside the repo, and write files with the editor tool.**

:::tip
Ask your agent to say "not verified" in its own reports. Mine does, and it saved me from believing the camera path worked.
:::

So far, Kiro has been good at keeping a large spec and a large test suite consistent, and weaker at the fiddly parts of a Windows machine. Today, 4 December, is the submission deadline (14:00 Pacific). I'll write the final verdict after it, when I know whether the whole thing ships.
