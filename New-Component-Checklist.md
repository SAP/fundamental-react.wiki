Steps for creating a new component: "Component"

1. Create new `Component` directory under `src`
1. In `src/Component` create `Component.js` file
    - component logic should be here
    - import appropriate styles from [`fundamental-styles`](https://github.com/sap/fundamental-styles)- no styles should be created inside of fundamental-react
    - add [JSDoc](https://jsdoc.app/) comment at the top the file describing the component (this will appear on the documentation website)
    - add [JSDoc](https://jsdoc.app/) comments for each `propType` (these will appear on the documentation website)
1. In `src/Component` create `Component.test.js` file
    - add unit tests using Jest and Enzyme
    - See [Testing Guide](https://github.com/SAP/fundamental-react/wiki/Testing)for more information
1. In `src/Component` create `__stories__/Component.stories.js`
    - create a storybook page using [Component Story Format (CSF)](https://storybook.js.org/docs/formats/component-story-format/)
    - See [Documentation](https://github.com/SAP/fundamental-react/wiki/Documentation) for more information
1. Run `npm run lint`
   -  If this command fails, run `npm run lint:fix`, fix other errors manually.
1. Run `npm run size`
    - If this command fails, edit the `.size-limit` file at the root of the repository
1. Run `npm run test:visual:update`
    - This command will take screenshots of your new stories and add them to `visual-regression-testing/__image_snapshots__/`
1. Run `npm run test:snapshot:update`
    - This command will take jest snapshots of your new stories and add them to `src/Component/__stories__/__snapshots__/`