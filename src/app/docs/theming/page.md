---
title: Theming
nextjs:
  metadata:
    description: Customize the appearance of every Nestled Forms element — inputs, labels, errors, dropdowns, and more — through the theming system.
---

Customize the appearance of every form element — inputs, labels, errors, dropdowns, and more — through the theming system. {% .lead %}

---

## Default theme

The web library ships with a Tailwind CSS theme (`tailwindTheme`) that's applied automatically. No configuration needed.

```tsx
import { Form, FormFieldClass } from '@nestledjs/forms'

// Uses tailwindTheme by default
;<Form id="my-form" fields={fields} submit={save}>
  <button type="submit">Submit</button>
</Form>
```

---

## Custom themes

Pass a theme object to the `Form` component. A theme is grouped by section — one section per field type, plus `global` and `label` — and each section holds class-name strings for that field's parts and states. You only provide the sections and keys you want to change: `Form` layers your theme over `tailwindTheme`, one section at a time.

```tsx
import { Form } from '@nestledjs/forms'

const myTheme = {
  textField: {
    input:
      'border-2 border-indigo-300 rounded-lg px-4 py-3 focus:border-indigo-500 focus:ring-2 focus:ring-indigo-200',
    helpText: 'text-indigo-400 text-xs mt-1',
  },
  label: {
    base: 'text-sm font-bold text-indigo-900 mb-2',
  },
  button: {
    primary: 'bg-indigo-600 hover:bg-indigo-700 text-white px-4 py-2 rounded',
  },
}

<Form id="styled-form" fields={fields} submit={save} theme={myTheme}>
  <button type="submit">Submit</button>
</Form>
```

### createCustomTheme

`createCustomTheme` resolves the same kind of partial theme into a complete one, layered over `tailwindTheme`. Use it when you want the finished theme object, for example to read its classes elsewhere.

```tsx
import { createCustomTheme } from '@nestledjs/forms'

const theme = createCustomTheme({
  button: { primary: 'bg-blue-600 text-white hover:bg-blue-700' },
  selectField: { input: 'border-2 border-blue-300 rounded-lg' },
  // All other sections and keys inherit from tailwindTheme
})
```

### The global section

`global` holds `input`, `error`, `disabled` and `readOnly`. After your overrides are applied, each of those classes is combined into every field section that has the same key, so `global.error` styles the error state of every field at once. A field section's own class is added after the global one.

```tsx
const theme = {
  global: {
    error: 'border-red-600',
    disabled: 'opacity-60 cursor-not-allowed',
  },
}
```

---

## Theme sections

The theme object controls styling for every part of every field type. Sections and their keys:

