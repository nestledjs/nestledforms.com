---
title: Conditional logic
nextjs:
  metadata:
    description: Show, hide, require, and disable Nestled Forms fields dynamically based on the values of other fields in the form.
---

Show, hide, require, and disable fields dynamically based on the values of other fields in the form. {% .lead %}

---

## Overview

Every field type in Nestled Forms supports four conditional properties:

| Property       | Description                         |
| -------------- | ----------------------------------- |
| `showWhen`     | Show or hide the field              |
| `requiredWhen` | Make the field required or optional |
| `disabledWhen` | Enable or disable the field         |
| `validateWhen` | Enable or skip validation           |

Each takes a function that receives the current form values and returns a `boolean`.

```tsx
;(formValues: Record<string, any>) => boolean
```

---

## showWhen

Conditionally show or hide a field. When the function returns `false`, the field is completely hidden from the form.

```tsx
FormFieldClass.text('companyName', {
  label: 'Company Name',
  showWhen: (values) => values.accountType === 'business',
})
```

### Multiple conditions

```tsx
FormFieldClass.text('managerName', {
  label: 'Manager Name',
  showWhen: (values) =>
    values.accountType === 'business' && values.teamSize > 10,
})
```

### Select-dependent fields

```tsx
const fields = [
  FormFieldClass.select('contactMethod', {
    label: 'Preferred Contact Method',
    options: [
      { value: 'email', label: 'Email' },
      { value: 'phone', label: 'Phone' },
      { value: 'mail', label: 'Postal Mail' },
    ],
  }),
  FormFieldClass.email('contactEmail', {
    label: 'Email Address',
    showWhen: (values) => values.contactMethod === 'email',
    requiredWhen: (values) => values.contactMethod === 'email',
  }),
  FormFieldClass.phone('contactPhone', {
    label: 'Phone Number',
    showWhen: (values) => values.contactMethod === 'phone',
    requiredWhen: (values) => values.contactMethod === 'phone',
  }),
  FormFieldClass.text('mailingAddress', {
    label: 'Mailing Address',
    showWhen: (values) => values.contactMethod === 'mail',
    requiredWhen: (values) => values.contactMethod === 'mail',
  }),
]
```

### Hidden field values

When a field is hidden via `showWhen`, its value is still preserved in the form state. On submission, hidden field values are included unless you handle this in your `submit` handler.

