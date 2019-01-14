# Getting Started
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