Our Sage repository is built to be integrated as a part of the `kajabi-products` repository as a gem and internal NPM packages, so keeping Sage's version up to date is important to ensure the latest safe versions of each can be installed for use. 

NOTE: Our current practice around feature PRs and bumping Sage versions are [documented in detail here](https://github.com/Kajabi/UXD-Handbook/blob/main/practice/git/version-bump.md)

## Deploying and Updating Sage Package Versions

All it takes to generate new versions of any of the packages in `sage-lib` is to merge a PR onto `main`. GitHub Action Workflows takes over from there to deploy the changes to the public documentation sites and generate new package versions based on the conventional commits involved in the changed work.

After a merge onto `main`, it just takes a few minutes for the GitHub Actions to complete. You can monitor the progress in [GitHub Actions](https://github.com/Kajabi/sage-lib/actions)

## Integrate with Kajabi

Once new versions of the `sage-lib` packages are generated you can update any applications that use them to these new versions. `kajabi-products` contains some specific instructions [here](https://github.com/Kajabi/kajabi-products#upgrading-sage) regarding which files to update.
