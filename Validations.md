The Form provides a few basic validation rules by default. You can add custom rules to validate your fields. Please refer to the custom validation rules wiki for more details. Here is how to add validation rules to a field:

```jsx
<Input validate='email|required|maxLength-50' />
```

Note that you can add only Form provided rules this way. And all rules are pipe(|) operated separated.

Here is the list of rules provided by Form:

- __email__: this is to validate the email.
- __required__: this is to make sure that the user enters some value to the field.
- __numeric__: only numeric values.
- __alphaNumeric__: no special characters.
- __alphabetic__: only alphabets.
- __maxLength__: validate the input value maximum length. Here is an example:

```jsx
<Input validate='required|maxLength-50' />
```
- __minLength__: validate the input value minimum length. Here is an example:

```jsx
<Input validate='required|minLength-5' />
```

Please create an issue(or a PR) if you want to add more rules.