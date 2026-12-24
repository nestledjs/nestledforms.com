---
title: Selection fields
nextjs:
  metadata:
    description: Nestled Forms dropdown and choice fields — single select, multi-select, radio groups, and checkbox groups for selecting from predefined options.
---

Dropdown and choice fields for selecting from predefined options — single select, multi-select, radio groups, and checkbox groups. {% .lead %}

---

## Select

A standard dropdown for selecting a single option.

```tsx
FormFieldClass.select('country', {
  label: 'Country',
  required: true,
  placeholder: 'Select a country',
  options: [
    { value: 'us', label: 'United States' },
    { value: 'ca', label: 'Canada' },
    { value: 'uk', label: 'United Kingdom' },
    { value: 'au', label: 'Australia' },
  ],
})
```

### Select-specific options

| Option        | Type             | Default                 | Description                                    |
| ------------- | ---------------- | ----------------------- | ---------------------------------------------- |
| `options`     | `SelectOption[]` | —                       | Array of `{ value, label }` objects (required) |
| `placeholder` | `string`         | `'Select an option...'` | Placeholder text when no option is selected    |

The default placeholder comes from the form's `strings.selectPlaceholder`, so you can change it for every select at once through the Form `strings` prop.

### SelectOption type

```tsx
interface SelectOption {
  value: string | number
  label: string
}
```

---

## MultiSelect

A dropdown that allows selecting multiple options.

```tsx
FormFieldClass.multiSelect('skills', {
  label: 'Skills',
  options: [
    { value: 'react', label: 'React' },
    { value: 'typescript', label: 'TypeScript' },
    { value: 'nodejs', label: 'Node.js' },
    { value: 'graphql', label: 'GraphQL' },
    { value: 'python', label: 'Python' },
  ],
  helpText: 'Select all that apply',
})
```

### MultiSelect-specific options

| Option        | Type             | Default         | Description                                      |
| ------------- | ---------------- | --------------- | ------------------------------------------------ |
| `options`     | `SelectOption[]` | —               | Array of `{ value, label }` objects (required)   |
| `placeholder` | `string`         | the field label | Placeholder text shown while nothing is selected |

MultiSelect holds the selected option objects in form state and converts them on submit, so the value returned on submit is an array of the selected values as strings: `['react', 'typescript']`.

---

## EnumSelect

A select field that automatically generates options from a TypeScript enum or plain object.

```tsx
enum UserRole {
  Admin = 'ADMIN',
  Editor = 'EDITOR',
  Viewer = 'VIEWER',
}

FormFieldClass.enumSelect('role', {
  label: 'Role',
  required: true,
  enum: UserRole,
})
```

### EnumSelect-specific options

| Option | Type     | Default | Description                                |
| ------ | -------- | ------- | ------------------------------------------ |
| `enum` | `object` | —       | TypeScript enum or `{ key: value }` object |

The enum keys become the labels and the enum values (converted to strings) become the option values. Numeric enums are supported: their reverse mappings are skipped. The empty placeholder option uses the form's `strings.selectPlaceholder` (`'Select an option...'` by default). For more control over labels, use a regular `select` with manually defined options.

---

## Radio

A radio button group for single selection with visible options.

`FormFieldClass` has no `radio()` factory, so define a radio field as a plain `FormField` object with `type: FormFieldType.Radio`:

```tsx
import { FormField, FormFieldType } from '@nestledjs/forms'

const planField: FormField = {
  key: 'plan',
  type: FormFieldType.Radio,
  options: {
    label: 'Subscription Plan',
    required: true,
    radioOptions: [
      { key: 'free', value: 'free', label: 'Free' },
      { key: 'pro', value: 'pro', label: 'Pro - $19/mo' },
      { key: 'enterprise', value: 'enterprise', label: 'Enterprise - $99/mo' },
    ],
  },
}
```

### Radio-specific options

