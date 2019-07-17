PatternFly uses `lerna` along with CircleCI to continually test and generate preview links for PRs, as well as create rolling-prereleases for `master`.

Our CircleCI flow for PRs looks like this:

![CircleCI PR flow](https://i.imgur.com/AhX824I.png)

Master gets an additional `deploy_prerelease` step, and updates the docs at https://patternfly-react.surge.sh:

![CircleCI master flow](https://i.imgur.com/yPl1hOC.png)

Our CircleCI config is [here](https://github.com/patternfly/patternfly-react/blob/master/.circleci/config.yml), along with our [shell scripts](https://github.com/patternfly/patternfly-react/tree/master/.circleci) for many of the steps.

Some things to note about the config:
- We cache node_modules based off of `yarn.lock`
- We cache dist folders and selectively build the projects that have changed.
- We only build our integration tests because running them takes >10m