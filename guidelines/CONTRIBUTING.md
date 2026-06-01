# Contribution Guidelines - GSSoC'26

Read this before you raise your first PR. Most of the questions people ask in the first few days are answered here.

---

## The basics

- Only work on issues that have the `gssoc:approved` label. Issues without it don't count toward the program.
- Comment on the issue you want to work on and wait for it to be assigned before starting. Don't raise a PR for an issue that isn't assigned to you.
- One issue per person at a time. Finish what you pick up before jumping to the next one.
- If you get assigned and go quiet for **5+ days** without any update, the issue will be reassigned. Drop a comment if you need more time - that's all it takes.

---

## Before you raise a PR

- Make sure your fork is up to date with the main repo before you start working. Stale branches cause merge conflicts.
- Work on a separate branch for every issue. Never push directly to `main`.
- Test your changes before submitting. If the project has a test suite, make sure it passes.
- Keep the PR focused - one PR for one issue. Don't bundle unrelated changes together.

---

## PR quality

Maintainers review a lot of PRs. Here's what makes yours stand out:

- **Clear title** - describe what the PR does, not what you changed (e.g. "Fix broken navigation on mobile" not "updated navbar.js")
- **Reference the issue** - add `Closes #<issue-number>` in your PR description so it links automatically
- **Explain the change** - a couple of sentences about what you did and why is enough. Screenshots help for UI changes.
- **Follow the project's code style** - match what's already there. Don't reformat files that have nothing to do with your issue.

---

## What not to do

- Don't raise PRs for issues you weren't assigned to.
- Don't raise multiple PRs for the same issue.
- Don't make unnecessary changes to files outside the scope of your issue - it adds noise to the review.
- Don't spam maintainers in comments asking for reviews. They'll get to it.
- Don't create issues without checking if a similar one already exists.

---

## Spam and low-quality contributions

Spam PRs and clearly low-effort contributions will be closed and may affect your standing in the program. If you're unsure whether something qualifies, ask in [discussions](https://github.com/orgs/GSSoC26/discussions/new/choose) before spending time on it.

---

## Communication

All program-related questions go to [discussions](https://github.com/orgs/GSSoC26/discussions/new/choose). We aim to respond within 15 minutes. Don't DM maintainers - keeping things public helps everyone with the same question.

---

## Labels and scoring

Check the [README](../README.md#how-the-point-system-works) for a full breakdown of how labels and points work.

---

That's it. Keep things clean, communicate well, and focus on contributions that genuinely help the project. Happy contributing.
