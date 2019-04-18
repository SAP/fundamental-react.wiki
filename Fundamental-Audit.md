MOVED TO https://github.com/SAP/fundamental-react/wiki/Fundamental-Audit

## Epic Global Swim-lanes
| Global Topic                    | Status | Blocking  | Links & Notes |
| ------------------------------- | ------ | --------- | ------------- |
| Tests are broken out to widgets | 🔴     | Snapshot / Unit Tests | Currently grouped together |
| Puppeteer is available          | 🔴     | Keyboard Integration  |  |
| CSS build process streamlined   | 🔴     | N/A       | In Fiori-Fundamentals |
| CI Stabilization (Travis)       | 🔴     | N/A       | |
| Which widgets as a Pattern      | 🔴     | N/A       | |
| Focus/State (A11y)              | 🔴     | N/A       | [1323](https://github.com/SAP/fundamental/issues/1323), [1277](https://github.com/SAP/fundamental/issues/1277) |
| Markup (A11y)                   | 🔴     | N/A       | [1319](https://github.com/SAP/fundamental/issues/1319),  [1337](https://github.com/SAP/fundamental/issues/1337) |
| Contrast (A11y)                 | 🔴     | N/A       | [460](https://github.com/SAP/fundamental-react/issues/460) |

## Epic Individual Swim-lanes
| Component | CSS SelfCont & Over | Snapshot Tests | Cbacks | Axe Core Test | Unit Test | A11y | Kybd Int | IE11 | Docs |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| ActionBar          | 🔴 | 🔴 | ✅  | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| Alert              | 🔴 | 🔴 | ✅ | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| Breadcrumb         | 🔴 | 🔴 | ✅ | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| Badge              | 🔴 | 🔴 | ✅ | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| Button             | 🔴 | 🔴 | ✅ | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| Calendar ❗️        | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| ComboBox           | 🔴 | 🔴 | ✅ | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| DatePicker ❗️      | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| Dropdown           | 🔴 | 🔴 | ✅ | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| Forms              | 🔴 | 🔴 | ✅ | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| Icon               | 🔴 | 🔴 | ✅ | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| Identifier         | 🔴 | 🔴 | ✅ | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| Image              | 🔴 | 🔴 | ✅ | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| InlineHelp         | 🔴 | 🔴 | ✅ | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| InputGroup ❗️      | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| ListGroup          | 🔴 | 🔴 | ✅ | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| Loc Editor         | 🔴 | 🔴 | ✅ | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| Menu               | 🔴 | 🔴 | ✅ | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| Modal              | 🔴 | 🔴 | ✅ | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| MultiInput         | 🔴 | 🔴 | ✅ | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| Pagination         | 🔴 | 🔴 | ✅ | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| Panel              | 🔴 | 🔴 | ✅ | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| Popover            | 🔴 | 🔴 | ✅ | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| SearchInput        | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| ShellBar ❗️        | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| SideNav            | 🔴 | 🔴 | ✅ | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| Table              | 🔴 | 🔴 | ✅ | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| Tabs               | 🔴 | 🔴 | ✅ | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| Tile               | 🔴 | 🔴 | ✅ | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| Time ❗️            | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| TimePicker ❗️      | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| Toggle             | 🔴 | 🔴 | ✅ | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| Token              | 🔴 | 🔴 | ✅ | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
| TreeView           | 🔴 | 🔴 | ✅ | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 | 🔴 |
* ❗️ means rework is needed. Blocked, until a date time library is designated and components are refactored.

Note: A11y stands for Accessibility