Our delightful Sage repository is built to be integrated as a part of the `kajabi-products` repository as a gem, so keeping Sage's version up to date is important to ensure the latest safe gem can be installed for use. 

## Update Sage's version

### Follow these steps to update Sage's version number:

1. On a new branch, modify `lib/sage/version.rb` to indicate the desired updated version number.
2. Update the Changelog here to accurately reflect what is included in this version.
3. Complete our normal PR process to review and merge this branch, including providing a link to the updated Changelog. _PR process should validate that this changelog reflects the included changes._

### Create a new release and tag
1. Navigate to the "Code" tab in the Sage Github repo.
2. You should see a bar with statistics listed near the top of the page, "500 commits", "33 branches", etc. Click on the item labelled with "x releases", which allows us to view both tags and releases.
3. The view you'll land on should be "Releases", with a list of previous releases.
4. Open a new tab or window with the [current changelog](https://github.com/Kajabi/sage/wiki/Changelog). We'll use this changelog to add to our release notes shortly.
5. Back on the "Releases" view, note the _current_ release version numbering and title, then click on the "Draft a new release" button near the top of the page.
6. In the "Tag version" field, add your _incremented_ release version (for example, "v1.0.1"). **Leave the target in the dropdown as "master"** &ndash; this will automatically tag the repo from the most current commit. We use semantic versioning with Sage, so be sure to [follow the guidelines](http://semver.org/).
7. Add a release title reflecting the tag name and following the format "Version x.x.x".
8. For the body text "Describe this release", copy and paste the notes from the Changelog.
9. That's it, you can now publish your release!

## Integrate with Kajabi
Once the updated version has been merged into the `master` branch, this new version can be included in `kajabi-products` and any other repositories that use the Sage gem.

Update this in `kajabi-products` as follows:

1. On a new branch, run `bundle update sage --conservative` to safely update just Sage and its necessary dependencies. Spin up the app to ensure the new gem does not create issues. Resolve any that occur.
2. Commit the changed files and open a PR. Follow the normal PR process, ensuring that at least the SRE team is included and approves before merging into master.
3. Once merged, the new gem can safely be used in consecutive work.

## Update the Sage public site
- TBD