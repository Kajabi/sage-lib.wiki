_This page is deprecated in favor of the [UXD Handbook](https://github.com/Kajabi/UXD-Handbook/blob/main/practice/git/version-bump.md)._

# Version Bump Process

The following steps outline the process in which to update `kajabi-products` with any changes from this repo, `sage-lib`.

* [Creating new Sage and Version Bump PRs](https://github.com/Kajabi/UXD-Handbook/blob/main/practice/git/sage-prs.md)

## Table of Contents
1. [Automatic: Last call for Bump PR's](https://github.com/Kajabi/sage-lib/wiki/Version-Bump-Process#1-automatic-last-call-for-bump-prs)
2. [PR Approval](https://github.com/Kajabi/sage-lib/wiki/Version-Bump-Process#2-pr-approval)
3. [Ensure branches are up-to-date](https://github.com/Kajabi/sage-lib/wiki/Version-Bump-Process#3-ensure-branches-are-up-to-date)
4. [Merge into `main`](https://github.com/Kajabi/sage-lib/wiki/Version-Bump-Process#4-merge-into-main)
5. [Kajabi Products PR](https://github.com/Kajabi/sage-lib/wiki/Version-Bump-Process#5-kajabi-products-pr)
6. [QA Approval](https://github.com/Kajabi/sage-lib/wiki/Version-Bump-Process#6-qa-approval)
7. [Merge Version Bump PR](https://github.com/Kajabi/sage-lib/wiki/Version-Bump-Process#7-merge-version-bump-pr)
8. [Post release tasks](https://github.com/Kajabi/sage-lib/wiki/Version-Bump-Process#8-post-release-tasks)

## 1. Automatic: Last call for Bump PR's

Every Tuesday and Friday, in the Slack `#ux-dev` channel, two messages will automatically broadcast as a reminder to submit PR's for the next version bump.

## 2. PR Approval
1. On the day of the bump, move the PR out of Draft and [into Ready to review](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/changing-the-stage-of-a-pull-request#marking-a-pull-request-as-ready-for-review).
2. At least one other approval is needed to approve this PR.

📄 _Note: Once the the PR is set to "Ready for review", all new PR's for Sage are to be included in the following weeks' version bump_

## 3. Ensure branches are up-to-date

⚠️ **Before merging**, ensure the `develop` and `main` branches in `sage-lib` are up-to-date. Run the following steps:

1. `yarn branches:update`
    -  _Note: if you don't want to alter your stashed work, run the following steps manually, skipping the `git stash` and `git stash pop` commands_
    - FYI: This script runs the following commands automatically:
        - `git checkout main`
        - `git pull`
        - `git checkout develop`
        - `git pull`
        - `git stash`
        - `git rebase main`
        - `git stash pop`

2. Fix any rebase issues from step 1
3. Run `git push -f` on the `develop` branch

## 4. Merge into `main`

1. Merge the branch into `main`
    - **Do not** delete the branch when prompted
2. [View Actions to determine all workflows are successful](https://github.com/Kajabi/sage-lib/actions) 
    - This process can take approx. 5-10 minutes to complete
    - If any Jobs fail, reach out to the `#ux-dev` channel for assistance, if needed
3. Once the Jobs are successful, **follow the [steps in #3](https://github.com/Kajabi/sage-lib/wiki/Version-Bump-Process#3-ensure-main-and-develop-branches-are-up-to-date) one more time**

## 5. Kajabi Products PR
1. Create a branch in `kajabi-products` for the version update, [example of a recent branch/PR](https://github.com/Kajabi/kajabi-products/pull/19946)
   - Find the current version release in the [tags page of the repo](https://github.com/Kajabi/sage-lib/tags)
2. Update the versions and refresh the lock files
    1. Open `Gemfile` and locate `gem "sage_rails"`.
        - Update `sage@` to match the version for `@kajabi/sage@` in the [tags page](https://github.com/Kajabi/sage-lib/tags)
    2. Open `package.json` and locate `@kajabi/sage-packs` and `@kajabi/sage-react`.
        - Update each to match the version in `@kajabi/sage-packs` and `@kajabi/sage-react@` in the [tags page](https://github.com/Kajabi/sage-lib/tags)
    3. Run `yarn refresh`. This will result in five files changed: 
       - `Gemfile`
       - `Gemfile.lock`
       - `Gemfile_next.lock`
       - `package.json`
       - `yarn.lock`

3. Commit and push changes in order to open the `kajabi-products` version bump PR. The PR should follow [this template](https://github.com/Kajabi/sage-lib/wiki/Version-Bump-Process#templates)
4. Remove the PR numbers from the `kajabi-products` PR details to avoid GitHub linking to the wrong issues

## 6. QA Approval

* Announce the PR as an FYI to the `#dev` and `#ux-quality` Slack channels. Here is a sample message:

> :sage: FYI we have a Sage bump drafted here for v[version]. Welcoming any reviews. [link]

* Once QA from all teams have approved the PR, the PR can be merged

### Patches to `sage-lib`

If any patches are needed to `sage-lib` after the `develop` branch PR is merged, follow the steps below.

1. Create a PR directly to the `main` branch
2. Once approved, merge PR to `main`
3. GitHub Actions will trigger new packages and versions
4. Update the `kajabi-products` Version Bump PR with the latest version numbers by following the steps starting in [Step 5](https://github.com/Kajabi/sage-lib/wiki/Version-Bump-Process/_edit#5-update-kajabi-products), number 2
5. Rebase `develop` against `main` following [steps in #3](https://github.com/Kajabi/sage-lib/wiki/Version-Bump-Process#3-ensure-main-and-develop-branches-are-up-to-date)

### Patches to the `kajabi-products` Version Bump PR
Issues may be uncovered while QE is testing the `kajabi-products` version bump. This is perfectly normal; the app has many moving parts. The next steps will be to determine the importance, size, and scale of the issue. Refer to the [decision tree](https://github.com/Kajabi/sage-lib/wiki/Version-bump-patch-decision-tree) and determine whether a patch or revert is needed to continue.

## 7. Merge Version Bump PR

1. Merge the PR
2. Notify the `#dev` and `#ux-quality` channels that the version bump is complete
3. 🎉

## 8. Post-release tasks
<!--
### 1. Update the release version on Github
1. Create a new release by clicking the "Draft a new release" link on the [Github Releases page](https://github.com/Kajabi/sage-lib/releases).
2. For the tag version, type the version number as `v[version]`
3. Update the branch to indicate `@Target: main`
4. In the "Release title" field, type `v[version]` as the release title
5. In the "Describe this release" textarea, link to the `sage-lib` version bump PR as "change log"
6. Click "Publish release"
-->

* Update the release version in `#uxd` Slack channel for the topic

<!--
### 2. Close and update milestones in GitHub
1. In either the [GitHub Issues](https://github.com/Kajabi/sage-lib/issues) or Pull Requests view of the repo, click on "[Milestones](https://github.com/Kajabi/sage-lib/milestones)" near the top of the page
2. Find the title of the milestone that you've just released (this should appear in the [semantic versioning format](https://semver.org/) `vX.Y.Z`, and match the released version number)
  - If the release version number does not exactly match your release number, edit the milestone and modify the release number to the actual release number
3. Click "Close", located underneath the completion % meter to close the milestone
4. If the next (upcoming) milestone is not displayed in the list, create a new milestone using the same numbering format `vX.Y.Z`. In most cases, the only change will be to the minor version/second digit (`Y`), which is incremented by `1`. The other two version numbers will remain the same as the previous version.
-->

------

## Templates

### `kajabi-products` Version Bump PR Template

#### Description

This PR bumps Sage to:

- Sage Rails v[num] (Gemfile)
- Sage Packs v[num] (package.json)
- Sage React v[num] (package.json)

[View the master change log](#link-to-version-bump-pr) for what's included.

#### Impact

_(... steps copied from `sage-lib` next version bump PR with PR numbers removed)_