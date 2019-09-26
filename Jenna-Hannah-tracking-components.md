| Component     | disable | custom | forwardRef | storybook | update tests |
|---------------|---------|--------|------------|-----------|--------------|
| Component      | disable | custom | forwardRef | storybook | update tests |
|----------------|---------|--------|------------|-----------|--------------|
| ActionBar      | x       | x      | x          | x         | x            |
| Alert          | x       | x      | class      | x         |              |
| Badge          | x       | x      | x          | x         | x            |
| Counter        | x       | x      | x          | x         | x            |
| Label          | x       | x      | x          | x         | x            |
| Status         | x       | x      | x          | x         | x            |
| Breadcrumb     | x       | x      | x          | x         | x            |
| Button         | x       | x      | x          | x         | x            |
| ButtonGroup    | x       | x      | x          | x         | x            |
| Calendar       | x       | x      | class      | x         |              |
| ComboboxInput  | x       | x      | x          | x         | x            |
| DatePicker     | x       | x      | class      | x         |              |
| Dropdown       | x       | x      | x          | x         | x            |
| Checkbox       | x       | x      | x          | x         |              |
| FormRadioGroup | x       | x      | class      | x         |              |
| InputGroup     | x       | x      | class      | x         |              |
| FormFieldset   | x       | x      | x          | x         | x            |
| FormInput      | x       | x      | x          | x         | x            |
| FormItem       | x       | x      | x          | x         | x            |
| FormLabel      | x       | x      | x          | x         | x            |
| FormLegend     | x       | x      | x          | x         | x            |
| FormMessage    | x       | x      | x          | x         | x            |
| FormSelect     | x       | x      | x          | x         | x            |
| FormSet        | x       | x      | x          | x         | x            |
| FormTextArea   | x       | x      | x          | x         | x            |
| Icon           | x       | x      | x          | x         | x            |
| Identifier     | x       | x      | x          | x         | x            |
| Image          | x       | x      | x          | x         | x            |
| InlineHelp     | x       | x      | x          | x         | x            |
| Modal          | x       | x      | class      | x         |              |
| Multiinput     | x       | x      | class      | x         |              |
| Pagination     | x       | x      | class      | x         |              |
| Popover        | x       | x      | class      | x         |              |
| SearchInput    | x       | x      | class      | x         |              |
| Shellbar       | x       | x      | class      | x         |              |
| SideNav        | x       | x      | class      | x         |              |
|               |         |        |           |           |              |
|               |         |        |           |           |              |
|               |         |        |           |           |              |



Jenna TO DO:
1. ~withStyles - unit tests~
1. ~fix build index script~
1. ~find alternative check for disableCSS~
1. docs site
1. wtf Calendar numbers

Steps for functional components:
1. remove css import
1. wrap in withStyles
1. add storybook examples
1. pass props to component - disableStyles, customStyles, useIcons (only if component needs icons - see fundamental-styles old src/ directory)
1. add class name to customStylesTest.css
1. add proptypes for new props
1. wrap with React.forwardRef
1. add test for forwarding refs

Hannah
1. FormFielset
1. FormInput
1. FormItem
1. FormLabel
1. FormLegend
1. FormMessage
1. FormSelect
1. FormSet
1. FormTextArea
1. Icon (currently using stylesheet instead of useIcons *subject to change)
1. Identifier
1. Image

Jenna
1. Modal
1. MultiInput
1. Pagination
1. Popover
1. SearchInput
1. Shellbar 💀 
1. SideNav
1. TabGroup
1. Tile
1. Time
1. TimePicker
1. Toggle
1. TreeView


Unassigned (open)
1. InlineHelp
1. LayoutGrid
1. Link
1. ListGroup
1. LocalizationEditor
1. Menu
1. Panel
1. Table
1. Tab
1. Token