1. Alert
     - replace `fd-alert___close` with skinned `Button` (must be done in FS first)
1. ComboboxInput
     - rebuild with InputGroup component
1. Datepicker
     - rebuild with InputGroup, Popover (+rebuild logic)
1. Forms
     - rename `FormSet` to `FormGroup`
     - rename `FormRadioItem` to `Radio`
     - rename `FormRadioGroup` so it can be more logically shared between Checkbox and Radio
     - checkbox and radio need to be separated from `FormItem` ---- especially necessary in `ListGroup`
1. InputGroup
     - simplify logic
     - rewrite "actions" section to reuse logic
1. Localization Editor
     - rebuild with `InputGroup` and `Menu.Item` (once FS fixes menu_item issue for class on li not children)
1. Modal
    - remove/simplify `modal-demo-bg` focus trap 
    - spread props
    - space between buttons?
1. MultiInput
    - replace `li` with `Menu.Item` (once FS fixes menu_item issue for class on li not children)
1. Timepicker
    - rewrite with InputGroup
1. Popover implementation library styles solutions (different than fundamental-styles)
    - ComboBox, MultiInput, DatePicker, Timepicker, SearchInput: width of overlay
   - DatePicker: Calendar needs padding inside the Popover body
    - TimePicker: padding for `Time`
   
 
TO DO: 
* shellbar wtf
* update tests


* toggle (should be fixed by updating fs)
* checkboxes + radio buttons broken (should be fixed by updating fs)
* select all in rich table example doesn't work (should be fixed by updating fs)