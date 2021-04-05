Our delightful Sage repository is built to be integrated as a part of the `kajabi-products` repository as a gem and internal NPM packages, so keeping Sage's version up to date is important to ensure the latest safe versions of each can be installed for use. 

NOTE: Our current practice around feature PRs and bumping Sage versions is [documented in detail here](https://github.com/Kajabi/sage-lib/wiki/Version-Bump-Process)

## Deploying and Updating Sage Package Versions

All it takes to generate new versions of any of the packages in `sage-lib` is to merge a PR onto `master`. Our CI process takes over from there to both deploay the changes to the public documentation sites and to generate new package versions based on the conventional commits involved in the changed work.

After a merge onto master it just takes a few minutes for the CI to complete. You can monitor the progress

## Integrate with Kajabi

Once new versions of the `sage-lib` packages are generated you can update any applications that use them to these new versions. `kajabi-products` contains some specific instructions [here](https://github.com/Kajabi/kajabi-products#upgrading-sage) regarding which files to update.
