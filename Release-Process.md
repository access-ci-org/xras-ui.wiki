Please follow these steps to make a new release of `@xras/ui`:

1. Use [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/) in the working branch, or in the merge commit when merging a pull request. To trigger a new release, the CI workflows need to see commits of type `feat` or `fix`.

2. Once `feat` or `fix` commits have been merged into the `main` branch, a release pull request will be created. Review and merge the pull request to make a new release on GitHub and publish it to NPM.  (If GitHub offers 3 choices of how to merge, just choose "create a merge commit."  Don't squash or rebase.)

To create a beta release, push an empty commit with the name of the version:
```
git commit --allow-empty -m "chore: release 0.10.0-beta1" -m "Release-As: 0.10.0-beta1"
git push
```