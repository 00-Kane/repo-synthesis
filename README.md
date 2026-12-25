# Repo Synthesis

[Русский](README.ru.md) · [Read the skill](SKILL.md) · [Design influences](#design-influences)

An agent skill for deciding **what to reuse, what to combine, and what to build**. Give your coding agent a problem or a shortlist of repositories. It traces one example through the alternatives and checks where each one breaks.

> Two projects can cover every feature on your list and still lose data where they meet. A counter can emit `0` correctly while a CSV exporter turns it into an empty cell. A useful comparison follows the zero all the way to the file.

## Try it

Clone into a fresh directory and point your agent at [SKILL.md](SKILL.md).

```sh
git clone https://github.com/00-Kane/repo-synthesis.git
```

If your agent discovers skills by folder, place the checkout under its skills directory as `repo-synthesis/`. The instructions are in Russian. You can request an English response. The skill is plain Markdown. Web search and parallel reviewers depend on the host agent. The optional `omnisearch` integration is useful for open-ended searches.

```text
Read repo-synthesis/SKILL.md and use it in design mode. Answer in English.
Compare Python's csv module, pandas and DuckDB for converting small
JSON files into CSV offline. Keep zero distinct from missing data.
Show the simplest viable option, the evidence and one test that
would change your recommendation. Don't change any files.
```

## Choose the scope

| Request | What the agent does |
| --- | --- |
| **Research** | Find existing solutions, cite the closest matches and identify gaps. Stop before edits. |
| **Design** | Compare mechanisms, test assumptions and propose a design with an acceptance test. |
| **Build** | Implement the chosen approach within the requested scope, then compare it with the baseline on identical inputs. |

If you give a closed list of sources, the agent stays within it. On a repeat visit, it checks which conclusions depend on changed requirements, files or releases.

## What makes a combination worth keeping?

The skill looks for shared principles, alternatives, complementary pieces, conflicts and useful outliers. Each proposed combination has to address a concrete gap. An unmet requirement rules a candidate out. Missing evidence calls for a targeted check.

To try the method on itself, ask your agent to compare this skill with the five sources below. Save the original instruction, change one decision rule, then run both versions on the same task. Check whether a different decision actually improves the result.

**Future work** · [Recursive skill improvement](docs/self-improvement.md) would collect ideas, compare versions blindly and adopt changes only after checking for regressions. This loop is outside the current MVP.

## Design influences

| Source | Idea explored |
| --- | --- |
| [Search First](https://github.com/affaan-m/ECC/blob/88e768f5966094ce7ee163d205ce61c0a566ae31/skills/search-first/SKILL.md#L65-L104) | Check the local solution before widening the search. |
| [PavedPath Code](https://github.com/Jia-Ethan/pavedpath-code/blob/97a319fcfd3f9b68976690e04f3b511d6171a300/references/extraction-playbook.md#L9-L26) | Trace a proposed fix to the release that actually contains it. |
| [Crew Research](https://github.com/smileynet/crew-research/blob/96a3d1bde41df8bbcf03a10349ba1f3fa9862b75/atomics/skills/study-all-references/SKILL.md#L14-L39) | Reuse earlier reviews and split independent research. |
| [Synthesize Patterns](https://github.com/muselesscreator/ui-skills/blob/b9250f83739f1e3a420d8fbd01d6f3eb6a1a06c8/synthesize-patterns/SKILL.md#L95-L157) | Compare the relationships between mechanisms across projects. |
| [Never Reinvent the Wheel](https://github.com/Puss-M/Never-Reinvent-the-Wheel/blob/781ddbb71b6c9485ba125f907e9fdae1455aecab/src/decide.ts#L286-L373) | Separate mandatory conditions from preferences and allow an inconclusive result. |
