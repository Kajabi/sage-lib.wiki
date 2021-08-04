# Version Bump Process

Sage, Kajabi's design system, touches on many aspects of the Kajabi application. We need to be intentional in how we work so this means that all of our changes, large and small, should be validated when the system is applied to the app. Rather than merge our PR's directly into the main branch (`master`), we merge all work into `develop` first, then, on a regular basis and in a controlled process (see steps below), we merge `develop` into the main branch. This kicks off the Version Bump process. Follow the steps in this document to bump the `sage-lib` packages in `kajabi-products`.

## 1. Last call for Bump PR's

Every Tuesday, in the Slack `#ux-dev` channel, two messages will broadcast automatically as a reminder to submit PR's for this weeks Sage Version Bump.  

- Starting every Wednesday, any new PR's for Sage should be included in the next weeks version bump

## 2. Move to "Ready for review" and get PR approved

1. First thing Wednesday, move the PR out of Draft and into Review. [See this link for how to convert PR to "Ready for review"](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/changing-the-stage-of-a-pull-request#marking-a-pull-request-as-ready-for-review).
2. At least one other approval is needed to approve this PR.

## 3. Ensure `master` and `develop` branches are up-to-date

Prior to merging, ensure the `develop` and `master` branches in `sage-lib` are up-to-date. Run the following steps:

1. `git checkout master`
2. `git pull`
3. `git checkout develop`
4. `git pull`
5. `git rebase master`
6. `git push -f`

## 4. Merge `develop` into `master`

1. Merge the branch into `master`
    - **Do not** delete the branch when prompted
2. [View the pipeline to determine all Jobs are passed](https://app.circleci.com/pipelines/github/Kajabi/sage-lib) 
    - This process can take approx. 5-10 minutes to complete
    - Ensure that the "release" Job is green before continuing to the next step
    - If any Jobs fail, reach out to the `#ux-dev` channel for assistance, if needed
3. Once the Jobs are successful, follow the [steps in #3](https://github.com/Kajabi/sage-lib/wiki/Version-Bump-Process#3-ensure-master-and-develop-branches-are-up-to-date) one more time

## 5. Update `kajabi-products`

1. Destroy the bridge to `kajabi-products` within `sage-lib`
   - `yarn bridge:kajabi-products:destroy`
2. Create a branch in `kajabi-products` for the version update, [example of a recent branch/PR](https://github.com/Kajabi/kajabi-products/pull/19946)
   - Find the current version release in the [tags page of the repo](https://github.com/Kajabi/sage-lib/tags)
3. Update the versions and refresh the lock files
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

4. Commit and push changes in order to open the `kajabi-products` version bump PR. The PR should follow [this template](https://github.com/Kajabi/sage-lib/wiki/Version-Bump-Process#templates)
5. Remove the PR numbers from the `kajabi-products` PR details to avoid GitHub linking to the wrong issues

## 6. QA Approval

* Announce the PR as an FYI to the `#dev` and `#ux-quality` Slack channels. CC to your team's tech lead and QA. Here is a sample message:

> :sage: FYI we have a Sage bump drafted here for v[version]. Welcoming any reviews. [link] CC: your tech lead/qa

* Once QA from all teams have approved the PR, the PR can be merged

_Note:_ If any patches are needed before the version bump PR should be completed, such patches in `sage-lib` can be made through PRs directly to the `master` branch in `sage-lib` which will trigger CI to generate new packages and versions. You can then update the existing version bump PR in `kajabi-products` with the latest version numbers to include the patch. Note that `develop` should be rebased against `master` in this situation in order to avoid future unnecessary merge conflicts.

## 7. Merge Version Bump PR

1. Merge the PR
2. Notify the `#dev` and `#ux-quality` channels with the great news
3. 🎉

## 8. Sage release cleanup
### Update the release version on Github
1. Create a new release by clicking the "Draft a new release" link on the [Github Releases page](https://github.com/Kajabi/sage-lib/releases).
2. For the tag version, type the version number as `v[version]`
3. In the "Release title" field, type `v[version]` as the release title
4. In the "Describe this release" textarea, link to the version bump PR
5. Click "Publish release"

### Update the release version in `#uxd` Slack channel for the topic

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