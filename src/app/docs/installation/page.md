---
title: Installation
nextjs:
  metadata:
    description: Install @nestledjs/forms for React web or @nestledjs/forms-native for React Native and start building type-safe forms in minutes.
---

Get Nestled Forms installed and running in your React or React Native project. {% .lead %}

---

## Web forms (@nestledjs/forms)

### Prerequisites

- React 18+ or React 19 (`react` and `react-dom` peer range `>=18.0.0`)
- A package manager (npm, pnpm, or yarn)

### Install

Install the package together with its peer dependencies, so your app and the form packages share one copy of each:

```shell
npm install @nestledjs/forms react react-dom react-hook-form zod@^4.6.6 dayjs
# or
pnpm add @nestledjs/forms react react-dom react-hook-form zod@^4.6.6 dayjs
```

### Peer dependencies

| Peer                 | Range                | Required                                         |
| -------------------- | -------------------- | ------------------------------------------------ |
| `react`, `react-dom` | `>=18.0.0`           | Yes                                              |
| `react-hook-form`    | `^7.0.0`             | Yes                                              |
| `zod`                | `^3.0.0 \|\| ^4.0.0` | Yes — see below                                  |
| `dayjs`              | `^1.11.0`            | Yes (date formatting in `@nestledjs/forms-core`) |
| `@mdxeditor/editor`  | `^3.39.1`            | Only for the markdown editor field               |
| `@apollo/client`     | `^3.0.0 \|\| ^4.0.0` | Only for `@nestledjs/forms/apollo`               |

