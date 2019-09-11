1. Alert
     - create `Link` component
     - replace `fd-alert___close` with skinned `Button` (must be done in FS first)
1. ComboboxInput
     - rebuild with InputGroup component
     - add `onClick` event to Button to trigger Popover
1. Datepicker
     - rebuild with InputGroup, Popover (+rebuild logic)
1. Forms
     - rename `FormSet` to `FormGroup`
     - rename `FormRadioItem` to `Radio`
     - rename `FormRadioGroup` so it can be more logically shared between Checkbox and Radio
     - checkbox: add `indeterminate` logic and class
     - checkbox and radio need to be separated from `FormItem` ---- especially necessary in `ListGroup`
     - update docs page to have logic for radio button/checkbox example checking (using state)
1. InputGroup
     - simplify logic
     - rewrite "actions" section to reuse logic
     - wire up documentation examples
1. Localization Editor
     - rebuild with `InputGroup` and `Menu.Item` (once FS fixes menu_item issue for class on li not children)
     - overflow issues will be fixed once fd-input has width: auto;
1. Modal
    - remove/simplify `modal-demo-bg` focus trap 
    - spread props
    - space between buttons?
1. MultiInput
    - implement shortid
    - replace `li` with `Menu.Item` (once FS fixes menu_item issue for class on li not children)


TO DO: multi input tag logic
