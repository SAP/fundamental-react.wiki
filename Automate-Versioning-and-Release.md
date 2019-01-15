# Setting up a new repo

## Convert develop to master branch
1. delete master branch
1. rename develop to master 

## Environmental Variables
In https://travis-ci.org/SAP/your-repo/settings, add:
* GH_TOKEN (from fundamental-bot - https://github.com/settings/tokens) 
* AUTH_TOKEN (from npmjs.com)
* NPM_EMAIL
* NPM_PASSWORD
* NPM_USERNAME

Remember to escape special characters.

## Fundamental-bot
* Log into fundamental-bot and sign CLA for the repo you will be pushing to.
* Add fundamental-bot to your team.

## Repository Settings
**IMPORTANT**: Add fundamental-bot as an admin.

### Settings

### Branch Protection Rules
1. require pull request reviews before merging
1. require status checks to pass - travis ci & CLA
1. Restrict who can push to matching branches (add team here)

# Code Changes

## .travis.yml

```
language: node_js
node_js:
- 8.9.0
dist: trusty
git:
  depth: false
script:
  - npm run build
jobs:
  include:
  - stage: "Fundamental-react: Test & Lint"
    script: npm run lint && npm run test:coveralls
  - stage: Deploy
    if: branch = master AND type != pull_request
    before_deploy:
    - bash ./ci-scripts/setup_npm.sh
    deploy:
      - provider: script
        script: bash ./ci-scripts/publish.sh $TRAVIS_BRANCH $TRAVIS_BUILD_NUMBER
        skip_cleanup: true
notifications:
  email:
    on_failure: always
    on_success: change
```
> **NOTE:** Change the first job/stage to whatever the repo specifically needs in way of linting and testing.


## ci-scripts/publish.sh
```
#! /bin/bash

# publish releases (already tagged by publish_release.sh)
if [[ "$TRAVIS_COMMIT_MESSAGE" =~ chore\(release\):[[:space:]]version[[:space:]][0-9]+\.[0-9]+\.[0-9]+$.* ]]; 
then
    npm publish
# bump and publish rc
else
    git config --global user.email "fundamental@sap.com"
    git config --global user.name "fundamental-bot"

    git checkout master
    # update the package verion and commit to the git repository
    npm run std-version -- --prerelease rc --no-verify

    # pushes changes to master
    git push --verbose --follow-tags "https://$GH_TOKEN@github.com/$TRAVIS_REPO_SLUG" "$TRAVIS_BRANCH" > /dev/null 2>&1;

    npm publish --tag prerelease
fi

```

## ci-scripts/publish_release.sh

```
#! /bin/bash
NOCOLOR='\033[0m'
ERROR='\033[31m'

git fetch

# make sure we're on a releasable branch
git_branch=$(git rev-parse --abbrev-ref HEAD)
master=$(echo $git_branch | grep -cE "^master$")
archive=$(echo $git_branch | grep -cE "^archive\-v\d+$")
[[ "$master" = "0" && "$archive" = "0" ]] && echo -e "\n\t${ERROR}Sorry, this branch cannot be released.${NOCOLOR}\n\tReleases can only be published from 'master' and 'archive-v#' branches.\n\n" && exit 0

# make sure the current branch is a release candidate
rcVersion=$(grep '\"version\":' package.json | grep -c "\-rc.")
[ "$rcVersion" = "0" ] && echo -e "\n\t${ERROR}Sorry, this branch is not a release candidate.${NOCOLOR}\n\tIn order to publish a release, the package must be an 'rc' version.\n\n" && exit 0

# make sure the branch is clean
git_status=$(git status --porcelain)
[ -n "$git_status" ] && echo -e "\n\t${ERROR}Sorry, you have uncommitted changes.${NOCOLOR}\n\tIn order to publish a release, your working directory must be clean.\n\n" && exit 0

# make sure the branch is up-to-date
hash_head=$(git rev-parse HEAD)
hash_upstream=$(git rev-parse $git_branch@{upstream})
[ "$hash_head" != "$hash_upstream" ] && echo -e "\n\t${ERROR}Sorry, the branch is out of date.${NOCOLOR}\n\tIn order to publish a release, the branch must match the origin.\n\n" && exit 0

set -o errexit

githubEmail=`git config --get user.email`
githubName=`git config --get user.name`

git config --global user.email "fundamental@sap.com"
git config --global user.name "fundamental-bot"

npm run std-version:release
git push --follow-tags origin

git config --global user.email "$githubEmail"
git config --global user.name "$githubName"

```

## ci-scripts/setup_npm.sh

```
#!/bin/bash

set -o nounset
set -o errexit

echo "//registry.npmjs.org/:username=${NPM_USERNAME}" >> ~/.npmrc
echo "//registry.npmjs.org/:email=${NPM_EMAIL}" >> ~/.npmrc
echo "//registry.npmjs.org/:_password=${NPM_PASSWORD}" > ~/.npmrc
echo "//registry.npmjs.org/:_authToken=${AUTH_TOKEN}" >> ~/.npmrc
```

## package.json

1. to scripts add:
```
"release": "./ci-scripts/publish_release.sh",
"std-version:release": "standard-version -m \"chore(release): version %s\"",
"std-version": "standard-version -m \"chore(release): version %s build ${TRAVIS_BUILD_NUMBER} [ci skip]\"",
```
1. `npm i -D standard-version`

# Usage

### Current Version

The current release is where most changes will occur.  This will include features, fixes, chores and breaking changes.  All merges to `master` will generate a release candidate (rc) version.  Breaking changes need to be handled in a specific way when merging the pull request.  See [Generate a Breaking Change Release](#generate-a-breaking-change-release-on-the-master-branch).  These "rc" versions will accumulate until a major release cycle when the non-rc version will be released.  See [Publishing Releases](#publishing-releases).


## Generate a Breaking Change Release on the `master` Branch

1. Create a branch from `master` locally
1. Make necessary code changes
1. Commit changes and push branch to GitHub
1. Create a pull request
1. Merge pull request and add `BREAKING CHANGE: Version <major-version-number>` in the description of the merge message.

> **NOTE:** The key to the breaking change is `BREAKING CHANGE:` (colon included) in the description (not title) of the merge message.

## Publishing Releases

1. Checkout either the `master` or `archive-v#` branch locally that you wish to release from.
1. Run the following command to start the release process.  This will run standard-version to update the version to a non-"rc" version, push the changes and the new tag and Travis will then kick off a build and publish the package when it's complete.
   ```
   npm run release
   ```

> **NOTE:** Publishing releases can only be done from `master` and `archive-v#` branches that currently have an "rc" version.


## Creating an Archive Branch (Past Version)

> **NOTE:** Only create archive branches once a new breaking change release has been created on `master`.

### Create Branch
1. On GitHub, look up the latest release from the previous major version and make a note of the tag associated with it.
1. Checkout the tag locally
   ```
   git checkout <tag-name>
   ```
1. Create the archive branch
   ```
   git checkout -b archive-v<previous-major-version>        # Example: archive-v3
   ```
1. Make a small change to `README.md` (add blank line, remove extra blank line, etc.)
1. Commit change and make sure to include `[ci skip]` in commit message
1. Push branch
   ```
   git push --set-upstream origin <archive-branch>
   ```

### Protect Branch
1. Go to the repository on GitHub
1. Select **Settings** tab
1. Select **Branches**
1. Under **Branch protection rules**, select the new branch that was pushed (`archive-v#`)
1. Select the appropriate options (use `master` branch as a template) and save the changes