| Section                  | Keys                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `global`                 | `input`, `error`, `disabled`, `readOnly`                                                                                                                                                                                                                                                                                                                                                                                            |
| `label`                  | `base`, `requiredIndicator`                                                                                                                                                                                                                                                                                                                                                                                                         |
| `textField`              | `input`, `error`, `disabled`, `readOnly`, `helpText`                                                                                                                                                                                                                                                                                                                                                                                |
| `textAreaField`          | `wrapper`, `textarea`, `error`, `disabled`, `readOnly`, `readOnlyValue`, `helpText`                                                                                                                                                                                                                                                                                                                                                 |
| `emailField`             | `wrapper`, `input`, `focus`, `error`, `disabled`, `readOnly`, `readOnlyInput`, `readOnlyValue`                                                                                                                                                                                                                                                                                                                                      |
| `passwordField`          | `input`, `focus`, `error`, `disabled`, `readOnly`, `readOnlyInput`, `readOnlyValue`                                                                                                                                                                                                                                                                                                                                                 |
| `urlField`               | `wrapper`, `input`, `error`, `disabled`, `readOnly`, `readOnlyValue`, `helpText`                                                                                                                                                                                                                                                                                                                                                    |
| `phoneField`             | `wrapper`, `input`, `focus`, `error`, `disabled`, `readOnly`, `readOnlyInput`, `readOnlyValue`, `errorMessage`                                                                                                                                                                                                                                                                                                                      |
| `numberField`            | `input`, `focus`, `error`, `disabled`, `readOnly`, `readOnlyInput`, `readOnlyValue`                                                                                                                                                                                                                                                                                                                                                 |
| `moneyField`             | `wrapper`, `container`, `currencySymbol`, `currencySymbolHidden`, `input`, `inputWithSymbol`, `focus`, `error`, `disabled`, `readOnly`, `readOnlyInput`, `readOnlyValue`                                                                                                                                                                                                                                                            |
| `selectField`            | `wrapper`, `container`, `input`, `clearButton`, `clearIcon`, `arrow`, `arrowIcon`, `option`, `error`, `disabled`, `readOnly`, `readOnlyInput`, `readOnlyValue`, `helpText`, `fallback`                                                                                                                                                                                                                                              |
| `multiSelect`            | `wrapper`, `container`, `inputContainer`, `selectedItem`, `selectedItemLabel`, `selectedItemRemoveButton`, `selectedItemRemoveIcon`, `input`, `button`, `buttonIcon`, `dropdown`, `option`, `optionActive`, `optionSelected`, `optionLabel`, `optionCheckIcon`, `error`, `disabled`, `readOnly`, `readOnlyInput`, `readOnlyValue`                                                                                                   |
| `searchSelectField`      | `wrapper`, `container`, `inputContainer`, `input`, `inputWithClear`, `button`, `buttonIcon`, `clearButton`, `clearIcon`, `dropdown`, `option`, `optionActive`, `optionSelected`, `optionLabel`, `optionCheckIcon`, `loadingText`, `error`, `disabled`, `readOnly`, `readOnlyInput`, `readOnlyValue`, `fallback`                                                                                                                     |
| `searchSelectMultiField` | Same as `multiSelect`, plus `loadingText`, `noResultsText` and `fallback`                                                                                                                                                                                                                                                                                                                                                           |
| `radioField`             | `wrapper`, `container`, `containerRow`, `containerColumn`, `optionContainer`, `optionContainerFullWidth`, `optionContainerFancy`, `radioContainer`, `input`, `inputFullWidth`, `inputChecked`, `inputFocus`, `inputDisabled`, `label`, `labelFullWidth`, `labelRow`, `labelColumn`, `subOptionInput`, `subOptionError`, `readOnlyContainer`, `readOnlySelected`, `readOnlyUnselected`                                               |
| `checkboxGroup`          | `wrapper`, `container`, `containerRow`, `containerColumn`, `optionContainer`, `optionContainerFullWidth`, `optionContainerFancy`, `checkboxContainer`, `input`, `inputFullWidth`, `inputChecked`, `inputFocus`, `inputDisabled`, `error`, `disabled`, `label`, `labelFullWidth`, `labelRow`, `labelColumn`, `readOnly`, `readOnlyInput`, `readOnlyValue`, `readOnlyContainer`, `readOnlySelected`, `readOnlyUnselected`, `helpText` |
| `checkbox`               | `wrapper`, `row`, `rowFullWidth`, `input`, `focus`, `checked`, `indeterminate`, `error`, `disabled`, `readOnly`, `label`, `fullWidthLabel`, `helpText`, `errorText`                                                                                                                                                                                                                                                                 |
| `customCheckbox`         | `wrapper`, `row`, `rowFullWidth`, `checkboxContainer`, `hiddenInput`, `customCheckbox`, `focus`, `checked`, `error`, `disabled`, `readOnly`, `label`, `fullWidthLabel`, `helpText`, `errorText`                                                                                                                                                                                                                                     |
| `switchField`            | `wrapper`, `container`, `label`, `switchTrack`, `switchTrackOn`, `switchTrackOff`, `switchThumb`, `switchThumbOn`, `switchThumbOff`, `error`, `disabled`, `readOnly`, `readOnlyValue`, `helpText`                                                                                                                                                                                                                                   |
| `datePicker`             | `wrapper`, `input`, `focus`, `error`, `disabled`, `readOnly`, `readOnlyInput`, `readOnlyValue`                                                                                                                                                                                                                                                                                                                                      |
| `dateTimePicker`         | Same as `datePicker`                                                                                                                                                                                                                                                                                                                                                                                                                |
| `timePickerField`        | `wrapper`, `input`, `error`, `disabled`, `readOnly`, `readOnlyValue`, `helpText`                                                                                                                                                                                                                                                                                                                                                    |
| `markdownEditor`         | `wrapper`, `editor`, `toolbar`, `preview`, `error`, `disabled`, `readOnly`, `readOnlyValue`, `helpText`                                                                                                                                                                                                                                                                                                                             |
| `customField`            | `wrapper`, `readOnlyInput`, `readOnlyValue`, `errorContainer`, `errorText`                                                                                                                                                                                                                                                                                                                                                          |
| `button`                 | `base`, `primary`, `secondary`, `danger`, `disabled`, `loading`, `fullWidth`                                                                                                                                                                                                                                                                                                                                                        |

