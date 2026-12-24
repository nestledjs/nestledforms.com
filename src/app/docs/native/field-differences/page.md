---
title: Field differences
nextjs:
  metadata:
    description: How Nestled Forms native fields differ from their web counterparts — component mappings, styling, and platform-specific behavior.
---

How native form fields differ from their web counterparts — component mappings, styling, and platform-specific behavior. {% .lead %}

---

## Text inputs

Native text fields use React Native's `TextInput` component instead of HTML `<input>` elements.

| Web                       | Native                                     |
| ------------------------- | ------------------------------------------ |
| `<input type="text">`     | `<TextInput>`                              |
| `<input type="email">`    | `<TextInput keyboardType="email-address">` |
| `<input type="password">` | `<TextInput secureTextEntry>`              |
| `<input type="url">`      | `<TextInput keyboardType="url">`           |
| `<textarea>`              | `<TextInput multiline>`                    |

### Keyboard types

Native text fields automatically set the appropriate `keyboardType`:

| Field type | Keyboard type   |
| ---------- | --------------- |
| `text`     | `default`       |
| `email`    | `email-address` |
| `url`      | `url`           |
| `phone`    | `phone-pad`     |
| `number`   | `numeric`       |
| `currency` | `decimal-pad`   |

---

## Select and dropdown fields

Web uses native HTML `<select>` elements or custom dropdowns. Native uses `react-native-element-dropdown` for a consistent cross-platform dropdown experience.

### Behavior differences

- **Web**: Opens a native browser dropdown or a custom styled dropdown
- **Native**: Opens a bottom sheet or modal with a scrollable list

### Search selects

On native, search selects use `react-native-element-dropdown`'s built-in search functionality. The search input appears at the top of the dropdown modal.

---

## Checkbox fields

Web uses HTML `<input type="checkbox">`. Native uses `expo-checkbox`.

```shell
npx expo install expo-checkbox
```

The `Switch` field uses React Native's built-in `Switch` component on both platforms — no additional dependency needed.

---

## Date and time pickers

Web renders standard HTML date/time inputs or a custom date picker component. Native uses `@react-native-community/datetimepicker`.

### Platform behavior

| Platform    | Behavior                    |
| ----------- | --------------------------- |
| **iOS**     | Inline spinner-style picker |
| **Android** | Modal dialog picker         |

```shell
npm install @react-native-community/datetimepicker
```

---

## Phone input

Web renders a phone input that checks the number's format, with an optional country selector (`showCountrySelect`). Native renders a plain text input with the phone keypad: `showCountrySelect` is not supported and there is no built-in format check. For a country picker on native, use a `custom` field wrapping a phone input library of your choice.

---

## Markdown editor

The markdown editor behaves differently on each platform:

| Platform   | Behavior                                                                                                 |
| ---------- | -------------------------------------------------------------------------------------------------------- |
| **Web**    | Full MDX Editor with toolbar, live preview, and image upload                                             |
| **Native** | Text input for markdown with a small toolbar, and `@ronradtke/react-native-markdown-display` for preview |

The web markdown editor is significantly more feature-rich. On native, consider using a `textArea` field for simple rich text needs.

---

## Theming differences

### Web theme

The web theme (`tailwindTheme`) uses Tailwind CSS class strings, grouped by section:

```tsx
const tailwindTheme = {
  global: {
    input:
      'border border-gray-300 rounded-md shadow-sm placeholder-gray-400 focus:outline-none focus:ring-sky-300 focus:border-sky-300',
    error: '!border-red-600 !focus:border-red-600',
    // ...
  },
  label: {
    base: 'block text-sm font-medium text-gray-700 mb-1',
    requiredIndicator: 'text-red-500 ml-1',
  },
  textField: {
    input: 'block w-full px-3 py-2 sm:text-sm min-h-[2.5rem]',
    // ...
  },
  // ...
}
```

### Native theme

The native theme (`defaultNativeTheme`, typed `NativeTheme`) uses the same kind of sections, each built with `StyleSheet.create`:

```tsx
const defaultNativeTheme = {
  global: StyleSheet.create({
    input: {
      borderWidth: 1,
      borderColor: '#d1d5db',
      borderRadius: 8,
      paddingHorizontal: 12,
      paddingVertical: 10,
      fontSize: 16,
      color: '#111827',
      backgroundColor: '#ffffff',
    },
    // ...
  }),
  label: StyleSheet.create({
    base: {
      fontSize: 14,
      fontWeight: '500',
      color: '#374151',
      marginBottom: 4,
    },
    requiredIndicator: { color: '#dc2626', fontSize: 14 },
  }),
  // textField, emailField, selectField, ...
}
```

### Custom native themes

Pass overrides with the `nativeTheme` prop. Each style you provide is merged over the default style with the same section and key:

```tsx
import { NativeForm } from '@nestledjs/forms-native'

const myTheme = {
  textField: {
    input: {
      borderColor: '#6366F1',
      borderRadius: 12,
    },
  },
  label: {
    base: {
      color: '#1E1B4B',
      fontWeight: '600',
    },
  },
}

<NativeForm id="form" fields={fields} submit={save} nativeTheme={myTheme} />
```

`createFinalNativeTheme(overrides)` returns the resolved theme, and `useNativeTheme()` reads it inside custom components.

---

## Feature parity table

| Feature                        | Web               | Native           |
| ------------------------------ | ----------------- | ---------------- |
| All 24+ field types            | Yes               | Yes              |
| Declarative API                | Yes               | Yes              |
| Imperative API                 | Yes               | Yes              |
| Conditional logic              | Yes               | Yes              |
| Validation (sync/async/schema) | Yes               | Yes              |
| Cross-field validation         | Yes               | Yes              |
| Validation groups              | Yes               | Yes              |
| Read-only mode                 | Yes               | Yes              |
| Custom themes                  | Yes (CSS classes) | Yes (StyleSheet) |
| Apollo search selects          | Yes               | Yes              |
| Markdown editor (full)         | Yes               | Limited          |
| Custom field components        | Yes               | Yes              |
| Form context hooks             | Yes               | Yes              |
| submitTransform                | Yes               | Yes              |

---

## Sharing field definitions

The recommended pattern for cross-platform apps is to define fields in a shared module:

```tsx
// packages/shared/src/form-fields.ts
import { FormFieldClass } from '@nestledjs/forms-core'

export const profileFields = [
  FormFieldClass.text('displayName', {
    label: 'Display Name',
    required: true,
    validate: (v) => v.length >= 2 || 'Too short',
  }),
  FormFieldClass.email('email', {
    label: 'Email',
    required: true,
  }),
  FormFieldClass.phone('phone', {
    label: 'Phone',
  }),
  FormFieldClass.select('timezone', {
    label: 'Timezone',
    options: timezones,
  }),
]
```

Then import in each platform:

```tsx
// apps/web/src/ProfileForm.tsx
import { Form } from '@nestledjs/forms'
import { profileFields } from '@shared/form-fields'

// apps/mobile/src/ProfileForm.tsx
import { NativeForm } from '@nestledjs/forms-native'
import { profileFields } from '@shared/form-fields'
```

The field definitions are 100% portable. Only the rendering component changes.
