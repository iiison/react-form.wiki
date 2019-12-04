At some point, you may want to add a new input field. You can create a new component either from scratch(for some reason) or you can compose existing fields to create complex form fields. You need to make sure of a few things if you are creating custom fields:

- Make sure you call `addField` function provided by Form though `context`. So that the Form can track the field values and validate it. You can call `addField` before or after rendering depending on your requirements.
- Make sure you call `setFieldValue` in the Form context on value change. This will basically update field value in Form state.
- Please call `validateForm` function in the context to validate the field. Please note that all field values will be validated on form submission.

Please refer to the [Form API details](https://github.com/iiison/react-form#api) for more details on these functions.

Here is a simple example of a custom component:

```jsx

```