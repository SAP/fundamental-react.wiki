## Setting Up a New Repository

### Convert develop to master branch
1. Delete `master` branch
1. Rename `develop` branch to `master`
1. setup branch protections for `master` and `gh-pages`

#### Branch Protection Rules
1. Require pull request reviews before merging
1. Require status checks to pass - Travis CI & CLA
1. Restrict who can push to matching branches (add team here)

### Environmental Variables
In https://travis-ci.org/SAP/your-repo/settings, add:
* GH_TOKEN (from fundamental-bot - https://github.com/settings/tokens) 
* AUTH_TOKEN (from npmjs.com)
* NPM_EMAIL
* NPM_PASSWORD
* NPM_USERNAME

> **NOTE:** Remember to escape special characters.

### System/Automated User Setup
* Log into `fundamental-bot` and sign CLA for the repo you will be pushing to.
* Add `fundamental-bot` to your team.

### Repository Settings
> **IMPORTANT:** Add `fundamental-bot` as an admin.

#### Settings

## Code Changes

### [.travis.yml](https://github.com/SAP/fundamental-react/blob/master/.travis.yml)
> **NOTE:** Change the first job/stage to whatever the repo specifically needs in way of linting and testing.

### [scripts/publish_release.sh](https://github.com/SAP/fundamental-react/blob/master/scripts/publish_release.sh)

### [ci-scripts/setup_npm.sh](https://github.com/SAP/fundamental-react/blob/master/ci-scripts/setup_npm.sh)

### [ci-scripts/publish.sh](https://github.com/SAP/fundamental-react/blob/master/ci-scripts/publish.sh)

### [ci-scripts/create-release.js](https://github.com/SAP/fundamental-react/blob/master/ci-scripts/create-release.js)

### [ci-scripts/release-notes.js](https://github.com/SAP/fundamental-react/blob/master/ci-scripts/release-notes.js)

### [package.json](https://github.com/SAP/fundamental-react/blob/master/package.json)

1. Add:
   ```
   "bin": {
       "create-release": "ci-scripts/create-release.js"
   },
   ```
1. Add to `"scripts"`:
   ```
   "release": "./ci-scripts/publish_release.sh",
   "release:create": "./ci-scripts/create-release.js",
   "std-version": "standard-version -m \"chore(release): version %s build ${TRAVIS_BUILD_NUMBER} [ci skip]\"",
   ```

## Install Dependencies
```
npm i -D standard-version github-api yargs
```

## Usage

### Current Version

The current release (`master` branch) is where most changes will occur.  This will include features, fixes, chores and breaking changes.  All merges to `master` will generate a release candidate (rc) version.  These "rc" versions will accumulate until a release is published.  See [Publishing Releases](#publishing-releases).  Breaking changes need to be handled in a specific way when merging the pull request.  See [Generate a Breaking Change Release](#generate-a-breaking-change-release-on-the-master-branch).


### Generate a Breaking Change Release on the `master` Branch

1. Create a branch from `master` locally
1. Make necessary code changes
1. Commit changes and push branch to GitHub
1. Create a pull request
1. Merge pull request and add `BREAKING CHANGE: Version <major-version-number>` in the description of the merge message.

> **NOTE:** The key to the breaking change is `BREAKING CHANGE:` (colon included) in the description (not title) of the merge message.  The title will still contain the appropriate `fix:` or `feat:` prefix.

### Publishing Releases

1. Checkout either the `master` or `archive-v#` branch locally that you wish to release from.
1. Run the following command to start the release process: 
   ```
   npm run release
   ```

This will kick off Travis to run standard-version, updating the version to a non-"rc" version, push the changes and the new tag and publish the package to npm and github pages when it's complete.

> **NOTE:** Publishing releases can only be done from `master` and `archive-v#` branches that currently have an "rc" version.


### Creating an Archive Branch (Past Version)

> **NOTE:** Only create archive branches once a new breaking change release has been created on `master`.

#### Create Branch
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

#### Protect Branch
1. Go to the repository on GitHub
1. Select **Settings** tab
1. Select **Branches**
1. Under **Branch protection rules**, select the new branch that was pushed (`archive-v#`)
1. Select the appropriate options (use `master` branch as a template) and save the changes