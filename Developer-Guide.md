## Getting Started

1. Fork the repository

1. Clone the forked repository to your local machine
   ```
   git clone https://github.com/{your_username}/fundamental-react.git
   ```

1. Navigate to the directory
   ```
   cd fundamental-react
   ```

1. Install dependencies
   ```
   npm install
   ```

1. To run storybook:
    ```
    npm start
    ```

## Testing
See [Testing wiki page](https://github.com/SAP/fundamental-react/wiki/Testing) for more details on adding to these tests.

1. Unit tests
     ```
     npm run test
     ```
   > Note: If your changes have affected any snapshots, run `npm run test -- -u`
1. coverage
    ```
    npm run test:coverage
    ```

1. visual regression testing (based off storybook stories)
    ```
    npm run test:visual
    ```
    > Note: If your changes have affected visual regression images or if you have added new stories, run `npm run test:visual:update`

1. snapshot testing (based off storybook stories)
    ```
    npm run test:snapshot
    ```
    > Note: If you have made changes to any or if you have added new stories, run `npm run test:snapshot:update`

## Linting

Linting is achieved using [ESLint](https://eslint.org/) and [StyleLint](https://stylelint.io/). 
```
npm run lint
```
This command can be run manually at any time and will be run as part of a pre-commit hook.

## Documentation

Documentation is created dynamically using [`@storybook/addon-docs`](https://github.com/storybookjs/storybook/tree/master/addons/docs).

See [Documentation wiki page](https://github.com/SAP/fundamental-react/wiki/Documentation) for more details on adding to the documentation.

## Pull Requests

When authoring a change, create a pull request with the title beginning with one of the prefixes listed below:
### 0.x.x
- `feat:` new features in the distribution package code
  - will increment the **PATCH** version number (`[MAJOR].[MINOR].[PATCH]`)
  - will show up in the **Features** section in the release notes
- `fix:` bug fixes in the distribution package code
  - will increment the **PATCH** version number (`[MAJOR].[MINOR].[PATCH]`)
  - will show up in the **Bug Fixes** section in the release notes
- `docs:` any changes to the documentation pages/content (fixes or features)
  - will increment the **PATCH** version number (`[MAJOR].[MINOR].[PATCH]`)
  - will show up in the **Documentation** section in the release notes
- `chore:` infrastructure/internal changes that don’t affect the distribution package code or the documentation pages/content
  - will increment the **PATCH** version number (`[MAJOR].[MINOR].[PATCH]`)
  - will _NOT_ show up in the release notes


**`BREAKING CHANGE:`**
 any change that meets the breaking criteria outlined in the `README`
  - will increment the **MINOR** version number (`[MAJOR].[MINOR].[PATCH]`)
  - will show up in the **Breaking Changes** section in the release notes
Use one of the standard pr titles, but in the description include: 
   `BREAKING CHANGE: whatever the breaking change is`



When merging a pull request, make sure the title of the merge commit starts with one of those prefixes.  This is used by [`standard-version`](https://github.com/conventional-changelog/standard-version) to increment the package version and update the `CHANGELOG.md` file and is also used to generate release notes when publishing releases.