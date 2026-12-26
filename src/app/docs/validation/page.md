---
title: Validation
nextjs:
  metadata:
    description: Validate Nestled Forms fields with simple functions, Zod or any Standard Schema validator, cross-field validation, and async checks.
---

Every form needs validation. Nestled Forms provides multiple approaches — from simple functions to schemas (Zod, Valibot, ArkType or any Standard Schema validator) to cross-field validation and async checks. {% .lead %}

---

## Simple validation

The `validate` function receives the field value and returns `true` for valid or a string error message for invalid.

```tsx
FormFieldClass.text('username', {
  label: 'Username',
  required: true,
  validate: (value) => {
    if (value.length < 3) return 'Must be at least 3 characters'
    if (value.length > 20) return 'Must be 20 characters or less'
    if (!/^[a-zA-Z0-9_]+$/.test(value))
      return 'Only letters, numbers, and underscores'
    return true
  },
})
```

---

## Required fields

Set `required: true` to enforce that the field has a value. The default message comes from `strings.requiredError` (see [Localization](/docs/localization)).

```tsx
FormFieldClass.email('email', {
  label: 'Email',
  required: true, // Shows "This field is required" if empty
})
```

`required` works reliably in every configuration, including mixed forms where other fields use schemas. Empty strings (including whitespace-only), `null`, `undefined`, empty arrays and `NaN` (a cleared number input) count as empty. Two edge cases worth knowing:

- `0` counts as a filled value for required number fields
- `false` fails a required checkbox — required checkboxes have must-be-checked semantics

### Custom required message

```tsx
FormFieldClass.email('email', {
  label: 'Email',
  required: true,
  errorMessages: {
    required: 'Please provide your email address',
  },
})
```

The `errorMessages.required` override is honored for every field type and validation configuration.

### Conditional required

```tsx
FormFieldClass.text('companyName', {
  label: 'Company Name',
  requiredWhen: (formValues) => formValues.accountType === 'business',
})
```

---

## Schema validation