{% callout type="warning" title="Which Zod" %}
Both Zod majors are accepted, but install **Zod 4.6.6 or later**. Zod 3 still works, but it is no longer tested in CI and is discouraged: every Zod release below 4.6.6, all of Zod 3 included, is affected by advisory [GHSA-mrhx-c7xc-m3w5](https://github.com/advisories/GHSA-mrhx-c7xc-m3w5), and no Zod 3 release is patched. `zod` is required even if you validate with Valibot, ArkType or nothing at all, because the packages' types refer to it.
{% /callout %}

`@hookform/resolvers` is not needed: the form-level resolver is built in. If you are upgrading from 0.9, see the [0.10.0 migration steps](/docs/changelog#migration-from-0-9-x).

### Basic setup

No additional configuration is required. Import and use the form components directly:

```tsx
import { Form, FormFieldClass } from '@nestledjs/forms'

export function MyForm() {
  return (
    <Form
      id="my-form"
      fields={[FormFieldClass.text('name', { label: 'Name', required: true })]}
      submit={(values) => console.log(values)}
    >
      <button type="submit">Submit</button>
    </Form>
  )
}
```

### Subpath exports

Optional features live behind subpath exports so the main bundle stays small (the 0.8.0 split took it from ~414 KB to ~114 KB, and 0.10.0 trimmed `index.js` to about 89 KB):

| Subpath                     | Exports                                        | Purpose                                    |
| --------------------------- | ---------------------------------------------- | ------------------------------------------ |
| `@nestledjs/forms/apollo`   | `ApolloSearchProvider`, `useApolloSearchQuery` | Apollo adapter for GraphQL search selects  |
| `@nestledjs/forms/phone`    | `PhoneField`                                   | Direct import of the phone field component |
| `@nestledjs/forms/markdown` | Markdown editor component                      | Direct import of the markdown editor       |

{% callout type="warning" title="Breaking change: PhoneField import moved" %}
`PhoneField` is no longer exported from `@nestledjs/forms` — import it from `@nestledjs/forms/phone` instead. Declarative usage via the `fields` array is unaffected: `PhoneField` is lazy-loaded automatically, keeping ~150 KB of libphonenumber metadata out of the main bundle.
{% /callout %}

### Optional: Markdown editor

If you plan to use the `markdownEditor` field type, install the MDX editor:

```shell
npm install @mdxeditor/editor
```

Then import its CSS in your application's entry point:

```tsx
import '@mdxeditor/editor/style.css'
```

### Optional: Apollo GraphQL search selects

If you plan to use `searchSelectApollo` or `searchSelectMultiApollo`, install Apollo Client (v3 or v4 — both are supported):

```shell
npm install @apollo/client graphql
```

Then wrap your app with `<ApolloSearchProvider>` from `@nestledjs/forms/apollo`, placed inside your existing `<ApolloProvider>`:

```tsx
import { ApolloProvider } from '@apollo/client/react'
import { ApolloSearchProvider } from '@nestledjs/forms/apollo'

export function Providers({ children }: { children: React.ReactNode }) {
  return (
    <ApolloProvider client={client}>
      <ApolloSearchProvider>{children}</ApolloSearchProvider>
    </ApolloProvider>
  )
}
```

The main `@nestledjs/forms` bundle never imports `@apollo/client` — only the `/apollo` subpath does. You can also back search selects with a different data layer entirely; see [Apollo integration → Custom adapters](/docs/apollo-integration#custom-adapters).

---

## React Native forms (@nestledjs/forms-native)

### Prerequisites

- React Native 0.72+
- React 18+
- Expo (recommended) or bare React Native

### Install

```shell
npm install @nestledjs/forms-native react react-native react-hook-form zod@^4.6.6 dayjs
# or
pnpm add @nestledjs/forms-native react react-native react-hook-form zod@^4.6.6 dayjs
# or, in an Expo app (picks native module versions that match your SDK)
npx expo install @nestledjs/forms-native react-hook-form zod dayjs
```

With `expo install`, check that the resolved `zod` is 4.6.6 or later.

### Peer dependencies

The required peers are `react` (`>=18.0.0`), `react-native` (`>=0.72.0`), `react-hook-form` (`^7.0.0`), `zod` (`^3.0.0 || ^4.0.0`, install 4.6.6 or later) and `dayjs` (`^1.11.0`). `@hookform/resolvers` is not needed.

### Optional native dependencies

Install these based on which field types you need:

```shell
# For checkbox fields (optional: they fall back to a built-in control without it)
npx expo install expo-checkbox

# For select and search-select fields
npx expo install react-native-element-dropdown

# For date, time and date-time pickers
npx expo install @react-native-community/datetimepicker

# For the markdown field's preview
npm install @ronradtke/react-native-markdown-display

# For Apollo GraphQL search selects
npm install @apollo/client graphql
```

The phone field needs no extra package on native: it is a text input with the phone keypad.

For Apollo search selects, also wrap your app with `<ApolloSearchProvider>` from `@nestledjs/forms-native/apollo` (inside your `<ApolloProvider>`), the same as on web.

### Basic setup

```tsx
import { NativeForm, FormFieldClass } from '@nestledjs/forms-native'

export function MyForm() {
  return (
    <NativeForm
      id="my-form"
      fields={[FormFieldClass.text('name', { label: 'Name', required: true })]}
      submit={(values) => console.log(values)}
    />
  )
}
```

---

## Package architecture

Nestled Forms is structured as three packages:

| Package                   | Purpose                                               | Depends on   |
| ------------------------- | ----------------------------------------------------- | ------------ |
| `@nestledjs/forms-core`   | Shared types, `FormFieldClass`, validation, utilities | —            |
| `@nestledjs/forms`        | Web React components, Tailwind theme                  | `forms-core` |
| `@nestledjs/forms-native` | React Native components, native theme                 | `forms-core` |

You never need to install `@nestledjs/forms-core` directly — it's included as a dependency of both `@nestledjs/forms` and `@nestledjs/forms-native`. All exports from `forms-core` (like `FormFieldClass`, types, hooks) are re-exported from both platform packages.

All three packages expose the Apollo adapter under an `/apollo` subpath (`@nestledjs/forms/apollo`, `@nestledjs/forms-native/apollo`, `@nestledjs/forms-core/apollo`), so `@apollo/client` is only pulled in where you explicitly import it.

---

## TypeScript

Nestled Forms is written in TypeScript and ships with full type definitions. No additional `@types` packages are needed.

The `Form` component accepts a generic type parameter for type-safe form values:

```tsx
interface SignupValues {
  name: string
  email: string
  role: string
}

;<Form<SignupValues>
  id="signup"
  fields={fields}
  submit={(values) => {
    // values is typed as SignupValues
    console.log(values.name, values.email, values.role)
  }}
>
  <button type="submit">Submit</button>
</Form>
```

---

## Verify installation

Create a simple form to verify everything is working:

```tsx
import { Form, FormFieldClass } from '@nestledjs/forms'

const fields = [
  FormFieldClass.text('greeting', {
    label: 'Say hello',
    placeholder: 'Type something...',
    required: true,
  }),
]

export function TestForm() {
  return (
    <Form
      id="test"
      fields={fields}
      submit={(values) => alert(`Hello, ${values.greeting}!`)}
    >
      <button type="submit">Submit</button>
    </Form>
  )
}
```

If the form renders with a labeled text input and submits correctly, you're ready to go.
