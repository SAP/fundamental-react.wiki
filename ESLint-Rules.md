## Accessibility Rules

| Rule | Status | Assignee | Notes |
| ---- | ------ | -------- | ----- |
| jsx-a11y/anchor-has-content | Dev | Dylan | 2 problems. Refactor Pagination component (convert anchors to buttons). |
| jsx-a11y/anchor-is-valid | Dev | Jenna | 17 problems. Mainly playground examples that use `href="#"` on anchors. |
| jsx-a11y/aria-role | PR | Jenna | 1 problem. Conditional role on `<span>`. |
| jsx-a11y/click-events-have-key-events | Dev | Jenna | 11 problems. Need to refactor and remove onClick from non-interactive elements (`<span>`, `<li>`). |
| jsx-a11y/interactive-supports-focus | Dev | Jenna | 2 problems. Need to refactor `role="button"` and `onClick` off `<span>` elements. |
| jsx-a11y/no-noninteractive-element-interactions | Dev | Jenna | 4 problems. Need to refactor and remove onClick from non-interactive `<li>` elements. |
| jsx-a11y/no-noninteractive-element-to-interactive-role | Dev | Jenna | 4 problems. Need to fix roles and/or elements. |
| jsx-a11y/no-onchange | PR | Jenna | 3 problems. Check on use of `onChange` on `<select>` elements. |
| jsx-a11y/no-static-element-interactions | PR | Jenna | 5 problems. Elements either need roles or onClick needs to be refactored to different elements. |
| jsx-a11y/role-supports-aria-props | | | 1 problem. Fix role on anchor or refactor. |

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