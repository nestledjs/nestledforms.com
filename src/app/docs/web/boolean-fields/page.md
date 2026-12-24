---
title: Boolean fields
nextjs:
  metadata:
    description: Nestled Forms toggle and checkbox fields for capturing boolean values and on/off states.
---

Toggle and checkbox fields for capturing boolean values and on/off states. {% .lead %}

---

## Checkbox

A standard checkbox input that stores a boolean value.

```tsx
FormFieldClass.checkbox('agreeToTerms', {
  label: 'I agree to the terms and conditions',
  required: true,
})
```

### Checkbox-specific options

| Option              | Type      | Default | Description                                     |
| ------------------- | --------- | ------- | ----------------------------------------------- |
| `defaultValue`      | `boolean` | —       | Initial checked state (unchecked when omitted)  |
| `indeterminate`     | `boolean` | `false` | Show the checkbox in the indeterminate state    |
| `fullWidthLabel`    | `boolean` | `false` | Use the theme's full-width label and row styles |
| `wrapperClassNames` | `string`  | —       | Extra classes for the checkbox's own wrapper    |

In read-only mode (`readOnlyStyle: 'value'`) the checkbox renders as `Yes` or `No`, taken from the form's `strings.readOnlyYes` and `strings.readOnlyNo`.

### Validation

Checkbox options don't include `validate` (that option belongs to text-style inputs), so use `validateWithForm` or a `schema`:

```tsx
FormFieldClass.checkbox('agreeToTerms', {
  label: 'I agree to the terms and conditions',
  validateWithForm: (value) => value === true || 'You must agree to continue',
})
```

---

## Switch

A toggle switch for boolean values. Visually different from a checkbox — commonly used for settings and preferences.

```tsx
FormFieldClass.switch('emailNotifications', {
  label: 'Email Notifications',
  defaultValue: true,
  helpText: 'Receive email alerts when someone mentions you',
})
```

### Switch-specific options

| Option         | Type      | Default | Description                             |
| -------------- | --------- | ------- | --------------------------------------- |
| `defaultValue` | `boolean` | —       | Initial toggle state (off when omitted) |

**When to use Switch vs Checkbox:** Use a switch for settings that take effect immediately or represent an on/off state. Use a checkbox for consent, agreement, or when the state change happens on form submission.

---

## CustomCheckbox

A checkbox with fully customizable styling. Useful when the default checkbox doesn't match your design system.

```tsx
FormFieldClass.customCheckbox('featured', {
  label: 'Featured Item',
  helpText: 'Featured items appear on the homepage',
})
```

### CustomCheckbox-specific options

| Option                  | Type        | Default    | Description                                     |
| ----------------------- | ----------- | ---------- | ----------------------------------------------- |
| `defaultValue`          | `boolean`   | —          | Initial checked state (unchecked when omitted)  |
| `checkedIcon`           | `ReactNode` | theme icon | Icon shown when checked                         |
| `uncheckedIcon`         | `ReactNode` | theme icon | Icon shown when unchecked                       |
| `readonlyCheckedIcon`   | `ReactNode` | theme icon | Icon shown when checked in read-only mode       |
| `readonlyUncheckedIcon` | `ReactNode` | theme icon | Icon shown when unchecked in read-only mode     |
| `fullWidthLabel`        | `boolean`   | `false`    | Use the theme's full-width label and row styles |
| `wrapperClassNames`     | `string`    | —          | Extra classes for the checkbox's own wrapper    |

The custom checkbox renders with theme-controlled classes and icons, giving you full control over its appearance through the theming system; the icon options override the theme's icons for a single field.

---

## Common patterns

### Terms and conditions with link

```tsx
FormFieldClass.checkbox('acceptTerms', {
  label: 'I accept the Terms of Service and Privacy Policy',
  required: true,
  validateWithForm: (value) => value === true || 'You must accept the terms',
})
```

### Settings form with switches

```tsx
const fields = [
  FormFieldClass.switch('darkMode', {
    label: 'Dark Mode',
    defaultValue: false,
  }),
  FormFieldClass.switch('emailNotifications', {
    label: 'Email Notifications',
    defaultValue: true,
    helpText: 'Receive updates via email',
  }),
  FormFieldClass.switch('smsNotifications', {
    label: 'SMS Notifications',
    defaultValue: false,
    helpText: 'Receive updates via text message',
  }),
  FormFieldClass.switch('twoFactor', {
    label: 'Two-Factor Authentication',
    defaultValue: false,
    helpText: 'Add an extra layer of security to your account',
  }),
]
```

### Conditional fields based on checkbox

```tsx
const fields = [
  FormFieldClass.checkbox('isCompany', {
    label: 'This is a business account',
  }),
  FormFieldClass.text('companyName', {
    label: 'Company Name',
    showWhen: (values) => values.isCompany === true,
    requiredWhen: (values) => values.isCompany === true,
  }),
  FormFieldClass.text('taxId', {
    label: 'Tax ID',
    showWhen: (values) => values.isCompany === true,
  }),
]
```

### Feature flags form

```tsx
const featureFlags = [
  FormFieldClass.switch('enableBetaFeatures', {
    label: 'Beta Features',
    helpText: 'Enable experimental features that are still in testing',
  }),
  FormFieldClass.switch('enableAnalytics', {
    label: 'Usage Analytics',
    defaultValue: true,
    helpText: 'Help us improve by sending anonymous usage data',
  }),
  FormFieldClass.switch('enableAutoSave', {
    label: 'Auto-Save',
    defaultValue: true,
    helpText: 'Automatically save changes as you work',
  }),
]
```
