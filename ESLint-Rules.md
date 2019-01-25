## Accessibility Rules

| Rule | Status | Assignee | Notes |
| ---- | ------ | -------- | ----- |
| jsx-a11y/anchor-has-content | Dev | Dylan | 2 problems. Submit PR to fundamentals to change `<a>` tags to `<buttons>` in Pagination. Refactor Pagination component in `fundamental-react`. |
| jsx-a11y/anchor-is-valid | SEE NOTES | | 17 problems. Mainly playground examples that use `href="#"` on anchors. |
| jsx-a11y/aria-role | DONE | Jenna | 1 problem. Conditional role on `<span>`. |
| jsx-a11y/click-events-have-key-events | SEE NOTES |  | 11 problems. Need to refactor and remove onClick from non-interactive elements (`<span>`, `<li>`). |
| jsx-a11y/interactive-supports-focus | SEE NOTES |  | 2 problems. Need to refactor `role="button"` and `onClick` off `<span>` elements. |
| jsx-a11y/no-noninteractive-element-interactions | SEE NOTES | | 4 problems. Need to refactor and remove onClick from non-interactive `<li>` elements. |
| jsx-a11y/no-noninteractive-element-to-interactive-role | SEE NOTES |  | 4 problems. Need to fix roles and/or elements. |
| jsx-a11y/no-onchange | DONE | Jenna | 3 problems. Check on use of `onChange` on `<select>` elements. |
| jsx-a11y/no-static-element-interactions | PR | Jenna | 5 problems. Elements either need roles or onClick needs to be refactored to different elements. |
| jsx-a11y/role-supports-aria-props | SEE NOTES | | 1 problem. Fix role on anchor or refactor. |

> Status values are `<blank>`, **Dev**, **PR** and **DONE**.

## Basic Rules

| Rule | Status | Assignee | Notes |
| ---- | ------ | -------- | ----- |
| brace-style | DONE | Jenna | |
| compat/compat |DONE | Jenna | |
| eqeqeq | DONE | Jenna | |
| indent | DONE | Jenna | |
| no-console | DONE | Greg | |
| no-empty | DONE | Greg | |
| no-nested-ternary | DONE | Greg | |
| no-shadow | DONE | Greg | |
| no-sparse-arrays | DONE | Greg | |
| no-undefined | DONE | Greg | |
| no-unused-vars | DONE | Greg | |
| radix | DONE | Greg | |
| react/jsx-sort-props | DONE | CJ | |
| react/no-multi-comp | | | Should wait for a relatively clean repo before starting.  This will be a large refactoring effort. **Should discuss with full team.** |
| react/prop-types | DONE | CJ | |
| react/react-in-jsx-scope | DONE | Greg | |
| sort-imports | DONE | Greg | |
| use-isnan | DONE | Greg | |
| valid-jsdoc | DONE | Greg | |
| valid-typeof | DONE | Greg | |

> Status values are `<blank>`, **Dev**, **PR** and **DONE**.

# Components with A11y Issues

## Calendar
* jsx-a11y/click-events-have-key-events
* jsx-a11y/no-noninteractive-element-interactions
* jsx-a11y/no-noninteractive-element-to-interactive-role

Solution:
1. `<a>` tag to become a `<button>`. If it becomes a `<button>` we will no longer need to add key press events. 

*** ASK JEFFREY
* Why can't day cells have `role='gridcell'`, warning removed when changing to `role='cell'`: jsx-a11y/no-noninteractive-element-to-interactive-role

Gridcell is for a parent of role=‘grid’ where cell is for a parent of role=‘table. Row is shared between the two it looks like. Gridcell’s are focusable elements where cells are not. Think of it this way, excel like controls have grid cells. 

solution: `role='cell'`


## Icon
* jsx-a11y/click-events-have-key-events
* jsx-a11y/no-static-element-interactions

options:
1. add `role='button', `tabIndex=0`, add key press events
1. change `<span>` to `<button>`

Check if all icons are actionable. If not, we might need to render both spans and buttons.


## Menu (fundamentals-react only)
* jsx-a11y/click-events-have-key-events

Solution:
1. add key press handlers

## MultiInput
* jsx-a11y/click-events-have-key-events
* jsx-a11y/interactive-supports-focus

### issue for fundamental: 

Refactor Token `<span role='button'>` to be `<button>` element:
```
<div class="fd-multi-input-tags">
    <span class="fd-token" role="button">Apple</span>
    <span class="fd-token" role="button">Berry</span>
    <span class="fd-token" role="button">Banana</span>
</div>
```
**** solved by to Token story

### issue for fundamental-react: 
Refactor MultiInput createTags() function to use Token component instead of custom copy of Token

## Popover (TBD)
* jsx-a11y/click-events-have-key-events

Add keypress events to Popover `<div>`

## Pagination
* jsx-a11y/role-supports-aria-props

Solution:
1. Pagination needs to be changed to `<button>`

## SearchInput
* jsx-a11y/click-events-have-key-events
* jsx-a11y/no-noninteractive-element-interactions

Options:
1. Update filteredResult's list to have a nested `<a role="button">` tag with click event inside of `<li role="presentation">`, add key press events


## Shellbar
* jsx-a11y/click-events-have-key-events
* jsx-a11y/no-noninteractive-element-interactions
* jsx-a11y/no-static-element-interactions
* jsx-a11y/anchor-is-valid
* jsx-a11y/no-static-element-interactions

Solution (Logo & LogoSAP):
1. `<a>` tag to become a `<button>`

Solution (nav-back):
1. `<span>` becomes `<button>`

Solution (productSwitcherList):
1. `<a>` tag to become a `<button>`


## Token 
* jsx-a11y/click-events-have-key-events
* jsx-a11y/interactive-supports-focus

Refactor Token `<span>` with role='button' to be `<button>` element:
`<span class="fd-token" role="button">Bibendum</span>`

## Tree (TBD)
* jsx-a11y/no-noninteractive-element-to-interactive-role

** For Jeffrey:
Why isn't `<li role='treeitem'>` valid? It is nested under a `<ul role='group'>` https://www.w3.org/TR/wai-aria-1.1/#treegrid
Why isn't `<ul role='tree'>` valid? https://www.w3.org/TR/wai-aria-1.1/#tree