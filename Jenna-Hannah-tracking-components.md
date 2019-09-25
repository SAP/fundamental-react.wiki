| Component     | disable | custom | forwardRef | storybook | update tests |
|---------------|---------|--------|------------|-----------|--------------|
| ActionBar     | x       | x      |  x         | x         |       x      |
| Alert         | x       | x      |    class   | x         |              |
| Badge         | x       | x      |    x       | x         |       x      |
| Counter       | x       | x      |    x       | x         |       x      |
| Label         | x       | x      |    x       | x         |       x      |
| Status        | x       | x      |    x       | x         |       x      |
| Breadcrumb    | x       | x      |    x       | x         |       x      |
| Button        | x       | x      |x           | x         | x            |
| ButtonGroup   | x       | x      |     x       | x        |     x        |
| Calendar      | x       | x      |    class   | x         |              |
| ComboboxInput | x       | x      |      x     | x         |        x     |
| DatePicker    | x       | x      |    class   | x         |              |
| Dropdown      | x       | x      | x          | x         | x            |
| Checkbox      |         |        |           |           |              |
|FormRadioGrou  |         |        |           |           |              |
|               |         |        |           |           |              |
|               |         |        |           |           |              |
|               |         |        |           |           |              |
|               |         |        |           |           |              |
|               |         |        |           |           |              |
|               |         |        |           |           |              |
|               |         |        |           |           |              |
|               |         |        |           |           |              |
|               |         |        |           |           |              |
|               |         |        |           |           |              |
|               |         |        |           |           |              |
|               |         |        |           |           |              |
|               |         |        |           |           |              |
|               |         |        |           |           |              |
|               |         |        |           |           |              |
|               |         |        |           |           |              |
|               |         |        |           |           |              |



TO DO:
withStyles - unit tests
fix build index script


Steps for functional components:
wrap in withStyles
add storybook examples
pass props to component - disableStyles, customStyles, useIcons (only if component needs icons - see fundamental-styles old src/ directory)
add proptypes for new props
wrap with React.forwardRef
add test for forwarding refs

Hannah
FormFielset
FormInput
FormItem
FormLabel
FormLegend
FormMessage
FormSelect
FormSet
FormTextArea
Icon
Identifier
Image