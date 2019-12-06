This page explains how the default radio and checkbox works and how to implement it. Please import `Option` in order to make radio and checkboxes in the Form. Here is how to use the Option field:

```js
import React, { Component } from 'react'
import Form, { Option } from 'react-state-form'

export default class ExampleForm extends Component {
  handleEmailChange = (event, field, setField) => {
    console.log('Email was changed!')
  }

  render() {
    const fieldDetails = {
      fruits : {
        id       : 'fruits',
        type     : 'radio',
        label    : 'select fruits',
        validate : 'required',
        events   : {
          onChange({ formData, setFieldValue }) {
            // Change `email` field value on change of fruits field.
            setFieldValue({
              value : 'abc@def.com',
              field : formData.fields.email
            })
          }
        },
        displayName : 'fruits',
        options     : [
          {
            id          : 'apple',
            value       : 'apple',
            displayName : 'Fruit Apple'
          },
          {
            id          : 'orange',
            value       : 'orange',
            displayName : 'Fruit orange'
          },
          {
            id          : 'pineapple',
            value       : 'pineapple',
            displayName : 'Fruit Pineapple'
          }
        ]
      }
    }

    const formProps = {
      defaultClasses : {
        contClass  : 'testing',
        inputClass : 'input-test another',
        errorClass : 'error-test',
        label      : 'label-test'
      }
    }

    return (
      <div>
        <Form {...props}>
          <Input {...fieldDetails.fruits} />
        </Form>
      </div>
    )
  }
}
```

# Props Details:

  ### id[String]:
  `id` is a required field. This property helps the Form to keep track of the individual field.

  ### name[String]:
  `name` is an optional field. This is used to add the `name` attribute to the Input.

  ### type[String]:
  `type` is a required field. The component renders either a checkbox or radio button on the basis of this value. `type` can have one of these values:
  - checkbox
  - radio

  ### options[Array]:
  `options` is a required field. It is an array of objects. This is used to render all available options for the field. Here is the shape of the object:
  ```js
    {
      id          : 'apple',      // id of the option
      value       : 'apple',      // value to set if the option is  selected
      displayName : 'Fruit Apple' // name to display in error messages.
    }
  ```

  Please check out the example for more details.

  ### value[Array or String]:
  `value` is a required field. It must be an array, if `type` is "checkbox" and a string, if `type` is "radio".

  Please note that value(s) must be one of the `id` property of the `options` prop.

  ### label[String]:
  `label` is an optional field. Option adds a label tag before the field. Note that `label` won't be created if the label prop is not passed.

  ### validate[String]:
  `validate` is an optional field. Pass pipe(|) operator separated validation rule names in case of multiple rules. Note that `validate` expects only the Form provided rules(please refer to validation wiki for more details). Please pass the custom rules through the `customRules` prop. Here is an example of `validate` prop:

  ```jsx
  <Option {...otherProps} validate='required' />
  ```

  ### shouldValidateField[Boolean]:
  `shouldValidateField` is an optional field and set to `true` by default. The field will not be validated if the property value is set to `false`.

  ### shouldUseDefaultClasses[Boolean]:
  `shouldUseDefaultClasses` is an optional field and is set to `true` by default. Option will add Form level default classes if it's set to `true`.

  ### classes[Object]:
  `classes` is an optional field. This is used to add additional classes other than Form default classes. This is the shape of the `classes` object:
  ```js
  {
    contClass           : '', // field container class(inspect Input HTML for more details)
    labelClass          : '', // classes for label
    fieldClass          : '', // this will be added to the actual field
    errorClass          : '', // class for error text
    optionClass         : '', // this will be added to each option
    selectedOptionClass : ''  // class added to the selected option(some tick or different color)
  }
  ```
  ### events(Object):
  `events` is an optional field. Please pass all events(onChange, onFocus, etc.) through this object. Please refer to the example above for more details.

  ### customRules[Object]:
  `customRules` is an optional field. This is used to pass additional validation rules. Check out the example above and [custom validation wiki](https://github.com/iiison/react-form/wiki/Validations#how-to-add-custom-validation-rules) for more details.