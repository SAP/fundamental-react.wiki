## Basic Rules

| Rule | Status | Assignee | Notes |
| ---- | ------ | -------- | ----- |
| brace-style | DONE | Jenna | |
| compat/compat |DONE | Jenna | |
| eqeqeq | DONE | Jenna | |
| indent | PR | Jenna | Should wait for a relatively clean repo before starting. |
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
| sort-imports | Dev | Jeffrey | |
| use-isnan | DONE | Greg | |
| valid-jsdoc | PR | Greg | **Should discuss with full team.** |
| valid-typeof | DONE | Greg | |

> Status values are `<blank>`, **Dev**, **PR** and **DONE**.

## Accessibility Rules

| Rule | Status | Assignee | Notes |
| ---- | ------ | -------- | ----- |
| jsx-a11y/anchor-has-content | | | 2 problems. Refactor Pagination component (convert anchors to buttons). |
| jsx-a11y/anchor-is-valid | | | 17 problems. Mainly playground examples that use `href="#"` on anchors. |
| jsx-a11y/aria-role | | | 1 problem. Conditional role on `<span>`. |
| jsx-a11y/click-events-have-key-events | | | 11 problems. Need to refactor and remove onClick from non-interactive elements (`<span>`, `<li>`). |
| jsx-a11y/interactive-supports-focus | | | 2 problems. Need to refactor `role="button"` and `onClick` off `<span>` elements. |
| jsx-a11y/no-noninteractive-element-interactions | | | 4 problems. Need to refactor and remove onClick from non-interactive `<li>` elements. |
| jsx-a11y/no-noninteractive-element-to-interactive-role | | | 4 problems. Need to fix roles and/or elements. |
| jsx-a11y/no-onchange | | | 3 problems. Check on use of `onChange` on `<select>` elements. |
| jsx-a11y/no-static-element-interactions | | | 5 problems. Elements either need roles or onClick needs to be refactored to different elements. |
| jsx-a11y/role-supports-aria-props | | | 1 problem. Fix role on anchor or refactor. |

> Status values are `<blank>`, **Dev**, **PR** and **DONE**.