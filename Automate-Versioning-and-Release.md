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

# Use
## Deploying rc's

rc's will be incremented and published to npm upon every merge to master. Title pr's with `feat`, `fix` or `chore`.

## Releasing a minor version
`npm run release` on your local machine
must be run by member of fundamental-react team

## Releasing a major version

