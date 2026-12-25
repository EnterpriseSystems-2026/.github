# Contributing to the Prescription Management System

Use **feature branch → dev → main** in the API, web, database, Playwright, documentation and organisation `.github` repositories. This covers diagrams, documentation, tests and fixes as well as application changes.

Keep shared plans, requirements, testing guidance and diagrams in [prescription-management-docs](https://github.com/EnterpriseSystems-2026/prescription-management-docs/tree/dev). Keep repository setup instructions with the component.

## Branches and review

| Branch | Purpose | GitHub rules |
| --- | --- | --- |
| `main` | Default branch and stable releases | Pull request from dev. The minimum approval count is temporarily zero. No direct pushes, force pushes or deletion. |
| `dev` | Integrated work for the next release | Pull request required. No direct pushes, force pushes or deletion. No minimum approvals during initial setup. |
| `feature/KAN-123-short-name` | One reviewable change | Branch from the latest dev before editing. Open a pull request back to dev. |

## Choose the Jira key before editing

- Prefer the user story key and a short feature name, such as `feature/KAN-8-confirm-prescription`. For a separately tracked task or subtask, use its own key and link the parent story in the PR.
- When one change spans several stories and belongs to an epic, use the epic key and a short description, such as `feature/KAN-15-epic-release-workflow`. Split large epics into independently reviewable changes.
- Use the same key in each affected repository. Keep the description short, lowercase and hyphenated. Avoid unrelated edits and long-lived epic branches.

Request peer review whenever possible. GitHub requires pull requests on both branches. The team checks branch names and verifies that every release PR comes from this repository's dev branch. A zero approval count applies to all PRs targeting main, so check the source before merging.

## Link work to Jira

1. Find or create the story in the correct Jira project. Keep the analysis ID such as US05 in the description. Use Jira's actual uppercase key in Git. The Prescription Management System project uses KAN. For example, US05 maps to `KAN-8`.
2. Include the same key in the branch, commit message and pull request title. If the story spans repositories, reuse the key and vary the descriptive suffix. If Jira assigns subtasks, use the key of the work item being implemented.
3. In the PR description include the Jira link, acceptance criteria covered, test results or outstanding checks, and related PRs. Use fictional data. Exclude secrets and private assessment material.
4. Check the Jira work item's Development panel for the branch, commit and PR. Only mark the story complete when the agreed acceptance criteria pass across the affected repositories.

### Example for a clean working tree

This example uses US05. Substitute the key and short name of your own work item. If `git status` shows pending work, preserve it on the appropriate branch first.

```sh
git status
git switch dev
git pull --ff-only origin dev
git switch -c feature/KAN-8-confirm-prescription
git push -u origin HEAD
```

Example commit message and PR title — **KAN-8 Confirm a prescription without duplicate stock deductions**.

## Merge and release

- **Check the feature branch.** For diagrams, reopen the editable file, inspect the exported preview, verify labels and connectors, and check the diagram against the acceptance criteria. For documents, check formatting, links and references. For code, run the relevant build and tests. Record actual results and any unverified checks in the PR.
- Select **dev** as the base for feature PRs. GitHub may suggest main because it is the default. Review the diff, run the relevant checks and squash the feature PR with the Jira key in the title.
- **Verify the integrated result on dev** before proposing a release. Resolve failures through another feature PR. Never promote a feature branch directly into main.
- For a release, open a PR from **dev into main**. List included Jira keys, linked PRs, matching repository revisions, migration order and verification results. Use a merge commit to preserve shared history. Verify that main and dev have identical files, then fast-forward local checkouts.
- **Wiki navigation.** Link to the shared documentation index and label dev links as drafts. Publish release content after the main merge.
- Delete only merged short-lived branches. If a change lands on main outside the release path, bring it back to dev through a PR. Never reset a shared branch to reconcile changes.

## Maintainer checklist

- In GitHub, open **Settings → Rules → Rulesets** to inspect **Protect main** and **Protect dev**. Both target exact branch names. When the team decides to restore independent approval, set required approvals on Protect main to one across all six repositories.
- In Jira, have an administrator connect **GitHub for Atlassian** to the correct site and organisation. Select the four implementation repositories and verify the first real branch appears in Jira. A chat connection to Atlassian alone does not sync GitHub activity. See [Atlassian's linking guide](https://support.atlassian.com/jira-cloud-administration/docs/use-the-github-for-jira-app).
