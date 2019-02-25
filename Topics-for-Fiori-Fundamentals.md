| Topic | Status | Notes |
|-------|--------|-------|
| Fixed height calendars | _Pending_ | See https://github.com/SAP/fundamental-react/pull/396 |
| Making tabs buttons (instead of anchors) | _Pending_ | See [WAI Spec for Tabs](https://www.w3.org/TR/wai-aria-practices-1.1/examples/tabs/tabs-2/tabs.html#rps_label) |
| Using SVG icons instead of icon font | _Pending_ | See https://css-tricks.com/icon-fonts-vs-svg/ and https://github.com/jonathantneal/svg4everybody |
| Use of "Tile as a Button" | _Pending_ | See https://sap.github.io/fundamental/components/tile.html#tile-as-a-button. If it's a button, then it should be a button styled as a tile, not a `<div>` with a `role="button"`. |
| Token component with role='button' | _Pending_ | Should be `<button>` instead of `span role='button>` |
| Popover component | _Pending_ | replace `<div className='fd-popover__control'>` with `<button>` |
| Menu component | _Pending_ | `<ul>` add `role='menu`, `<li>` add `role='presentation`, `<a>` add `role='menuitem` and `tabIndex='-1'` |
| Calendar component | _Pending_ | months and years lists: `<span>` tag to become a `<button>`.
Table cells should have `role='cell`' instead of `role='gridcell'` because they are clickable |