## Accessibility Rules

| Rule | Status | Assignee | Notes |
| ---- | ------ | -------- | ----- |
| jsx-a11y/anchor-has-content | SEE NOTES | Dylan | Pagination  |
| jsx-a11y/anchor-is-valid | SEE NOTES | | Pagination, Shellbar |
| jsx-a11y/aria-role | DONE |Jenna | |
| jsx-a11y/click-events-have-key-events | SEE NOTES |  | Calendar, Token, MultiInput, Shellbar, Menu, Popover, SearchInput |
| jsx-a11y/interactive-supports-focus | SEE NOTES |  | Token, MultiInput,  |
| jsx-a11y/no-noninteractive-element-interactions | SEE NOTES | | Calendar, Shellbar |
| jsx-a11y/no-noninteractive-element-to-interactive-role | SEE NOTES |  |Calendar, SearchInput |
| jsx-a11y/no-onchange | DONE | Jenna ||
| jsx-a11y/no-static-element-interactions | SEE NOTES |  | Icon, Calendar, Shellbar, Menu |
| jsx-a11y/role-supports-aria-props | SEE NOTES | | Pagination |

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

## Components with A11y Issues:
* Calendar (CORUI-6151)
* Icon (CORUI-6152)
* MultiInput (CORUI-6154)
* Pagination (CORUI-6155)
* Shellbar (CORUI-6156)
* Token (CORUI-6153)


## Menu (Think about this more)
* jsx-a11y/click-events-have-key-events
* jsx-a11y/no-static-element-interactions

Fundamentals:
change roles: 
<ul role='menu'>
<li role='none'> 
<a role='menuitem'>

Fundamental-react:
refactor those same changes, add keyboard nav (https://www.w3.org/TR/wai-aria-practices-1.1/#menu)

## Popover (TBD)
* jsx-a11y/click-events-have-key-events

replace div className='fd-popover__control' with button


## SearchInput
* jsx-a11y/click-events-have-key-events
* jsx-a11y/no-noninteractive-element-interactions

Options:
1. Update filteredResult's list to have a nested `<a role="button">` tag with click event inside of `<li role="presentation">`, add key press events


follow: https://www.w3.org/TR/wai-aria-practices-1.1/#combobox

## Tree (TBD)
* jsx-a11y/no-noninteractive-element-to-interactive-role

** For Jeffrey:
Why isn't `<li role='treeitem'>` valid? It is nested under a `<ul role='group'>` https://www.w3.org/TR/wai-aria-1.1/#treegrid
Why isn't `<ul role='tree'>` valid? https://www.w3.org/TR/wai-aria-1.1/#tree

 --- override this, adheres to WAI spec 