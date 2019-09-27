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
| FormGroup      | x       | x      | x          | x         | x            |
| FormInput      | x       | x      | x          | x         | x            |
| FormItem       | x       | x      | x          | x         | x            |
| FormLabel      | x       | x      | x          | x         | x            |
| FormLegend     | x       | x      | x          | x         | x            |
| FormMessage    | x       | x      | x          | x         | x            |
| FormSelect     | x       | x      | x          | x         | x            |
| FormSet        | x       | x      | x          | x         | x            |
| FormTextArea   | x       | x      | x          | x         | x            |
| *Icon          | x       | x      | x          | x         | x            |
| Identifier     | x       | x      | x          | x         | x            |
| Image          | x       | x      | x          | x         | x            |
| InlineHelp     | x       | x      | x          | x         | x            |
| LayoutGrid     | x       | x      | x          | x         | x            |
| Link           | x       | x      | x          | x         | x            |
| ListGroup      | x       | x      | x          | x         | x            |
| *LocalizationEditor | x       | x      | x          | x         | x            |
| Modal          | x       | x      | class      | x         |              |
| *Menu          | x       | x      | x          | x         | x            |
| Multiinput     | x       | x      | class      | x         |              |
| Panel          | x       | x      | x          | x         | x            |
| Pagination     | x       | x      | class      | x         |              |
| Popover        | x       | x      | class      | x         |              |
| SearchInput    | x       | x      | class      | x         |              |
| Shellbar       | x       | x      | class      | x         |              |
| SideNav        | x       | x      | class      | x         |              |
| *Tab       | x       | x      | x          | x         | x            |
| TabGroup   | x       | x      | class      | x         |              |
| Table      | x       | x      | x          | x         | x            |
| Tile       | x       | x      | x          | x         | x            |
| Time       | x       | x      | class      | x         |              |
| TimePicker | x       | x      | class      | x         |              |
| Toggle     | x       | x      | class      | x         |              |
| Token      | x       | x      | x          | x         | x            |
| TreeView   | x       | x      | class      | x         |              |



Jenna TO DO:
1. ~withStyles - unit tests~
1. ~fix build index script~
1. ~find alternative check for disableCSS~
1. docs site
    * markdown for code samples not working
1. wtf Calendar numbers
1. update all tests that use .state()
1. audit subcomponents: 

*  Menu
*  Panel
*  SideNav
*  Tabs
*  Tile
* Time
* TimePicker
*  TreeView

Steps for functional components:
1. remove css import
1. wrap in withStyles
1. add storybook examples
1. pass props to component - disableStyles, customStyles, useIcons (only if component needs icons - see fundamental-styles old src/ directory)
1. add class name to customStylesTest.css
1. add proptypes for new props
1. wrap with React.forwardRef
1. add test for forwarding refs

** Needs a little bit of love: **
1. Icons
  * Right now using styles -> *subject to change if you want to include icons
2. LocalizationEditor
  * Styles not entirely matching up 
  * Needs to disable CSS for children components  
3. Tab 
  * receiving an onClick error 
  * one test is including wrapper.state so throwing an error
  * storybook example is off 
4. Menu 
  * Styles not coming out correctly in storybook because of subcomponents

