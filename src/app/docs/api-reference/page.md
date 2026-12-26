---
title: API reference
nextjs:
  metadata:
    description: Complete reference for all exports from @nestledjs/forms, @nestledjs/forms-native, and @nestledjs/forms-core.
---

Complete reference for all exports from `@nestledjs/forms`, `@nestledjs/forms-native`, and `@nestledjs/forms-core`. {% .lead %}

---

## Components

### Form (web)

```tsx
import { Form } from '@nestledjs/forms'
```

| Prop                        | Type                                      | Required | Description                                                       |
| --------------------------- | ----------------------------------------- | -------- | ----------------------------------------------------------------- |
| `id`                        | `string`                                  | Yes      | Unique form identifier                                            |
| `fields`                    | `(FormField \| null)[]`                   | No       | Declarative field definitions                                     |
| `submit`                    | `(values: T) => void \| Promise<unknown>` | Yes      | Submit handler                                                    |
| `defaultValues`             | `DefaultValues<T>`                        | No       | Pre-fill form values; a changed object resets the form            |
| `className`                 | `string`                                  | No       | Class on the `<form>` element                                     |
| `readOnly`                  | `boolean`                                 | No       | Make all fields read-only                                         |
| `readOnlyStyle`             | `'value' \| 'disabled'`                   | No       | Render read-only fields as text (default) or disabled input       |
| `theme`                     | `Partial<FormTheme>`                      | No       | Theme overrides, layered over `tailwindTheme`                     |
| `labelDisplay`              | `'all' \| 'default' \| 'none'`            | No       | Label visibility (default hides checkbox labels)                  |
| `strings`                   | `Partial<FormStrings>`                    | No       | Localized UI strings ([Localization](/docs/localization))         |
| `schema`                    | `FormSchema`                              | No       | Form-level schema: Zod or any Standard Schema validator           |
| `validationGroup`           | `string`                                  | No       | Validate only fields in this group                                |
| `validationGroups`          | `string[]`                                | No       | All validation groups in the form                                 |
| `skipHiddenFieldValidation` | `boolean`                                 | No       | Skip validation for fields hidden by `showWhen` (default `false`) |
| `children`                  | `ReactNode`                               | No       | Submit buttons, imperative fields, etc.                           |

Validation timing is fixed: on blur and on submit, then on every change once a submit has failed.

