---
title: Native forms overview
nextjs:
  metadata:
    description: Build forms for React Native with the same Nestled Forms API, field types, and validation system as the web — adapted for native mobile components.
---

Build forms for React Native with the same API, field types, and validation system as the web — adapted for native mobile components. {% .lead %}

---

## Package: @nestledjs/forms-native

`@nestledjs/forms-native` provides React Native implementations of all 24+ field types from the Nestled Forms library. It shares the same `FormFieldClass` factory, the same field options, and the same validation engine via `@nestledjs/forms-core`.

### Install

```shell
npm install @nestledjs/forms-native
```

### Basic usage

```tsx
import { NativeForm, FormFieldClass } from '@nestledjs/forms-native'

const fields = [
  FormFieldClass.text('name', { label: 'Full Name', required: true }),
  FormFieldClass.email('email', { label: 'Email', required: true }),
  FormFieldClass.phone('phone', { label: 'Phone Number' }),
]

export function ContactForm() {
  return (
    <NativeForm
      id="contact"
      fields={fields}
      submit={(values) => console.log(values)}
    />
  )
}
```

---

## Key differences from web

### Component: NativeForm

On native, use `NativeForm` instead of `Form`:

```tsx
// Web
import { Form } from '@nestledjs/forms'

// Native
import { NativeForm } from '@nestledjs/forms-native'
```

### Theme: NativeTheme

Native uses its own default theme (`NativeTheme`) instead of `tailwindTheme`:

```tsx
import { NativeTheme } from '@nestledjs/forms-native'
```

The native theme uses React Native `StyleSheet` objects instead of Tailwind CSS class strings.

### Same FormFieldClass

The `FormFieldClass` factory is identical across web and native. Field definitions are portable — you can define fields once and use them on both platforms:

```tsx
// shared/form-fields.ts
import { FormFieldClass } from '@nestledjs/forms-core'

export const signupFields = [
  FormFieldClass.text('name', { label: 'Name', required: true }),
  FormFieldClass.email('email', { label: 'Email', required: true }),
  FormFieldClass.password('password', { label: 'Password', required: true }),
]
```

```tsx
// Web
import { Form } from '@nestledjs/forms'
import { signupFields } from '../shared/form-fields'
;<Form id="signup" fields={signupFields} submit={handleSubmit}>
  <button type="submit">Sign Up</button>
</Form>
```

```tsx
// Native
import { NativeForm } from '@nestledjs/forms-native'
import { signupFields } from '../shared/form-fields'
;<NativeForm id="signup" fields={signupFields} submit={handleSubmit} />
```

---

## Form submission

A `ButtonField` with `type: 'submit'` triggers the full submit flow: validation runs, each field's `submitTransform` is applied, and the form's `submit` prop is called. Submit buttons automatically disable and show a loading state while submitting.

```tsx
const fields = [
  FormFieldClass.text('name', { label: 'Name', required: true }),
  FormFieldClass.button('save', { label: 'Save', type: 'submit' }),
]
```

{% callout title="Previously a known gap" %}
In earlier releases, `NativeForm`'s `submit` prop was never invoked. Submission now works end to end, native text fields honor form-level `defaultValues` and `reset()`, and the native date/datetime pickers are timezone-safe (they previously corrupted dates across timezones).
{% /callout %}

### Custom submit buttons: useNativeFormSubmit

For your own button components, the `useNativeFormSubmit()` hook returns the form's submit trigger. It returns `null` outside a `NativeForm`.

```tsx
import { Pressable, Text } from 'react-native'
import { useNativeFormSubmit } from '@nestledjs/forms-native'

function SaveButton() {
  const submitForm = useNativeFormSubmit()

  return (
    <Pressable onPress={() => submitForm?.()}>
      <Text>Save</Text>
    </Pressable>
  )
}
```

---

## Optional dependencies

Install these packages based on which field types you use:

