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
| Checkbox      | x       | x      | x         |    x       |              |
|FormRadioGroup |  x      |   x    |  class    |      x    |              |
| InputGroup    |         |        |   class   |           |              |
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



Jenna TO DO:
withStyles - unit tests
fix build index script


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
1. Icon
1. Identifier
1. Image
1. InlineHelp