`skipHiddenFieldValidation` (since 0.11.0) is opt-in. When set, a field whose `showWhen` currently returns `false` gets no `required`, `requiredWhen`, `schema`, `validate` or `validateWithForm` error, errors the form-level `schema` reports at or under its key are dropped, and it never blocks submit; it is validated again once shown. Hidden values are still submitted. See [Validation of hidden fields](/docs/conditional-logic#validation-of-hidden-fields).

### NativeForm (React Native)

```tsx
import { NativeForm } from '@nestledjs/forms-native'
```

Same props as `Form`, rendered with React Native components, except that the theme prop is `nativeTheme` (`DeepPartial<NativeTheme>`) and there is an extra `style` prop for the container.

### RenderFormField

```tsx
import { RenderFormField } from '@nestledjs/forms'
```

| Prop                | Type                    | Required | Description                            |
| ------------------- | ----------------------- | -------- | -------------------------------------- |
| `field`             | `FormField`             | Yes      | Field definition from `FormFieldClass` |
| `formReadOnly`      | `boolean`               | No       | Render the field read-only             |
| `formReadOnlyStyle` | `'value' \| 'disabled'` | No       | Read-only rendering style              |
| `className`         | `string`                | No       | Class on the field wrapper             |

A `RenderFormField` subscribes to its own error, so its message shows even under your own `FormContext.Provider`. `required` and the other field rules are enforced by the resolver `<Form>` builds; when you call `useForm` yourself, pass `buildFieldsResolver({ fields })` as the resolver.

### ApolloSearchProvider

```tsx
import { ApolloSearchProvider } from '@nestledjs/forms/apollo'
// or '@nestledjs/forms-native/apollo' / '@nestledjs/forms-core/apollo'
```

Enables `searchSelectApollo` and `searchSelectMultiApollo` fields. Place inside your existing `<ApolloProvider>`. Works with `@apollo/client` v3 and v4. The `/apollo` subpath is the only entry point that imports `@apollo/client`.

| Prop       | Type        | Required | Description           |
| ---------- | ----------- | -------- | --------------------- |
| `children` | `ReactNode` | Yes      | Your app or form tree |

### SearchQueryProvider

```tsx
import { SearchQueryProvider } from '@nestledjs/forms-core'
```

Backs Apollo search select fields with a custom data layer (urql, TanStack Query, fetch) instead of Apollo Client.

| Prop             | Type             | Required | Description                             |
| ---------------- | ---------------- | -------- | --------------------------------------- |
| `useSearchQuery` | `UseSearchQuery` | Yes      | Hook that executes the field's document |
| `children`       | `ReactNode`      | Yes      | Your app or form tree                   |

### PhoneField

```tsx
import { PhoneField } from '@nestledjs/forms/phone'
```

Direct import of the phone field component. It lives on its own subpath (no longer exported from `@nestledjs/forms`) to keep libphonenumber's ~150 KB metadata out of the main bundle; declarative usage via `FormFieldClass.phone()` lazy-loads it automatically.

---

## FormFieldClass factory methods

```tsx
import { FormFieldClass } from '@nestledjs/forms'
```

All methods follow the signature: `FormFieldClass.method(key: string, options?: Options)`

There is no `radio` or `timePicker` factory: define those fields as plain objects, for example `{ key: 'plan', type: FormFieldType.Radio, options: { label: 'Plan', radioOptions: [...] } }` and `{ key: 'opensAt', type: FormFieldType.TimePicker, options: { label: 'Opens at' } }`.

### Text input fields

| Method                                   | Description                    |
| ---------------------------------------- | ------------------------------ |
| `FormFieldClass.text(key, options?)`     | Single-line text input         |
| `FormFieldClass.textArea(key, options?)` | Multi-line text input          |
| `FormFieldClass.email(key, options?)`    | Email input with validation    |
| `FormFieldClass.password(key, options?)` | Masked password input          |
| `FormFieldClass.url(key, options?)`      | URL input with validation      |
| `FormFieldClass.phone(key, options?)`    | Phone number with country code |

### Numeric fields

| Method                                   | Description                     |
| ---------------------------------------- | ------------------------------- |
| `FormFieldClass.number(key, options?)`   | Numeric input with min/max/step |
| `FormFieldClass.currency(key, options?)` | Currency input with formatting  |

### Selection fields

| Method                                        | Description                 |
| --------------------------------------------- | --------------------------- |
| `FormFieldClass.select(key, options?)`        | Single-select dropdown      |
| `FormFieldClass.multiSelect(key, options?)`   | Multi-select dropdown       |
| `FormFieldClass.enumSelect(key, options?)`    | Select from TypeScript enum |
| `FormFieldClass.checkboxGroup(key, options?)` | Checkbox group              |

### Search select fields

| Method                                                  | Description                  |
| ------------------------------------------------------- | ---------------------------- |
| `FormFieldClass.searchSelect(key, options?)`            | Searchable single-select     |
| `FormFieldClass.searchSelectApollo(key, options?)`      | Apollo GraphQL single-select |
| `FormFieldClass.searchSelectMulti(key, options?)`       | Searchable multi-select      |
| `FormFieldClass.searchSelectMultiApollo(key, options?)` | Apollo GraphQL multi-select  |

### Boolean fields

| Method                                         | Description            |
| ---------------------------------------------- | ---------------------- |
| `FormFieldClass.checkbox(key, options?)`       | Standard checkbox      |
| `FormFieldClass.switch(key, options?)`         | Toggle switch          |
| `FormFieldClass.customCheckbox(key, options?)` | Custom-styled checkbox |

### Date & time fields

| Method                                         | Description          |
| ---------------------------------------------- | -------------------- |
| `FormFieldClass.datePicker(key, options?)`     | Date picker          |
| `FormFieldClass.dateTimePicker(key, options?)` | Date and time picker |

### Utility fields

| Method                                                                       | Description                               |
| ---------------------------------------------------------------------------- | ----------------------------------------- |
| `FormFieldClass.markdownEditor(key, options?)`                               | Rich text markdown editor                 |
| `FormFieldClass.markdownEditorWithImages(key, imageUploadHandler, options?)` | Markdown editor with image upload enabled |
| `FormFieldClass.content(key, options?)`                                      | Display-only content                      |
| `FormFieldClass.custom(key, options?)`                                       | Custom component field                    |
| `FormFieldClass.button(key, options?)`                                       | Action button                             |

---

## Shared field options

All field types accept these options:

```tsx
interface BaseFieldOptions {
  // Display
  label?: string
  helpText?: string
  hidden?: boolean

  // State
  required?: boolean
  disabled?: boolean
  readOnly?: boolean
  readOnlyStyle?: 'value' | 'disabled'
  defaultValue?: any

  // Conditional logic
  showWhen?: (formValues: Record<string, any>) => boolean
  requiredWhen?: (formValues: Record<string, any>) => boolean
  disabledWhen?: (formValues: Record<string, any>) => boolean
  validateWhen?: (formValues: Record<string, any>) => boolean

  // Validation
  schema?: FormSchema // Zod, Valibot, ArkType or any Standard Schema validator
  validateWithForm?: (
    value: any,
    formValues: any,
  ) => string | boolean | Promise<string | boolean>
  validationDependencies?: string[] // changes to these fields also re-validate this one
  validationGroup?: string
  errorMessages?: {
    required?: string
    invalid?: string
    [issueCode: string]: string | undefined
  }

  // Layout
  wrapperClassName?: string
  layout?: 'horizontal' | 'vertical'
  customWrapper?: (children: React.ReactNode) => React.ReactElement

  // Transform
  submitTransform?: (value: any) => unknown
}

// Input fields (text, email, password, url, phone, number, currency) add:
interface InputFieldOptions extends BaseFieldOptions {
  placeholder?: string
  validate?: (value: any) => string | boolean | Promise<string | boolean>
}
```

`schema` was typed as Zod's `ZodTypeAny` before 0.10.0. Code that reads it back and calls Zod methods on it needs a cast; `AnyZodSchema` is exported for that.

---

## Hooks

### useFormContext

```tsx
import { useFormContext } from '@nestledjs/forms'

const form = useFormContext()
// react-hook-form's UseFormReturn:
// form.formState, form.getValues, form.setValue,
// form.setError(name, { type, message }), form.reset, form.trigger, form.control, ...
```

Throws when used outside a `Form`.

### useFormValue

Reactively read a single field's value from any component inside `<Form>`.

```tsx
import { useFormValue } from '@nestledjs/forms'

function Mirror() {
  const answer = useFormValue<string>('answer')
  return <p>You picked: {answer}</p>
}
```

{% callout type="warning" title="Don't use form.watch() to read during render" %}
`form.watch(name)` compiles, returns the right value on first render, and then
silently never updates — no error, no warning, no type error. It re-renders only the
component that owns `useForm()`, which is `<Form>` itself; `<Form>` passes `children`
straight through, so React reuses that element reference and skips reconciling the
subtree. Use `useFormValue` instead. The callback form, `form.watch(cb)`, is fine.
{% /callout %}

### useFormValues

The whole-form counterpart. Re-renders on any change, so prefer `useFormValue` when you
only need one field.

```tsx
import { useFormValues } from '@nestledjs/forms'

const values = useFormValues()
```

### useFieldError

One field's error, subscribed to that field alone. Works for dotted keys and under your own `FormContext.Provider`. Added in 0.9.1.

```tsx
import { useFieldError } from '@nestledjs/forms'

const { error, errorMessage } = useFieldError('address.city')
// error: FieldError | undefined; errorMessage: string | null
```

### useValidationDependencies

```tsx
import { useValidationDependencies, useFormContext } from '@nestledjs/forms'

const form = useFormContext()
useValidationDependencies(form, fields) // fields: the FormField definitions you render
```

Implements `validationDependencies` (since 0.11.0): when a field named in another field's `validationDependencies` changes, that dependent field is re-validated with `form.trigger`. A dependent is only re-validated once it has been touched or changed, already shows an error, or the form has been submitted. `<Form>` and `<NativeForm>` call it for their `fields` prop; call it yourself only for fields rendered as children. Also exported from `@nestledjs/forms-core` and `@nestledjs/forms-native`.

### useWatch

react-hook-form's primitive, re-exported so you subscribe through the same instance
`<Form>` uses. `react-hook-form` is a peer dependency — under pnpm's isolated
`node_modules` an app that doesn't depend on it directly cannot resolve it, and adding
it risks a second copy with a mismatched version.

```tsx
import { useWatch, useFormContext } from '@nestledjs/forms'

const form = useFormContext()
const answer = useWatch({ control: form.control, name: 'answer' })
```

### useFormConfig

```tsx
import { useFormConfig } from '@nestledjs/forms'

const {
  labelDisplay, // 'all' | 'default' | 'none'
  strings, // FormStrings, resolved over the English defaults
} = useFormConfig()
```

### useFormTheme

```tsx
import { useFormTheme } from '@nestledjs/forms'

const theme = useFormTheme()
// The resolved FormTheme, by section: theme.textField.input, theme.label.base, ...
```

### useNativeFormSubmit

```tsx
import { useNativeFormSubmit } from '@nestledjs/forms-native'

const submitForm = useNativeFormSubmit()
// (() => Promise<void>) | null — null outside a NativeForm

<Pressable onPress={() => submitForm?.()} />
```

Returns `NativeForm`'s submit trigger for custom submit buttons: runs validation, applies each field's `submitTransform`, then calls the form's `submit` prop.

### useApolloSearchQuery

```tsx
import { useApolloSearchQuery } from '@nestledjs/forms/apollo'
```

The Apollo implementation of `UseSearchQuery` used by `ApolloSearchProvider`. Useful as a reference when writing a custom adapter.

---

## Theme utilities

### tailwindTheme

```tsx
import { tailwindTheme } from '@nestledjs/forms'
```

The default Tailwind CSS theme. Applied automatically unless you provide a custom theme.

### createCustomTheme

```tsx
import { createCustomTheme } from '@nestledjs/forms'

const theme = createCustomTheme({
  textField: { input: 'custom-input-classes' },
  label: { base: 'custom-label-classes' },
})
// Layers over tailwindTheme, section by section — only override what you need
```

### createFinalTheme

```tsx
import { createFinalTheme } from '@nestledjs/forms'

const theme = createFinalTheme(overrides)
// Layers overrides over tailwindTheme, then merges the `global` section into each field section
```

This is what `Form` does with its `theme` prop.

### themeReference

```tsx
import { themeReference } from '@nestledjs/forms'
// The default tailwindTheme object, for browsing every section and class name
```

### generateThemeTemplate

```tsx
import { generateThemeTemplate } from '@nestledjs/forms'
// Returns a JSON string of the full theme shape with every class name set to ''
```

---

## Types

### FormField

```tsx
import type { FormField } from '@nestledjs/forms'
// Union type of all possible field definitions
```

### FormFieldType

```tsx
import { FormFieldType } from '@nestledjs/forms'
// Enum of all field type identifiers
```

### FormTheme

```tsx
import type { FormTheme } from '@nestledjs/forms'
// Type of the complete, resolved theme object
```

### Theme helpers (forms-core)

```tsx
import {
  createDefaultFormTheme, // A fresh, complete theme with every class name ''
  defaultFormTheme, // The shared default (treat as read-only)
  resolveFormTheme, // Fill out a partial theme into a complete FormTheme
  FormThemeSchema, // Only .parse() and .safeParse() since 0.10.0
} from '@nestledjs/forms'
```

`resolveFormTheme(partial)` drops unknown sections and keys, defaults absent class names to `''`, and throws an `Error` naming the path when a class name has the wrong type. Added in 0.10.0, replacing `FormThemeSchema.extend()` / `.partial()`.

### FormSchema

```tsx
import type { FormSchema, StandardSchemaV1 } from '@nestledjs/forms'
// What `schema` accepts: any Standard Schema v1 validator, or an older Zod 3 schema
```

### FormProps

```tsx
import type { FormProps } from '@nestledjs/forms'
// Props interface for the Form component
```

### UseSearchQuery

```tsx
import type { UseSearchQuery } from '@nestledjs/forms-core'

type UseSearchQuery = <TData = any>(
  document: DocumentNode | TypedDocumentNode<TData>,
  options?: { variables?: Record<string, unknown> },
) => {
  data: TData | undefined
  loading: boolean
  refetch: (variables?: Record<string, unknown>) => Promise<{ data?: TData }>
}
```

The hook contract for custom search query adapters passed to `SearchQueryProvider`. The returned `data` must be referentially stable between renders unless the result changed.

---

## Validation utilities

```tsx
import {
  createFieldValidation, // Create a validation function for a field
  createFormResolver, // Create a form-level resolver
  buildFieldsResolver, // The resolver <Form> builds: { schema?, fields, validationGroup? }
  standardSchemaResolver, // react-hook-form resolver for a form-level schema
  validateSchema, // Run any supported schema against a value
  validateGroup, // validateGroup(form, group, fields) => Promise<boolean>
  FORM_ERROR_KEY, // errors key for schema issues that have no path
} from '@nestledjs/forms'
```

If you call `useForm` yourself, pass `standardSchemaResolver(schema)` or `buildFieldsResolver({ schema, fields })` as its `resolver`. `@hookform/resolvers` is not needed.

### Skipping hidden fields in a resolver

Since 0.11.0 the resolver builders take the option behind `<Form skipHiddenFieldValidation>`. Default `false`.

```tsx
import { buildFieldsResolver, createFormResolver } from '@nestledjs/forms'
import type { FormResolverOptions } from '@nestledjs/forms'

buildFieldsResolver({ schema, fields, validationGroup, skipHiddenFields: true })

// FormResolverOptions is a new optional last argument
createFormResolver(
  schema,
  fields,
  currentValidationGroup,
  defaultRequiredMessage,
  {
    skipHiddenFields: true,
  },
)

interface FormResolverOptions {
  skipHiddenFields?: boolean
}
```

With `skipHiddenFields: true`, a field whose `showWhen` currently returns `false` is not validated, and errors the form-level schema reports at or under its key are dropped, so it never blocks submit. It is validated again as soon as `showWhen` returns `true`. Hidden values are still submitted. `shouldValidateField(field, formValues, currentValidationGroup, skipHiddenFields)` takes the same flag as an optional fourth argument.

---

## Submit transform utilities

```tsx
import {
  singleSelectSubmitTransform, // Option object → ID string
  multiSelectSubmitTransform, // Option objects → ID string array
  resolveSubmitTransform, // Field's explicit transform, or its per-type default
} from '@nestledjs/forms-core'
```

Applied automatically at submit time for `searchSelectApollo`, `searchSelectMultiApollo`, `multiSelect`, and `searchSelectMulti` fields. An explicit `submitTransform` on the field always wins. Still re-exported from their previous locations.

---

## Currency utilities

```tsx
import {
  CURRENCY_CONFIGS, // Record of every supported currency's configuration
  getCurrencyConfig, // Config for a currency code
  getCurrencyOptions, // Select options for every currency
  formatCurrency, // formatCurrency(value, config, { showSymbol?, showCode?, includeDecimals? })
  parseCurrency, // Parse a formatted string back to a number
} from '@nestledjs/forms'
```

---

## Date/time utilities

```tsx
import {
  formatDateFromDateTime, // Format the date part of a date/time string
  formatDateTimeFromValue, // Format a date/time string for display
} from '@nestledjs/forms'
```

Timezone-safe helpers for converting between `Date` objects and local date strings (used internally by the date pickers to avoid cross-timezone date corruption):

```tsx
import {
  parseLocalDate, // 'YYYY-MM-DD' string → Date in local time
  formatLocalDate, // Date → 'YYYY-MM-DD' string in local time
  parseLocalDateTime, // 'YYYY-MM-DDTHH:mm' string → Date in local time
  formatLocalDateTime, // Date → 'YYYY-MM-DDTHH:mm' string in local time
} from '@nestledjs/forms-core'
```
