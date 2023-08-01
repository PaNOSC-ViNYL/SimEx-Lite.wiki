1. Branch from the current `main` branch
2. Identify the official repo as upstream: `git remote rename origin upstream`
3. Develop into the newly created branch
4. Create appropriate unit tests in [tests](https://github.com/PaNOSC-ViNYL/SimEx-Lite/tree/main/tests)
5. Test current development as indicated in the testing document.
6. `git pull upstream main`
7. `git rebase -i main` w.r.t. current main branch to include the latest updates and squashing commits to a minimum. See also [here](https://opensource.com/article/20/4/git-rebase-i).
7. (Optional) Add your own forked repo as a new remote, we name it "FORKED" here, and please replace "GITLINK" with the link of the repo you would like to add: `git remote add FORKED GITLINK`.
8. Push your `BRANCH` to the upstream repo: `git push -f upstream BRANCH` or the forked repo: `git push -f FORKED BRANCH`.
7. Create a pull request (PR) to the `main` branch on the GitHub page.
8. PR should be reviewed and approved and be passing all CI tests.
9. If passing all tests, Choose `Rebase and merge` to merge the PR with no further squashing.