Pass a schema to `schema` for type-safe validation with rich error messages. `schema` accepts Zod and any other [Standard Schema](https://standardschema.dev) validator, such as Valibot or ArkType. The examples use Zod 4; install Zod 4.6.6 or later (see [Installation](/docs/installation#peer-dependencies)).

```tsx
import { z } from 'zod'

FormFieldClass.text('email', {
  label: 'Email',
  schema: z.email('Invalid email format').min(5, 'Too short'),
})
```

```tsx
FormFieldClass.number('age', {
  label: 'Age',
  schema: z.number().int().min(18, 'Must be 18+').max(120, 'Invalid age'),
})
```

A field shows the first schema issue for its value. To replace a schema's message, key `errorMessages` on the issue code:

```tsx
FormFieldClass.text('username', {
  label: 'Username',
  required: true,
  schema: z
    .string()
    .min(3)
    .max(20)
    .regex(/^[a-zA-Z0-9_]+$/),
  errorMessages: {
    required: 'Pick a username',
    too_small: 'Usernames are at least 3 characters',
    invalid_format: 'Letters, numbers and underscores only',
  },
})
```

Issue codes come from the validator. Zod and ArkType issues have one; Valibot issues don't, so with Valibot put the message in the schema (`v.minLength(3, 'Too short')`).

{% callout type="warning" title="Zod 3 → Zod 4 issue codes" %}
Zod 4 renamed `invalid_string` to `invalid_format` and `invalid_enum_value` to `invalid_value`. `too_small`, `too_big` and `invalid_type` are unchanged. Nestled Forms passes your key straight through, so check `errorMessages` keys written against Zod 3 when you upgrade.
{% /callout %}

### Valibot and other validators

```tsx
import * as v from 'valibot'

FormFieldClass.text('username', {
  label: 'Username',
  schema: v.pipe(
    v.string(),
    v.minLength(3, 'Username must be at least 3 characters'),
  ),
})
```

Zod 3 schemas still work, including releases older than 3.24 that predate Standard Schema, but only Zod 4 is tested.

---

## Built-in format checks

Two field types check their format without any rules from you (web, `@nestledjs/forms`):

- **Email** (since 0.10.1): the same pattern as Zod 4's `z.email()`. The message is "Please enter a valid email address"; set `errorMessages.invalid_format` to change it.
- **Phone**: the number must be a possible phone number for `defaultCountry` (default `US`), or in international format when `showCountrySelect` is on. The message is "Please enter a valid phone number".

An empty optional field passes; `required` decides whether it may be empty. A field's own `validate` replaces the built-in check, so `validate: () => true` accepts any text. On an email field a field `schema` replaces it too: include `z.email()` in that schema to keep the check.

{% callout title="Form-level schema gap" %}
The built-in checks don't run when `<Form>` has a form-level `schema` and no field declares `required`, `requiredWhen`, `schema`, `validate` or `validateWithForm`: the form then validates with that schema alone. In that setup, put `z.email()` in the form schema.
{% /callout %}

---

## Form-level schema

Pass `schema` to `<Form>` (or `NativeForm`) to validate the whole value object — useful for rules that span fields, or when the schema already exists elsewhere. Field rules still run alongside it, and a field-level error wins when both report the same key.

```tsx
const signup = z
  .object({
    email: z.email(),
    password: z.string().min(12),
    confirmPassword: z.string(),
  })
  .refine((v) => v.password === v.confirmPassword, {
    error: 'Passwords must match',
    path: ['confirmPassword'],
  })

;<Form id="signup" schema={signup} fields={fields} submit={createAccount} />
```

Each field shows the first issue the schema reports for its path. When the form has no field-level rules, `submit` receives the schema's output (trimmed, coerced or defaulted values included).

An issue with no path — a whole-object `.refine()` without `path` — blocks the submit but belongs to no field. Give the refinement a `path`, as above, or read it from `formState.errors[FORM_ERROR_KEY]` (`FORM_ERROR_KEY` is exported). An issue on an array itself is reported at `items.root`, next to the errors of its items.

If you call `useForm` yourself, the same resolver is exported: `useForm({ resolver: standardSchemaResolver(signup) })`, or `buildFieldsResolver({ schema: signup, fields })` to include field rules.

### Nested keys

Dotted keys such as `address.city` validate and submit as nested values (`{ address: { city: '…' } }`). In a form-level schema, nest the object the same way.

---

## Cross-field validation

Use `validateWithForm` when a field's validity depends on other fields in the form.

```tsx
FormFieldClass.password('confirmPassword', {
  label: 'Confirm Password',
  required: true,
  validateWithForm: (value, formValues) => {
    if (value !== formValues.password) {
      return 'Passwords do not match'
    }
    return true
  },
  validationDependencies: ['password'],
})
```

### validationDependencies

`validationDependencies` lists the fields a `validateWithForm` rule reads.

```tsx
FormFieldClass.datePicker('endDate', {
  label: 'End Date',
  validateWithForm: (value, formValues) => {
    if (
      formValues.startDate &&
      new Date(value) <= new Date(formValues.startDate)
    ) {
      return 'End date must be after start date'
    }
    return true
  },
  validationDependencies: ['startDate'], // Re-validate when startDate changes
})
```

When a field listed in `validationDependencies` changes, the dependent field is re-validated too. Without it, "End date must be after start date" stays on screen after the user moves the start date back, until the end date itself changes.

The extra re-validation only happens once the dependent field has been touched or changed, already shows an error, or the form has been submitted. An untouched "confirm password" field therefore shows no error while the user is still typing the password.

- It **adds** re-validation; it doesn't limit it. The field is still validated on its own schedule (see [Validation timing](#validation-timing)), whether or not it lists dependencies.
- Dotted names match in both directions: `'address'` reacts to a change to `address.city`, and `'address.city'` reacts to `setValue('address', {...})`.
- It applies to the fields passed to `<Form fields>` and `<NativeForm fields>`. For fields rendered as children, call `useValidationDependencies(form, fields)` (exported from all three packages) with the form instance and those field definitions.

{% callout title="Since 0.11.0" %}
Before 0.11.0 the option was declared but nothing read it. Forms that already set it now see dependent fields re-validate, and show or clear errors, when a dependency changes.
{% /callout %}

---

## Async validation

The `validate` function can return a `Promise` for server-side checks.

```tsx
FormFieldClass.text('username', {
  label: 'Username',
  required: true,
  validate: async (value) => {
    const response = await fetch(`/api/check-username?q=${value}`)
    const { available } = await response.json()
    return available || 'Username is already taken'
  },
})
```

```tsx
FormFieldClass.email('email', {
  label: 'Email',
  required: true,
  validate: async (value) => {
    const exists = await checkEmailExists(value)
    return exists ? 'An account with this email already exists' : true
  },
})
```

Async validation is not debounced. It runs when the field is validated (on blur, on submit, and on every change once a submit has failed), so keep server checks cheap or cache them.

---

## Validation groups

Validation groups allow you to validate subsets of fields — useful for multi-step forms or wizard-style UIs.

```tsx
const fields = [
  // Step 1 fields
  FormFieldClass.text('name', {
    label: 'Name',
    required: true,
    validationGroup: 'step1',
  }),
  FormFieldClass.email('email', {
    label: 'Email',
    required: true,
    validationGroup: 'step1',
  }),

  // Step 2 fields
  FormFieldClass.text('address', {
    label: 'Address',
    required: true,
    validationGroup: 'step2',
  }),
  FormFieldClass.text('city', {
    label: 'City',
    required: true,
    validationGroup: 'step2',
  }),

  // Step 3 fields
  FormFieldClass.checkbox('agreeToTerms', {
    label: 'I agree to the terms',
    validationGroup: 'step3',
    validate: (v) => v === true || 'Required',
  }),
]
```

Use the `validateGroup` utility with the form context to validate a specific step. It takes the form, the group name and the field definitions:

```tsx
import { useFormContext, validateGroup } from '@nestledjs/forms'

function StepNavigation({ currentStep, onNext }) {
  const form = useFormContext()

  const handleNext = async () => {
    const isValid = await validateGroup(form, `step${currentStep}`, fields)
    if (isValid) onNext()
  }

  return <button onClick={handleNext}>Next</button>
}
```

### Scoping the form to the active group

Pass `validationGroup` to the `Form` itself to scope validation to the current step — only fields in the active group are validated, so fields on other steps can't block submission:

```tsx
<Form
  id="multi-step-form"
  validationGroups={['step1', 'step2', 'step3']}
  validationGroup={`step${currentStep}`}
  fields={fields}
  submit={handleSubmit}
>
  <button type="submit">Next</button>
</Form>
```

---

## Conditional validation

Use `validateWhen` to only run validation when a condition is met.

```tsx
FormFieldClass.text('taxId', {
  label: 'Tax ID',
  validate: (value) =>
    /^\d{2}-\d{7}$/.test(value) || 'Invalid format (XX-XXXXXXX)',
  validateWhen: (formValues) => formValues.accountType === 'business',
})
```

When the condition is `false`, the field skips validation entirely — even if `required` is set.

### Hidden fields

A field hidden by `showWhen` is still validated by default, so a hidden `required` field blocks submit. Set `skipHiddenFieldValidation` on `<Form>` or `<NativeForm>` (opt-in, default `false`, since 0.11.0) to skip validation for any field whose `showWhen` currently returns `false`:

```tsx
<Form id="contact" fields={fields} submit={save} skipHiddenFieldValidation />
```

While a field is hidden, none of its rules run (`required`, `requiredWhen`, `schema`, `validate`, `validateWithForm`), errors the form-level `schema` reports at or under its key are dropped, and it can't block submit. It is validated again as soon as it is shown. Hidden values are still submitted. See [Validation of hidden fields](/docs/conditional-logic#validation-of-hidden-fields) for the details.

---

## Validation timing

Validation runs when a field loses focus and when the form is submitted, then on every change once a submit has failed. The timing is fixed: `Form` does not take `validateOnBlur` or `validateOnChange` props.

A blocked submit shows each field's message under it, marks the input `aria-invalid`, and moves focus to the first invalid field in document order.

---

## Combining validation methods

You can use multiple validation approaches on the same field. They run in this order:

1. `required` check
2. `schema` validation
3. `validate` function
4. `validateWithForm` cross-field validation

If any step fails, subsequent steps are skipped and the error is displayed immediately.

```tsx
FormFieldClass.text('username', {
  label: 'Username',
  required: true,
  schema: z.string().min(3).max(20),
  validate: async (value) => {
    const available = await checkAvailability(value)
    return available || 'Username taken'
  },
  validateWithForm: (value, formValues) => {
    if (value === formValues.email) return 'Username cannot match email'
    return true
  },
})
```

---

## Custom error messages

Override default error messages:

```tsx
FormFieldClass.email('email', {
  label: 'Email',
  required: true,
  errorMessages: {
    required: 'We need your email to create your account',
  },
})
```

---

## Error display and accessibility

Web forms render with `noValidate`, so the library's themed error messages always show instead of the browser's native validation bubbles. Errors are announced to screen readers via `role="alert"`, and invalid inputs receive `aria-invalid` and `aria-describedby` pointing at their error message.

---

## Default submit transforms

Selection fields that store option objects are automatically converted to ID strings at submit time. Default `submitTransform`s are applied for `searchSelectApollo`, `searchSelectMultiApollo`, `multiSelect`, and `searchSelectMulti` — an explicit `submitTransform` on the field still wins.

The helpers backing this behavior are exported from `@nestledjs/forms-core` (and re-exported from their previous locations):

```tsx
import {
  singleSelectSubmitTransform,
  multiSelectSubmitTransform,
} from '@nestledjs/forms-core'
```

---

## Programmatic errors

`useFormContext()` returns react-hook-form's `useForm` result, so set errors with its `setError`:

```tsx
const { setError } = useFormContext()

// After a failed API call
setError('email', {
  type: 'server',
  message: 'This email is already registered',
})
```
