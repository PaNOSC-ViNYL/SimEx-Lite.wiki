1. Branch from the current `main` branch
2. Develop into the newly created branch
3. Create appropriate unit tests in [tests](https://github.com/PaNOSC-ViNYL/SimEx-Lite/tree/main/tests)
4. Test current development as indicated in the testing document.
5. `git rebase -i main` w.r.t. current main branch to include the latest updates and squashing commits to a minimum. See also [here](https://opensource.com/article/20/4/git-rebase-i).
6. Push your `BRANCH` to the upstream repo: `git push -f upstream BRANCH`.
7. Create a pull request (PR) to the `master` branch on the GitHub page.
8. PR should be reviewed and approved and be passing all CI tests.
9. If passing all tests, Choose `Rebase and merge` to merge the PR with no further squashing.