| Dependency                                 | Required for                                                          | Install                                                   |
| ------------------------------------------ | --------------------------------------------------------------------- | --------------------------------------------------------- |
| `expo-checkbox`                            | Checkbox, CheckboxGroup (falls back to a built-in control without it) | `npx expo install expo-checkbox`                          |
| `react-native-element-dropdown`            | Select, MultiSelect, SearchSelect                                     | `npx expo install react-native-element-dropdown`          |
| `@react-native-community/datetimepicker`   | DatePicker, DateTimePicker, TimePicker                                | `npx expo install @react-native-community/datetimepicker` |
| `@ronradtke/react-native-markdown-display` | MarkdownEditor (preview)                                              | `npm install @ronradtke/react-native-markdown-display`    |
| `@apollo/client`                           | SearchSelectApollo, SearchSelectMultiApollo                           | `npm install @apollo/client graphql`                      |

The required peers are `react`, `react-native` (`>=0.72.0`), `react-hook-form`, `zod` (install 4.6.6 or later) and `dayjs`; see [Installation](/docs/installation#react-native-forms-nestledjs-forms-native).

{% callout title="Only install what you need" %}
These native dependencies are optional peer dependencies. Only install the ones for field types you actually use. Select and date/time fields render a message asking you to install their dependency when it's missing; checkboxes fall back to a built-in control.
{% /callout %}

For Apollo search selects, also wrap your app with `<ApolloSearchProvider>` from `@nestledjs/forms-native/apollo`, placed inside your `<ApolloProvider>`. Native Apollo search fields are now fully functional, including server-side search — earlier releases shipped non-working stubs. See [Apollo integration](/docs/apollo-integration) for details.

---

## Supported field types

All 24+ field types from the web library are available on native:

| Category           | Fields                                      | Native dependency                                    |
| ------------------ | ------------------------------------------- | ---------------------------------------------------- |
| **Text**           | text, textArea, email, password, url, phone | None                                                 |
| **Numeric**        | number, currency                            | None                                                 |
| **Selection**      | select, multiSelect, enumSelect             | `react-native-element-dropdown`                      |
| **Radio/Checkbox** | radio, checkboxGroup                        | `expo-checkbox`                                      |
| **Search**         | searchSelect, searchSelectMulti             | `react-native-element-dropdown`                      |
| **Search Apollo**  | searchSelectApollo, searchSelectMultiApollo | `react-native-element-dropdown` + `@apollo/client`   |
| **Boolean**        | checkbox, switch, customCheckbox            | `expo-checkbox` (checkbox, optional), None (others)  |
| **Date/Time**      | datePicker, dateTimePicker, timePicker      | `@react-native-community/datetimepicker`             |
| **Rich**           | markdownEditor, content, custom, button     | `@ronradtke/react-native-markdown-display` (preview) |

---

## Hooks and context

The same hooks work on native:

```tsx
import {
  useFormContext,
  useFormConfig,
  useFormValue,
  useFormValues,
  useFieldError,
  useNativeTheme,
} from '@nestledjs/forms-native'
```

`useNativeTheme()` returns the resolved native theme; `useFormTheme()` is also re-exported from `@nestledjs/forms-core`, but it returns the web class-name theme, which native fields don't use.

---

## Validation

The entire validation system is shared via `forms-core`. Validation functions, schemas (Zod or any Standard Schema validator, on a field or on `NativeForm`), cross-field validation, validation groups, and async validation all work identically on native. The built-in email and phone format checks are web-only: on native, add a `schema` such as `z.email()` if you need one.

```tsx
FormFieldClass.email('email', {
  label: 'Email',
  required: true,
  validate: async (value) => {
    const exists = await checkEmail(value)
    return exists ? 'Email taken' : true
  },
})
```

This field definition works on both web and native without modification.

---

## Conditional logic

All conditional properties work on native:

```tsx
FormFieldClass.text('companyName', {
  label: 'Company',
  showWhen: (v) => v.accountType === 'business',
  requiredWhen: (v) => v.accountType === 'business',
  disabledWhen: (v) => v.isLocked,
})
```
