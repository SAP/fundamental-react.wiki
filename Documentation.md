Fundamental-react uses CSF stories and [`@storybook/addon-docs`](https://github.com/storybookjs/storybook/tree/master/addons/docs) to automatically generate component documentation.

## Description

Each component's description is generated from the [JSDoc](https://jsdoc.app/) comment above the component declaration in the component's file.

`src/Component/Component.js`
```js
/**
 * The **Component** is used for component like things.
 */

const Component = () => ();
```

## Props Table

The property table is generated from the [JSDoc](https://jsdoc.app/) comment above each prop type in the component's file.

`src/Component/Component.js`
```js
Component.propTypes = {
    /** description of prop */
    prop: PropTypes.string
};
```


Creating a new component checklist
