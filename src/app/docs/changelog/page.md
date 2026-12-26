---
title: Changelog
nextjs:
  metadata:
    description: Release notes for the @nestledjs form packages — breaking changes, new features, and fixes, versioned together across forms-core, forms, and forms-native.
---

Release notes for the `@nestledjs` form packages. The three packages — `@nestledjs/forms-core`, `@nestledjs/forms`, and `@nestledjs/forms-native` — are versioned together. {% .lead %}

---

## 0.11.0

Released 2026-12-26. All three packages; `@nestledjs/forms` and `@nestledjs/forms-native` pin `@nestledjs/forms-core` 0.11.0. No dependency or peer range changes, and existing forms behave as before unless they set the new options. This is a minor bump on 0.x, so a `^0.10.x` range does not pick it up.

### New features

- **`validationDependencies` now works.** The option was declared but nothing read it. A field that lists other fields in `validationDependencies` is now re-validated when any of them changes, so a "Passwords must match" error on `confirmPassword` (with `validationDependencies: ['password']`) clears as soon as the user fixes `password`. The extra re-validation only happens once the dependent field has been touched or changed, already shows an error, or the form has been submitted, so an untouched confirm field shows no error while the password is typed. It applies to `<Form fields>` and `<NativeForm fields>`; fields rendered as children can call the new `useValidationDependencies(form, fields)` hook. See [validationDependencies](/docs/validation#validation-dependencies).
- **Opt-in: skip validation for hidden fields.** New `skipHiddenFieldValidation` prop on `<Form>` and `<NativeForm>` (default `false`). When set, a field whose `showWhen` returns `false` gets no `required`, `requiredWhen`, `schema`, `validate` or `validateWithForm` error, errors the form-level `schema` reports at or under its key are dropped, and it never blocks submit; it is validated again once shown. Hidden values are still submitted. `buildFieldsResolver` takes `skipHiddenFields`, `createFormResolver` takes `{ skipHiddenFields }` as a new optional last argument (`FormResolverOptions`), and `shouldValidateField` takes it as an optional fourth argument. See [Validation of hidden fields](/docs/conditional-logic#validation-of-hidden-fields).

{% callout type="warning" title="Forms that already set validationDependencies" %}
The option used to do nothing. Dependent fields now re-validate — and show or clear errors — when a field they list changes. The option adds re-validation; it does not limit it. The field still validates on its own changes and on submit.
{% /callout %}

### Fixes

- **A failed Apollo search no longer becomes an unhandled promise rejection.** `SearchSelectApollo` and `SearchSelectMultiApollo` (web and native) called `refetch` without handling its rejection. A network or GraphQL error is now caught: the field keeps its current options and stays usable, and the error is logged with `console.warn`, as `loadOptions` failures already are.

---

## 0.10.1

Released 2026-12-06. `@nestledjs/forms` only: it still pins `@nestledjs/forms-core` 0.10.0, and `@nestledjs/forms-core` and `@nestledjs/forms-native` stay at 0.10.0. No API, dependency or peer range changes.

### Fixes

- **Email fields check the address format by default.** An email field with no rules of its own used to accept any text, so `foo` or `a@` submitted with no error (the form sets `noValidate`, so the browser's own check never ran). It now uses the same pattern as Zod 4's `z.email()` and shows "Please enter a valid email address". Set `errorMessages.invalid_format` to change the message (Zod 3 uses `invalid_string`). An empty optional field still passes.
- A field's own `validate` replaces the built-in check, as it does for the phone field, so `validate: () => true` accepts any text. A field `schema` also replaces it: include `z.email()` in that schema to keep the format check.

{% callout type="warning" title="Can reject values you accepted before" %}
A username or other non-address text entered in a field typed as email now fails validation. The check also doesn't run when `<Form>` has a form-level `schema` and no field declares `required`, `requiredWhen`, `schema`, `validate` or `validateWithForm`; in that setup, put `z.email()` in the form schema.
{% /callout %}

---

## 0.10.0

Released 2026-12-03. Zod 4 support and Standard Schema validation across all three packages. `@nestledjs/forms` and `@nestledjs/forms-native` pin `@nestledjs/forms-core` 0.10.0. This is a minor bump on 0.x, so a `^0.9.x` range does not pick it up.

### Breaking changes

{% callout type="warning" title="FormThemeSchema is no longer a Zod schema" %}
Only `.parse()` and `.safeParse()` remain. `.extend()`, `.shape`, `.partial()` and passing it to a form resolver are gone. Use the `FormTheme` type for the resolved theme and `resolveFormTheme(partial)` to fill out a partial theme. `.parse()` on a malformed theme now throws a plain `Error` naming the failing path rather than a `ZodError`.
{% /callout %}

### Changes

- **`zod` peer range is `^3.0.0 || ^4.0.0`.** Install Zod 4.6.6 or later, which clears advisory GHSA-mrhx-c7xc-m3w5. Zod 3 still works but is no longer tested in CI and is discouraged: no Zod 3 release is patched.
- **`@hookform/resolvers` is no longer a peer.** The form-level resolver is built in. It is safe to leave installed.
- **`dayjs` is a required peer** (`^1.11.0`). `@nestledjs/forms-core` always imported it, but it was marked optional, so an app without it failed at import.
- **`schema` is typed `FormSchema`**, not Zod's `ZodTypeAny`, on fields and on `<Form>`. Passing a Zod schema compiles as before; code that reads a schema back off a field's options and calls Zod methods on it needs a cast (`AnyZodSchema` is exported for that).

### New features

- **`schema` accepts any Standard Schema validator** — Zod, Valibot, ArkType or any other [Standard Schema v1](https://standardschema.dev) validator — on a field and on `Form` / `NativeForm`. See [Validation](/docs/validation).
- **New schema exports** from all three packages: the `FormSchema` and `StandardSchemaV1` types, `standardSchemaResolver` (the resolver `<Form>` uses for a form-level schema), `validateSchema` and `FORM_ERROR_KEY`.
- **New theme helpers:** `createDefaultFormTheme()`, `defaultFormTheme` and `resolveFormTheme(partial)`, exported from `@nestledjs/forms-core` and re-exported by `@nestledjs/forms`.

### Fixes & hardening

- The default theme comes back complete under Zod 4 (the theme no longer uses Zod at all; default values are unchanged).
- A Zod error with no issues no longer crashes validation, and errors from a second copy of Zod in the tree no longer degrade to "Invalid value".
- An `errorMessages` override set to `''` now falls back to the schema's own message everywhere.
- A themed icon (for example `readonlyCheckedIcon`) replaces the default icon instead of being merged into it.
- Async Zod refinements run once per validation instead of twice.
- Register-time rules on nested keys (such as the phone field's format check on `address.phone`) now run on submit, and respect `validateWhen` and the active `validationGroup`.
- `lodash-es` is no longer bundled: the `@nestledjs/forms` `index.js` drops from 109,278 to 88,825 bytes.

### Migration from 0.9.x

1. Change all `@nestledjs/forms*` packages to `0.10.0` together.
2. Install Zod 4.6.6 or later (`pnpm add zod@^4.6.6`). If you key `errorMessages` on Zod issue codes, Zod 4 renamed `invalid_string` to `invalid_format` and `invalid_enum_value` to `invalid_value`.
3. Install `dayjs` if your app doesn't have it.
4. Remove `@hookform/resolvers` if nothing else in your app uses it.
5. If you call `.extend()`, `.shape` or `.partial()` on `FormThemeSchema`, or pass it to a resolver, switch to the `FormTheme` type and `resolveFormTheme(partial)`.

---

## 0.9.2

Released 2026-11-10. Toolchain release across all three packages; `@nestledjs/forms` and `@nestledjs/forms-native` pin `@nestledjs/forms-core` 0.9.2. No API changes, and no dependency or peer range changes.

### Fixes

- `CustomField` builds its wrapper outside the `try` block. Your `customField` and `customWrapper` callbacks still run inside it, and a throw from either still renders the same "Error rendering custom field" state. Same in `@nestledjs/forms` and `@nestledjs/forms-native`.

---

## 0.9.1

Released 2026-10-25. Bug-fix release across all three packages. Nothing is removed and no dependency or peer range changes; one hook is added.

### New features

- **`useFieldError(name)`** in `@nestledjs/forms-core` (re-exported by both platform packages): one field's error, subscribed to that field alone. Useful in custom field components.

### Fixes

- **Pasted, dropped and autofilled values are registered.** Values set by a password manager, browser extension or autofill no longer leave the form state empty. Text, email, password, url and textarea fields sync from native `input` and `change` events, and `<Form>` reads those fields' DOM values on submit as a last resort.
- **A blocked submit focuses the first invalid field** in document order, including controlled fields such as a required checkbox.
- **A standalone `RenderFormField` shows its validation error** under your own `FormContext.Provider` or a memoized subtree, and sets `aria-invalid`. Fixed on web and native.
- **Dotted field keys validate.** A field keyed `address.city` was always validated as empty; nested keys now validate and submit as `{ address: { city } }`.

### Migration from 0.9.0

1. If you added your own error rendering around a standalone `RenderFormField` to work around the missing message, remove it: the error now shows twice.

---

## 0.9.0

Released 2026-07-29. Minor release across all three packages; `@nestledjs/forms-core` moves to 0.9.0 after sitting at 0.8.0 through 0.8.1 and 0.8.2. Additive only — nothing changes existing behaviour or removes an API.

### New features

- **`useFormValue` / `useFormValues`** — a supported way to read form values reactively from any component inside `<Form>`. `useWatch` is re-exported too, so you subscribe through the same react-hook-form instance `<Form>` uses. See [Reading values reactively](/docs/core-concepts#reading-values-reactively).

{% callout type="warning" title="Don't use form.watch() to read during render" %}
`useFormContext()` then `form.watch(name)` compiles and returns the right value on first render, then never updates. Use `useFormValue` instead.
{% /callout %}

### Fixes & hardening

- Storybook test helpers (`storybookTestUtils.d.ts`) are no longer published in `@nestledjs/forms`.

---

## 0.8.2

Released 2026-07-28. Types-only release for `@nestledjs/forms` and `@nestledjs/forms-native`; `@nestledjs/forms-core` stays at 0.8.0. Every shipped `.js` file is byte-identical to 0.8.1.

### Fixes

- **Published type declarations no longer point outside the package.** In 0.8.1 the `.d.ts` files re-exported paths into unshipped source, so TypeScript consumers got no types from the main entry. They now import `@nestledjs/forms-core` by name.
- Emitted declarations reference `import("react").JSX.Element` instead of `import("react/jsx-runtime").JSX.Element`. This resolves on `@types/react` 18.3, so the `>=18.0.0` peer range still holds.

---

## 0.8.1

Released 2026-07-28. Bug-fix release for `@nestledjs/forms` and `@nestledjs/forms-native`; `@nestledjs/forms-core` stays at 0.8.0.

### Fixes

- **Field render paths are reactive to `setValue`.** Fields now read their value with `useWatch` instead of a one-shot `getValues`, which fixes three symptoms:
  - Custom fields were effectively write-only: the `value` handed to `customField` never changed.
  - Read-only fields showed stale values after a sibling wrote to them.
  - Search selects didn't show a selection set from outside.
- **Read-only search selects rendered blank.** Labels are now resolved from `options`, and read-only multi-selects list their selected labels.

---

## 0.8.0

Released 2026-07-22. First release since 0.7.8 (April 2026). This is a **breaking** release — the headline change is that Apollo/GraphQL is no longer bundled, and a couple of field imports moved to subpaths. Most apps upgrade with a few small changes; see [Migration](#migration-from-0-7-x) below.

### Breaking changes

{% callout type="warning" title="Apollo is no longer bundled" %}
The main `@nestledjs/forms` bundle no longer imports `@apollo/client`. Search selects now fetch options through a pluggable adapter, so apps without GraphQL pay nothing for it (bundle dropped from ~414 KB to ~114 KB). To keep the Apollo-powered fields, wrap your app in `<ApolloSearchProvider>` from `@nestledjs/forms/apollo`, inside your existing `<ApolloProvider>`. See [Apollo integration](/docs/apollo-integration).
{% /callout %}

- **Apollo is opt-in via an adapter.** Use `<ApolloSearchProvider>` from `@nestledjs/forms/apollo`, or provide your own client (urql, TanStack Query, plain `fetch`) via `<SearchQueryProvider>` from `@nestledjs/forms-core`.
- **Phone field moved to a subpath** — import it from `@nestledjs/forms/phone`.
- **Required-only fields now enforce validation.** A field marked `required` with no other rules now blocks submit until filled.
- **Themed validation errors on native / `noValidate` forms** — error display routes through the theme, so custom themes control the error UI.
- **Native submit pipeline change** — `@nestledjs/forms-native` drives submit through a dedicated submit context.

### New features

- **Localization** via the `strings` prop on `Form` / `NativeForm`. Override any user-facing string per form; untouched keys keep their English defaults. See [Localization](/docs/localization).
- **`FormFieldClass.multiSelect(...)`** factory for multi-select fields.
- **`loadOptions` async search selects** — load options from REST, tRPC, or `fetch`, no GraphQL required. See [Async search selects](/docs/web/async-select).

### Fixes & hardening

- Markdown rendering hardened against XSS.
- Timezone bugs fixed in the date/time helpers.
- Eliminated a double initial fetch in the search-select base.
- Accessibility fixes across field error states.
- `submitTransform` default handling and resolver required-enforcement fixes.

### Migration from 0.7.x

1. If you use Apollo search selects, add `<ApolloSearchProvider>` (from `@nestledjs/forms/apollo`) inside your `<ApolloProvider>`. For a non-Apollo GraphQL/REST client, wire `<SearchQueryProvider>` instead.
2. Update phone-field imports to `@nestledjs/forms/phone`.
3. Re-test any forms that use required-only fields — they now validate.
4. Re-check custom error styling on native / `noValidate` forms.
