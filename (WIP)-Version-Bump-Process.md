# Version Bump Process

Because our design system touches on many aspects of the Kajabi application we need to be intentional in how we work from our small feature/fix branches all the way through validating these changes when the system is applied to the app. This page outlines the process for completing each of the aspects of this process.


## 1. Your Feature/Fix PR

1. Describe change geared towards UXD reviewers
1. Provide any viewing instructions for the change in `sage-lib` (docs or Storybook)
1. Provide ranking of impact in `kajabi-products` and testing steps geared towards QA:
	- Describe if/how instances should be impacted imagining your QA as the audience.
	- Rankings include:
		- Breaking: includes breaking change that needs patch
		- High: affects many features or is a substantive change to functionality. Extra care should be taken.
		- Medium: moderate changes or used moderately
		- Low: little to no expected impact in `kajabi-products`: new component or new features on a component that do not touch on defaults.
	- Provide specific places to check that represent known variations of the component. 
		- If no impact is expected still list a few examples that can verify this when practical
		- Consider instances outside your domain as well. 
		- Should not need to provide all instances, but only those representative of the component's use or that demonstrate you didn't break anything!
		- Place checkboxes next to verifiable items to help QA track what has been validated.

      **Samples:**

      > - (BREAKING) Changes to FeatureToggle require a patch in `kajabi-products` to adjust the configuration for links (to be included in version bump). However, current usage is under feature flag beta_features so should not affect otherwise. PR #17612 contains fixes to be merged afterwards.
      > - (Medium) Adds LabelGroup and LabelSecondaryButton to assist composition in Labels. Should not have effect on existing labels. Ensure labels look same and function as they have to date:
      >   - [ ] Product outline editor (React): publish status dropdowns
      >   - [ ] Contact import bulk actions step (React): Tag selections that appear below dropdown
      >   - [ ] Settings > Domain (Rails): see Kajabi default is displaying as before
      >   - [ ] Offers (Rails): publish status label appears as expected
      > - (Low) Add fullWidth modifier to React Button. Should have no effect on existing Buttons. Confirm that any buttons in the follow appear as expected:
      >   - [ ] New Contact import process
      >   - [ ] Product outline manager
      > - (Low) New Transaction Card. No impact as this is a new component.
	  
1. Author of the PR should have tested the QA steps themselves with the bridge on, even across functional domains, getting assistance as needed.
1. Ideally get 2 peers approval on PR.
1. Merge into `develop` unless coordinated with others as a time-sensitive fix.

NOTE: If your PR introduces BREAKING changes to `kajabi-products` you should HOLD merging this PR in `sage-lib` until you've drafted and linked to a PR in `kajabi-products` that provides the fixes. (See the BREAKING example above). Later, once the version bump moves forward this fix branch can be added onto the `kajabi-products` version bump branch.

## 2. `sage-lib` "Next Version Bump" PR

Your PR should merge into `develop` where it will collect with other folks' PRs to be released together when team desires to bump the versions accordingly.

We generally aim to complete such PRs on Wednesdays to help offset QA workload end of week and to provide time to integrate work for CF teams Thu-Fri.

So after you merge to `develop` find the existing Next Version Bump PR (or create one if you're the first since the last one). **Copy and paste your impact and QA testing steps into the description of the PR** and along with a link to your merged PR. For example:

> - [ #295 ](https://github.com/Kajabi/sage-lib/pull/295) (Medium) Adds LabelGroup and LabelSecondaryButton to... 

Watch for announcements about processing a version bump so you can be quick to approve your additions on this PR.

NOTE: Whenever `develop` is merged to `master` it is wise to rebase it afresh against `master` after the CI processes have completed in order to avoid unnecessary future merge conflicts. Similarly, if any PRs are made directly to `master`, `develop` should be rebased then as well.

## 3. `kajabi-products` Version Bump PR

When a version bumps in `sage-lib` the `kajabi-products` repo needs to be updated to point to the new versions of the related packages. Instructions for this process are included in the `kajabi-products` [README](https://github.com/Kajabi/kajabi-products/blob/master/README.md). 

The PR in `kajabi-products` itself should include the following:

- the version bump information
- a link to the `sage-lib` bump PR for reference to the changed code there. 
- the Impact and QA Testing list from that PR so that QA can complete the checklist items.
- your CF team's QA and Tech lead should be added as reviewers in addition to the `UX Developers` team.

This PR itself should be announced as an FYI to the `#dev` and `#ux-quality` Slack channels and CC to your team's tech lead and QA. Here is a sample message:

> :sage: FYI we have a sage bump drafted here for v[version]. Welcoming any reviews. [link] CC: your tech lead/qa

If the PR CI shows any failed specs check with the appropriate team, and, ideally, add a comment on the PR regarding the relevance of the failing specs for future reference.

If any patches are needed before the version bump PR should be completed, such patches in `sage-lib` can be made through PRs directly to the `master` branch in `sage-lib` which will trigger CI to generate new packages and versions. You can then update the existing version bump PR in `kajabi-products` with the latest version numbers to include the patch. Note that `develop` should be rebased against `master` in this situation in order to avoid future unnecessary merge conflicts.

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

_(... steps copied from `sage-lib` next version bump PR)_