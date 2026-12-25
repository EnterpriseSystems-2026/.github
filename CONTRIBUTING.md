# Contributing to the Prescription Management System

Use the same workflow in the API, web, database and Playwright repositories. The organisation profile repository is separate.

## Branches and review

| Branch | Purpose | GitHub rules |
| --- | --- | --- |
| `main` | Default branch and stable releases | Pull request with one approving review. No direct pushes, force pushes or deletion. |
| `dev` | Integrated work for the next release | Pull request required. No direct pushes, force pushes or deletion. No minimum approvals during initial setup. |
| `feature/KAN-123-short-name` | One Jira story | Start from the latest dev and open a pull request back to dev. |
| `fix/KAN-123-short-name` or `docs/KAN-123-short-name` | Defect or documentation work | Follow the same review path as a feature. |

Request peer review on dev whenever possible. Once a second reviewer has write access, consider requiring one approval on dev too. The author cannot approve their own release. The branch name format and the choice of PR source are team conventions. GitHub enforces the protected branch rules above. Required automated checks can be added after real workflows exist.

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

- Select **dev** as the base for feature PRs. GitHub may suggest main because it is the default. Review the diff, run the relevant checks and squash the feature PR with the Jira key in the title.
- For a release, open a PR from **dev into main**. List included Jira keys, linked PRs, matching repository revisions, migration order and verification results. Obtain one eligible teammate's approval. Use a merge commit to preserve shared history between the long-lived branches.
- Delete only merged short-lived branches. If a change lands on main outside the release path, bring it back to dev through a PR. Never reset a shared branch to reconcile changes.

## Maintainer checklist

- In GitHub, open **Settings → Rules → Rulesets** to inspect **Protect main** and **Protect dev**. Both target exact branch names. Keep at least one eligible reviewer available before releasing.
- In Jira, have an administrator connect **GitHub for Atlassian** to the correct site and organisation. Select the four project repositories and verify the first real branch appears in Jira. A chat connection to Atlassian alone does not sync GitHub activity. See [Atlassian's linking guide](https://support.atlassian.com/jira-cloud-administration/docs/use-the-github-for-jira-app).
