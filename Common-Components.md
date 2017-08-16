# Common Components
Reusable UI component docs

## Forms
These render the popovers on the right-hand side and handle error classes appropriately if validations exist. They are meant to be used with the 'redux-form' `Field` component.
- Go to `components/common/form` to find them`

### FieldGroup
- `FieldGroup` - Takes in props and loads either a textarea or a text field
  - props:
    - **label:** Field label
    - **helpText:** text shown below label
    - **name:** unique name for field
    - **type:** "textarea" or "text"
    - **placeholder:** text inside field

### Dropdown
- `Dropdown` - Takes in props and loads a dropdown
  - props:
    - **label:** Field label
    - **helpText:** text shown below label
    - **name:** unique name for field
    - **options:** `Array` of objects with keys 'value' and 'label. 
      - ex: `[{ value: 'singleselect', label: 'Single Select' }, { value: 'multiselect', label: 'Multi Select' }]`.
      - No need to have 'select' be one of your options. That is handled in the component.
      - 'value' matches the enum in the data model
    - **placeholder:** text inside field

### Use
ex. 
`<Field component={FieldGroup} name='title', label='Title', helpText='For internal use' placeholder: 'Title', type='text' />`