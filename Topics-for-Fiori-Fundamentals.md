## **Track any future changes here: https://github.com/SAP/fundamental/issues/1338**


***
*** 
*** 
*** 

| Topic | Status | Notes |
|-------|--------|-------|
| Fixed height calendars | _Pending_ | See https://github.com/SAP/fundamental-react/pull/396 |
| Making tabs buttons (instead of anchors) | _Pending_ | See [WAI Spec for Tabs](https://www.w3.org/TR/wai-aria-practices-1.1/examples/tabs/tabs-2/tabs.html#rps_label) |
| Using SVG icons instead of icon font | _Pending_ | See https://css-tricks.com/icon-fonts-vs-svg/ and https://github.com/jonathantneal/svg4everybody |
| Use of "Tile as a Button" | _Pending_ | See https://sap.github.io/fundamental/components/tile.html#tile-as-a-button. If it's a button, then it should be a button styled as a tile, not a `<div>` with a `role="button"`. |
| Token component with role='button' | _Pending_ | Should be `<button>` instead of `span role='button>` |
| Popover component | _Pending_ | replace `<div className='fd-popover__control'>` with `<button>` |
| Menu component | _Pending_ | `<ul>` add `role='menu`, `<li>` add `role='presentation`, `<a>` add `role='menuitem` and `tabIndex='-1'` |
| Calendar component | _Pending_ | months and years lists: `<span>` tag to become a `<button>`. Table cells should have `role='cell`' instead of `role='gridcell'` because they are clickable |
| Icon component | _Pending_ | per "Icons can be used adaptively if desired, but at this point they are used more as visual elements within other components", we need to be able to render both a` <span>` and `<button>` |
| Shellbar Component | _Pending_ | Logo & LogoSAP: `<a>` tag to become a `<button>`, nav-back: `<span>` becomes `<button>`, productSwitcherList: `<a>` tag to become a `<button>` |
| Pagination component | _Pending_ | `<a>` tags should be `<button>` |
| SearchInput component | _Pending_ | should be combobox component |
| MultiInput component | _Pending_ | `<span role='button'>` should be `<button>` element |
| Form element construction | _Pending_ | See [Gist](https://gist.github.com/ChristianKienle/619782c76b0f3165da770aa93018c79b#form-items-require-special-class-depending-on-the-type-of-input-elements) for details |
| What's the difference between `FormSet` and `FormGroup`? | _Pending_ | |
| Buttons with just icons need `aria-label` | _Pending_ | |
| Color contrast issues | [#1297](https://github.com/SAP/fundamental/issues/1297) | Links and Medium Buttons do not meet color contrast standards |
| Popover styling | [#1286](https://github.com/SAP/fundamental/issues/1286) | Styling changes needed for using popper.js. Box shadows should be reworked so components can "flip". The markup for a "popper" overlay is also different. |
| Use of sass to build full class names | _Pending_ | Should the `*.scss` files leverage sass's ability to concatenate strings to build full class names or should each block have the full class name? See the [SASS Syntax](https://github.com/SAP/fundamental-react/wiki/Topics-for-Fiori-Fundamentals#sass-syntax) example below. |

## Examples

### SASS Syntax

#### Option 1
```css
.frDocs-Nav {
    color: black;

    &__item {
        color: white;

        &--active {
            color: yellow;
        }
    }
}
```
#### Option 2
```css
.frDocs-Nav {
    color: black;
}

.frDocs-Nav__item {
    color: white;
}

.frDocs-Nav__item--active {
    color: yellow;
}
```