| Option            | Type                | Default    | Description                                                    |
| ----------------- | ------------------- | ---------- | -------------------------------------------------------------- |
| `radioOptions`    | `RadioOption[]`     | —          | Array of `{ key, value, label }` objects (required)            |
| `radioDirection`  | `'row' \| 'column'` | `'column'` | Direction of radio options                                     |
| `defaultSubValue` | `string`            | —          | Initial text for the default option's `checkedSubOption` input |
| `fullWidthLabel`  | `boolean`           | `false`    | Render each option's label as a full-width label               |
| `fancyStyle`      | `boolean`           | `false`    | Apply the theme's fancy option-container style                 |

### RadioOption type

```tsx
interface RadioOption {
  key: string
  value: string | number | boolean
  label: string
  checkedSubOption?: {
    key: string
    label: string
  }
  hidden?: boolean
}
```

When an option with `checkedSubOption` is selected, a text input appears beneath it (using `label` as its placeholder) and its value is stored in the form under `checkedSubOption.key`.

**When to use Radio vs Select:** Use radio buttons when you have 2-5 options and want them all visible at once. Use a select dropdown for longer lists.

---

## CheckboxGroup

A group of checkboxes for selecting multiple options, displayed as a visible list.

```tsx
FormFieldClass.checkboxGroup('notifications', {
  label: 'Notification Preferences',
  checkboxOptions: [
    { key: 'email', value: 'email', label: 'Email notifications' },
    { key: 'sms', value: 'sms', label: 'SMS notifications' },
    { key: 'push', value: 'push', label: 'Push notifications' },
    { key: 'slack', value: 'slack', label: 'Slack notifications' },
  ],
})
```

### CheckboxGroup-specific options

| Option              | Type                    | Default    | Description                                                  |
| ------------------- | ----------------------- | ---------- | ------------------------------------------------------------ |
| `checkboxOptions`   | `CheckboxGroupOption[]` | —          | Array of `{ key, value, label, hidden? }` objects (required) |
| `checkboxDirection` | `'row' \| 'column'`     | `'column'` | Direction of checkbox options                                |
| `valueSeparator`    | `string`                | `','`      | Separator used to join the selected values                   |
| `defaultValue`      | `string`                | `''`       | Selected values as a separated string, e.g. `'email,push'`   |
| `fullWidthLabel`    | `boolean`               | `false`    | Render each option's label at full width                     |
| `fancyStyle`        | `boolean`               | `false`    | Apply the theme's fancy option-container style               |

The value is stored and submitted as a single string of the selected values joined by `valueSeparator`: `'email,push'`.

**When to use CheckboxGroup vs MultiSelect:** Use checkbox groups when you have a small number of options (2-8) and want them all visible. Use multi-select for longer lists.

---

## Common patterns

### Cascading selects

Use `showWhen` and dynamic options for dependent dropdowns:

```tsx
const fields = [
  FormFieldClass.select('country', {
    label: 'Country',
    options: [
      { value: 'us', label: 'United States' },
      { value: 'ca', label: 'Canada' },
    ],
  }),
  FormFieldClass.select('state', {
    label: 'State/Province',
    showWhen: (values) => values.country === 'us',
    options: [
      { value: 'ca', label: 'California' },
      { value: 'ny', label: 'New York' },
      { value: 'tx', label: 'Texas' },
    ],
  }),
  FormFieldClass.select('province', {
    label: 'Province',
    showWhen: (values) => values.country === 'ca',
    options: [
      { value: 'on', label: 'Ontario' },
      { value: 'bc', label: 'British Columbia' },
      { value: 'qc', label: 'Quebec' },
    ],
  }),
]
```

### Required selection based on another field

```tsx
FormFieldClass.select('assignee', {
  label: 'Assignee',
  options: teamMembers,
  requiredWhen: (values) => values.priority === 'urgent',
  showWhen: (values) => values.priority === 'urgent',
})
```

### Select with default value

```tsx
FormFieldClass.select('timezone', {
  label: 'Timezone',
  defaultValue: 'America/New_York',
  options: timezoneOptions,
})
```
