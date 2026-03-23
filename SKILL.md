---
name: git-recap
description: Audit git history and GitHub PR context for work attributed to one or more authors over a time range, then produce both monthly raw outputs and a merged narrative summary. Use when the user asks for a retrospective, work summary, contribution audit, PR-backed accomplishment list, or history review for a specific person in a repository.
---

# Git Recap

## Required Inputs

Collect or infer:

- repository path;
- author identities to match in git history;
- date range;
- whether output should be monthly, merged, or both;
- desired output file location.

If the user does not specify all of these, infer what you can from context and ask for the missing pieces that materially change the result.

## Default Workflow

Copy this checklist and work through it:

```text
History Audit Progress
- [ ] Confirm repo path, authors, and date range
- [ ] Verify git remote and gh availability
- [ ] Split the time range into months
- [ ] If aggregating over a long timeframe e.g. 1 year or more, launch one subagent per month
- [ ] For each month: map commits to PRs and fetch PR descriptions
- [ ] Save one raw monthly output file per month
- [ ] Merge overlapping projects across months
- [ ] Write a final narrative summary
- [ ] Verify the saved files exist
```

## Audit Procedure

### 1. Establish the search surface

Use the local repo as canonical source, not only GitHub search. Work that was merged by someone else, had a different PR author, or existed as WIP/fixup commits before squash merge will only be visible in local git history.

Identify all author variants:

- Run `git shortlog -sne --all` to discover every name/email combination in the repo.
- Include GitHub noreply emails, work/personal emails, full and abbreviated names, and older machine-local identities.
- Use case-insensitive matching; a weak author filter silently misses work.

Check `git remote -v` and confirm `gh` works before relying on PR metadata.

### 2. Split by month

- Break the requested date range into calendar months.
- Use one focused subagent per month so each has a small, bounded search space.
- For very large repos, consider batching months into quarters first and drilling down only where activity exists.

### 3. Monthly subagent prompt

Use a prompt like this for each monthly subagent:

```text
Analyze repository history for one month only.
Repo: <path>
Month: <YYYY-MM>
Authors: <aliases>

Tasks:
1. Find commits in this month by those authors.
2. Extract PR numbers from commit subjects when present as (#12345).
3. For each unique PR number, fetch title, body, URL, mergedAt, and author with gh.
4. Note direct commits without PR numbers.
5. Return:
   - Month:
   - PRs:
   - Direct commits without PR:
   - Cross-month carryover clues:
```

The carryover clues section is critical — without it, the final merge cannot connect projects that span multiple months.

### 4. PR number extraction

PR numbers from commit subjects (`(#12345)`) are the primary link between commits and PRs, but they are imperfect:

- Squash merges usually include the PR number; direct branch commits often do not.
- Revert titles and stash/WIP messages can mention unrelated PR numbers.

Only include a PR when there is a matching in-range commit attributed to the requested author. Note direct commits separately when no PR number is present.

Use `gh pr view <number> --json title,body,url,mergedAt,author` to fetch PR metadata. PR descriptions provide feature intent, rollout notes, dependencies, ticket references, and testing context that commit subjects alone cannot convey.

### 5. Handle date boundaries

Scope by **commit date** for authored work, not merged date. A PR merged in one month may have branch work from an earlier month, and vice versa. Use merged date only as context in the output; be explicit when a PR appears because of a matching commit, not because it merged that month.

### 6. Merge across months

Do not stop at a PR dump. Merge the monthly results into project themes such as:

- product features;
- platform/infrastructure;
- developer tooling;
- AI/media systems;
- frontend modernization;
- reliability and observability.

Group related work that spans multiple months into a single narrative thread. Many real projects (infrastructure migrations, feature stacks, platform work) span several months — stopping at monthly outputs fragments them.

### 7. Save both output layers by default

Unless the user asks otherwise, write:

- one raw monthly file per month, named `YYYY-MM.txt`;
- one merged summary file covering the full range.

Prefer straightforward names:

```text
monthly_recaps/
  2025-01.txt
  2025-02.txt
  ...
git_recap_jan25_to_mar26.txt
```

Optionally add an index file summarizing each month in 1-2 lines linking to the month files.

## Output Guidance

### Raw monthly files

Keep them close to the subagent result:

- include PR numbers, titles, URLs, merged dates, summaries, and carryover clues;
- keep them structured and scannable;
- preserve enough detail that the merged summary can be re-derived later.

### Merged narrative summary

The merged summary should:

- read like an achievement narrative, not a changelog;
- group work into themes and time periods;
- highlight systems, outcomes, and ownership;
- include a short resume-ready section when useful.

If the user wants resume-ready output, add an explicit "impact phrasing" pass after the technical merge.

## Quality Bar

Before finishing, verify:

- every listed PR is backed by a matching commit in the requested date range and author filter;
- `gh` descriptions were used for context where a PR was found;
- cross-month projects were merged rather than repeated month by month;
- all promised files were written and checked.

## Common Pitfalls

- Do not rely only on PR author; use local git history as the source of truth.
- Do not assume one email or one display name is enough — always check `git shortlog -sne --all`.
- Do not treat stash messages or unrelated revert titles as standalone authored PRs unless there is matching work in-range.
- Do not output only raw monthly notes when the user asked for a synthesized story.
- Do not conflate commit dates with merge dates; scope authorship by commit date.
