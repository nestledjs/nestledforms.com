---
title: Text fields
nextjs:
  metadata:
    description: Nestled Forms text input fields for capturing string data — text, email, password, URL, phone, and textarea variants.
---

Text input fields for capturing string data — from simple text to emails, passwords, URLs, and phone numbers. {% .lead %}

---

## Text

A standard single-line text input.

```tsx
FormFieldClass.text('username', {
  label: 'Username',
  required: true,
  placeholder: 'Enter your username',
  helpText: 'Must be 3-20 characters',
  validate: (value) => {
    if (value.length < 3) return 'Too short'
    if (value.length > 20) return 'Too long'
    return true
  },
})
```

### Text-specific options

| Option        | Type     | Default | Description      |
| ------------- | -------- | ------- | ---------------- |
| `placeholder` | `string` | —       | Placeholder text |

To limit the length, use a `schema` (`z.string().max(20)`) or a `validate` function.

---

## TextArea

A multi-line text input for longer content.

```tsx
FormFieldClass.textArea('bio', {
  label: 'Biography',
  placeholder: 'Tell us about yourself...',
  rows: 5,
})
```

### TextArea-specific options

| Option        | Type     | Default | Description                 |
| ------------- | -------- | ------- | --------------------------- |
| `rows`        | `number` | `4`     | Number of visible text rows |
| `placeholder` | `string` | —       | Placeholder text            |

---

## Email

A text input with built-in email validation. Renders with `type="email"` for proper keyboard on mobile.

```tsx
FormFieldClass.email('email', {
  label: 'Email Address',
  required: true,
  placeholder: 'you@example.com',
  validate: async (value) => {
    const exists = await checkEmailExists(value)
    return exists ? 'Email already registered' : true
  },
})
```

Since 0.10.1 the email field checks the address format by default, with the same pattern as Zod 4's `z.email()`, and shows "Please enter a valid email address" (override it with `errorMessages.invalid_format`). An empty optional field passes. A custom `validate` function or a field `schema` **replaces** the built-in check, so when you add one, include the format check yourself — for example `schema: z.email()`. See [Built-in format checks](/docs/validation#built-in-format-checks).

### Email-specific options

| Option        | Type     | Default | Description      |
| ------------- | -------- | ------- | ---------------- |
| `placeholder` | `string` | —       | Placeholder text |

---

## Password

A masked text input for sensitive data. Renders with `type="password"`.

```tsx
FormFieldClass.password('password', {
  label: 'Password',
  required: true,
  placeholder: 'Enter your password',
  validate: (value) => {
    if (value.length < 8) return 'Must be at least 8 characters'
    if (!/[A-Z]/.test(value)) return 'Must contain an uppercase letter'
    if (!/[0-9]/.test(value)) return 'Must contain a number'
    return true
  },
})
```

### Password-specific options

| Option        | Type     | Default | Description      |
| ------------- | -------- | ------- | ---------------- |
| `placeholder` | `string` | —       | Placeholder text |

### Password confirmation pattern

Use cross-field validation to confirm passwords match:

```tsx
FormFieldClass.password('confirmPassword', {
  label: 'Confirm Password',
  required: true,
  validateWithForm: (value, formValues) =>
    value === formValues.password || 'Passwords do not match',
  validationDependencies: ['password'],
})
```

---

## URL

A text input that renders with `type="url"` for the proper keyboard on mobile. It has no built-in format check (the form sets `noValidate`), so add a `schema` such as `z.url()` if you need one.

```tsx
FormFieldClass.url('website', {
  label: 'Website',
  placeholder: 'https://example.com',
  helpText: 'Include the full URL with https://',
})
```

### URL-specific options

| Option        | Type     | Default | Description      |
| ------------- | -------- | ------- | ---------------- |
| `placeholder` | `string` | —       | Placeholder text |

---

## Phone

A phone number input with international country code support and formatting.

```tsx
FormFieldClass.phone('phone', {
  label: 'Phone Number',
  required: true,
  helpText: 'We will send a verification code to this number',
})
```

On web, the field checks that the value is a possible phone number for `defaultCountry` ("Please enter a valid phone number"); a custom `validate` replaces that check. Set `showCountrySelect: true` to render a country selector that formats the number and stores it in international (E.164) format. On native, the phone field is a plain text input with the phone keypad, with no country selector and no format check.

When used declaratively via the `fields` array (as above), the phone field is lazy-loaded automatically — its ~150 KB of libphonenumber country metadata stays out of the main bundle. If you need the component directly, import it from the dedicated subpath (it is no longer exported from `@nestledjs/forms`):

```tsx
import { PhoneField } from '@nestledjs/forms/phone'
```

### Phone-specific options

| Option              | Type      | Default | Description                                                    |
| ------------------- | --------- | ------- | -------------------------------------------------------------- |
| `defaultCountry`    | `string`  | `'US'`  | Country used to check (and, with the selector, format) numbers |
| `showCountrySelect` | `boolean` | `false` | Show a country selector (web only)                             |

---

## Common patterns

### Multi-column text layout

Use `wrapperClassName` to arrange text fields in a grid:

```tsx
const fields = [
  FormFieldClass.text('firstName', {
    label: 'First Name',
    wrapperClassName: 'col-span-1',
  }),
  FormFieldClass.text('lastName', {
    label: 'Last Name',
    wrapperClassName: 'col-span-1',
  }),
  FormFieldClass.email('email', {
    label: 'Email',
    wrapperClassName: 'col-span-2',
  }),
]

<Form id="user" fields={fields} submit={save}>
  <button type="submit">Save</button>
</Form>
```

Wrap the form in a container with `grid grid-cols-2 gap-4` to create a two-column layout.

### Conditional text fields

Show a field based on another field's value:

```tsx
const fields = [
  FormFieldClass.checkbox('hasCompany', { label: 'I represent a company' }),
  FormFieldClass.text('companyName', {
    label: 'Company Name',
    showWhen: (values) => values.hasCompany === true,
    requiredWhen: (values) => values.hasCompany === true,
  }),
]
```

### Read-only text display

Display values without allowing editing:

```tsx
FormFieldClass.text('accountId', {
  label: 'Account ID',
  readOnly: true,
  readOnlyStyle: 'value', // Shows as plain text instead of disabled input
})
```