{% callout type="warning" title="By default, hiding a field doesn't skip its validation" %}
Without `skipHiddenFieldValidation`, `showWhen` only controls rendering. A hidden field's validation still runs, so a field with a static `required: true` blocks submission while it's hidden. Set [`skipHiddenFieldValidation`](#validation-of-hidden-fields) on the form, or pair `showWhen` with `requiredWhen` using the same condition (as above) and add a matching `validateWhen` to skip the field's other validation while it's hidden.
{% /callout %}

### Validation of hidden fields

Since 0.11.0, `<Form>` and `<NativeForm>` take an opt-in `skipHiddenFieldValidation` prop (default `false`). Set it to skip validation for every field whose `showWhen` currently returns `false`:

```tsx
<Form id="contact" fields={fields} submit={save} skipHiddenFieldValidation />
```

While a field's `showWhen` returns `false`:

- None of its rules run: `required`, `requiredWhen`, `schema`, `validate`, `validateWithForm`, and register-time rules such as the phone field's format check.
- Errors the form-level `schema` reports at or under its key are dropped (for a hidden `address` field, that includes `address.city`).
- It can't block submit.

As soon as it is shown again, it is validated as usual. A `showWhen` that throws counts as visible, matching how the field renders.

Hidden fields' values are **still submitted**, exactly as without the option; drop them in `submit` if your API shouldn't receive them. A form-level schema error reported at another key, or at no key (a whole-object `refine` without `path`), is not affected. When the form-level schema passes, its parsed output is submitted as usual; when it fails only on hidden fields, the raw values are submitted.

If you build the resolver yourself, pass the same option: `buildFieldsResolver({ schema, fields, skipHiddenFields: true })`, or `createFormResolver(schema, fields, group, requiredMessage, { skipHiddenFields: true })`.

---

## requiredWhen

Dynamically make a field required based on other field values.

```tsx
FormFieldClass.text('taxId', {
  label: 'Tax ID',
  requiredWhen: (values) => values.accountType === 'business',
})
```

### Combined with showWhen

A common pattern is to show and require a field simultaneously:

```tsx
FormFieldClass.text('companyName', {
  label: 'Company Name',
  showWhen: (values) => values.isCompany,
  requiredWhen: (values) => values.isCompany,
})
```

This ensures the field is both visible and required when the condition is met, and hidden and optional when it's not.

---

## disabledWhen

Dynamically disable a field. Disabled fields are visible but not editable.

```tsx
FormFieldClass.text('promoCode', {
  label: 'Promo Code',
  disabledWhen: (values) => values.plan === 'free',
  helpText: 'Promo codes only apply to paid plans',
})
```

### Disable based on checkbox

```tsx
const fields = [
  FormFieldClass.switch('useCustomAddress', {
    label: 'Use custom shipping address',
  }),
  FormFieldClass.text('shippingAddress', {
    label: 'Shipping Address',
    disabledWhen: (values) => !values.useCustomAddress,
  }),
]
```

---

## validateWhen

Only validate a field when a condition is met. When the condition is `false`, the field skips all validation — even `required` checks.

```tsx
FormFieldClass.text('vatNumber', {
  label: 'VAT Number',
  required: true,
  validate: (value) => /^[A-Z]{2}\d{9}$/.test(value) || 'Invalid VAT format',
  validateWhen: (values) => values.country !== 'US',
})
```

This is different from `requiredWhen` — `validateWhen` controls all validation (including custom `validate` functions), while `requiredWhen` only controls the required check.

---

## Real-world examples

### Registration form with role-based fields

```tsx
const registrationFields: FormField[] = [
  FormFieldClass.text('name', { label: 'Full Name', required: true }),
  FormFieldClass.email('email', { label: 'Email', required: true }),
  FormFieldClass.password('password', { label: 'Password', required: true }),

  // There's no radio() factory — define radio fields as plain objects
  {
    key: 'role',
    type: FormFieldType.Radio,
    options: {
      label: 'Account Type',
      radioOptions: [
        { key: 'individual', value: 'individual', label: 'Individual' },
        { key: 'business', value: 'business', label: 'Business' },
        { key: 'nonprofit', value: 'nonprofit', label: 'Nonprofit' },
      ],
      defaultValue: 'individual',
    },
  },

  // Business-only fields
  FormFieldClass.text('companyName', {
    label: 'Company Name',
    showWhen: (v) => v.role === 'business' || v.role === 'nonprofit',
    requiredWhen: (v) => v.role === 'business' || v.role === 'nonprofit',
  }),
  FormFieldClass.text('taxId', {
    label: 'Tax ID / EIN',
    showWhen: (v) => v.role === 'business',
    requiredWhen: (v) => v.role === 'business',
  }),
  FormFieldClass.text('nonprofitId', {
    label: '501(c)(3) Number',
    showWhen: (v) => v.role === 'nonprofit',
  }),
  FormFieldClass.number('employees', {
    label: 'Number of Employees',
    showWhen: (v) => v.role === 'business',
    min: 1,
  }),
]
```

### Shipping form with address toggle

```tsx
const shippingFields = [
  FormFieldClass.checkbox('sameAsBilling', {
    label: 'Shipping address same as billing',
    defaultValue: true,
  }),

  FormFieldClass.text('shippingStreet', {
    label: 'Street Address',
    showWhen: (v) => !v.sameAsBilling,
    requiredWhen: (v) => !v.sameAsBilling,
  }),
  FormFieldClass.text('shippingCity', {
    label: 'City',
    showWhen: (v) => !v.sameAsBilling,
    requiredWhen: (v) => !v.sameAsBilling,
    wrapperClassName: 'col-span-1',
  }),
  FormFieldClass.text('shippingState', {
    label: 'State',
    showWhen: (v) => !v.sameAsBilling,
    requiredWhen: (v) => !v.sameAsBilling,
    wrapperClassName: 'col-span-1',
  }),
  FormFieldClass.text('shippingZip', {
    label: 'ZIP Code',
    showWhen: (v) => !v.sameAsBilling,
    requiredWhen: (v) => !v.sameAsBilling,
    wrapperClassName: 'col-span-1',
  }),
]
```

### Progressive disclosure

```tsx
const surveyFields: FormField[] = [
  {
    key: 'satisfaction',
    type: FormFieldType.Radio,
    options: {
      label: 'How satisfied are you?',
      radioOptions: [
        { key: '5', value: '5', label: 'Very satisfied' },
        { key: '4', value: '4', label: 'Satisfied' },
        { key: '3', value: '3', label: 'Neutral' },
        { key: '2', value: '2', label: 'Dissatisfied' },
        { key: '1', value: '1', label: 'Very dissatisfied' },
      ],
    },
  },
  FormFieldClass.textArea('feedback', {
    label: 'What could we improve?',
    showWhen: (v) => v.satisfaction && parseInt(v.satisfaction) <= 3,
    requiredWhen: (v) => v.satisfaction && parseInt(v.satisfaction) <= 2,
    placeholder: 'Please tell us how we can do better...',
    rows: 4,
  }),
  FormFieldClass.checkbox('contactMe', {
    label: 'I would like to be contacted about my feedback',
    showWhen: (v) => v.satisfaction && parseInt(v.satisfaction) <= 3,
  }),
  FormFieldClass.phone('callbackNumber', {
    label: 'Callback Number',
    showWhen: (v) => v.contactMe === true,
    requiredWhen: (v) => v.contactMe === true,
  }),
]
```