### Icon slots

A few keys hold a rendered element instead of a class name: `checkbox.readonlyCheckedIcon` and `readonlyUncheckedIcon`, `customCheckbox.checkedIcon`, `uncheckedIcon`, `readonlyCheckedIcon` and `readonlyUncheckedIcon`, and `radioField.readOnlyIcon` and `readOnlyUnselectedIcon`. Since 0.10.0 an icon you provide replaces the default icon instead of being merged into it.

```tsx
const theme = {
  checkbox: {
    readonlyCheckedIcon: <CheckIcon className="h-4 w-4 text-green-600" />,
  },
}
```

---

## Replacing the defaults

`Form` always layers your theme over `tailwindTheme`. To drop a default class, set the key to an empty string; the key then falls back to the matching `global` class, if any. To restyle a field completely, set every key in its section.

### Theme reference

`themeReference` is the default `tailwindTheme` object, so you can browse every section, key and default class:

```tsx
import { themeReference } from '@nestledjs/forms'

console.log(themeReference.textField.input)
```

### Generate a theme template

`generateThemeTemplate` returns a JSON string with the full theme shape and every class name set to `''`:

```tsx
import { generateThemeTemplate } from '@nestledjs/forms'

const template = JSON.parse(generateThemeTemplate())
// Fill in your own classes
```

### Theme helpers from forms-core

`@nestledjs/forms-core` (re-exported by `@nestledjs/forms`) has unstyled helpers: `createDefaultFormTheme()` returns a fresh, complete theme with every class name `''`, and `resolveFormTheme(partial)` fills a partial theme out into a complete `FormTheme`. Use the `FormTheme` type for a resolved theme.

{% callout type="warning" title="FormThemeSchema changed in 0.10.0" %}
`FormThemeSchema` is no longer a Zod schema. `.parse()` and `.safeParse()` still work for theme shapes; `.extend()`, `.shape`, `.partial()` and passing it to a form resolver are gone. Use `FormTheme` and `resolveFormTheme()` instead.
{% /callout %}

---

## Dynamic themes

The `theme` prop is resolved on every change, so you can switch themes at runtime:

```tsx
import { Form } from '@nestledjs/forms'

function MyForm({ isDarkMode }) {
  return (
    <Form
      id="form"
      fields={fields}
      submit={save}
      theme={isDarkMode ? darkTheme : lightTheme}
    >
      <button type="submit">Submit</button>
    </Form>
  )
}
```

Keep each theme object stable (define it outside the component or memoize it): the form re-resolves the theme whenever the object identity changes.

`createFinalTheme(overrides)` is the function `Form` uses to resolve its `theme` prop. Call it yourself if you need the resolved theme outside a form.

---

## Per-field styling

In addition to themes, individual fields can be styled with `wrapperClassName` and `customWrapper`:

### wrapperClassName

```tsx
FormFieldClass.text('name', {
  label: 'Name',
  wrapperClassName: 'col-span-2 bg-gray-50 p-4 rounded-lg',
})
```

### customWrapper

```tsx
FormFieldClass.text('highlighted', {
  label: 'Important Field',
  customWrapper: (children) => (
    <div className="rounded-lg border-2 border-yellow-400 bg-yellow-50 p-4">
      <span className="text-xs font-bold text-yellow-800">Priority</span>
      {children}
    </div>
  ),
})
```

---

## Accessing the theme

Inside custom components, use the `useFormTheme` hook:

```tsx
import { useFormTheme } from '@nestledjs/forms'

function CustomField({ value, onChange }) {
  const theme = useFormTheme()

  return (
    <div className={theme.customField.wrapper}>
      <label className={theme.label.base}>Custom Field</label>
      <input
        className={theme.textField.input}
        value={value}
        onChange={(e) => onChange(e.target.value)}
      />
    </div>
  )
}
```

---

## Native theming

For React Native, themes use `StyleSheet` styles instead of class strings and are passed with the `nativeTheme` prop. See [Field differences](/docs/native/field-differences#theming-differences) for details on the native theme format.
