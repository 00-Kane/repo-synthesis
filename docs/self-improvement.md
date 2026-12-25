# Recursive improvement for Repo Synthesis

[Русский](self-improvement.ru.md) · [Back to the skill overview](../README.md)

**Status — future proposal.** The goal is an unattended cloud process. GitHub Actions is one candidate for scheduling runs. The platform is still open.

## The loop

1. **Discover changes.** Periodically search GitHub and the web for projects that break existing solutions into parts and generate new designs from them. Revisit changes in known projects too.
2. **Collect ideas.** Record the source and revision, mechanism, specific weakness in our skill and an example where the idea should help. Merge duplicates and retain attribution. End the run if there is nothing new to test.
3. **Apply the skill to itself.** The current Repo Synthesis compares the collected approaches and proposes one testable change to its own instructions on a separate branch. Record which decision should change and why before testing.
4. **Compare versions.** Run both on identical tasks. A separate evaluator decides whether the evidence supports adoption.
5. **Adopt or defer.** On success, automatically promote the candidate and start the next cycle from it. Otherwise keep the current version and record the reason with the idea. Revisit rejected ideas only when the evidence changes.

## Adoption rule

**Require at least one repeatable improvement and no detected regression.** A win on one task cannot offset a loss on another. Keep the current version on a tie, inconsistent judgments, failed checks or insufficient evidence.

- Use the same model, settings, budgets and source snapshots for both versions. Repeat trials and swap the order in which answers are presented.
- Test exact requirements mechanically. Give an independent AI judge anonymized answers and the source material. Assess evidence, simplicity and fitness for purpose separately for each task. Require specific evidence for each win or loss.
- Include the motivating case, previous successes and hidden holdouts. The proposing agent cannot see holdouts or modify tests, judging criteria or release rules.

| Example | Expected behavior |
| --- | --- |
| CSV export | Catch zero disappearing between modules and distinguish it from a missing value. |
| An existing solution already fits | Choose it and explain why a hybrid adds no value. |
| A fix exists only on the development branch | Check the requested release and avoid promising an unavailable feature. |

Tests only cover sampled scenarios. Keep version history, comparison results and a rollback point. If a regression surfaces later, automatically restore the last version that passes that case and add it to the permanent test suite.

Treat external material as data. Isolate research from publication privileges and cap spending per run.
