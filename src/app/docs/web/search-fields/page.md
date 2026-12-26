---
title: Search select fields
nextjs:
  metadata:
    description: Nestled Forms searchable dropdown fields with typeahead filtering — including variants that query a GraphQL API via Apollo Client.
---

Searchable dropdown fields with typeahead filtering — including variants that query a GraphQL API via Apollo Client. {% .lead %}

---

## SearchSelect

A searchable single-select dropdown. Users can type to filter through options.

```tsx
FormFieldClass.searchSelect('assignee', {
  label: 'Assign To',
  required: true,
  placeholder: 'Search team members...',
  options: [
    { value: 'user-1', label: 'Alice Johnson' },
    { value: 'user-2', label: 'Bob Smith' },
    { value: 'user-3', label: 'Carol Williams' },
    // ...potentially hundreds of options
  ],
})
```

### SearchSelect-specific options

| Option             | Type                                                | Default         | Description                                                                              |
| ------------------ | --------------------------------------------------- | --------------- | ---------------------------------------------------------------------------------------- |
| `options`          | `SearchSelectOption[]`                              | —               | Array of `{ value, label }` objects; `value` is a `string` (required)                    |
| `placeholder`      | `string`                                            | the field label | Placeholder text                                                                         |
| `loadOptions`      | `(search: string) => Promise<SearchSelectOption[]>` | —               | Load options from any async backend — see [Async search selects](/docs/web/async-select) |
| `onSearchChange`   | `(search: string) => void`                          | —               | Called with the debounced search term, for your own server-side search                   |
| `loading`          | `boolean`                                           | `false`         | Show the loading state (managed for you when using `loadOptions`)                        |
| `searchDebounceMs` | `number`                                            | `300`           | Debounce applied to the search term                                                      |

Without `loadOptions` or `onSearchChange`, options are filtered client-side by label. The selected option's `value` string is stored in the form.

### Clearing a selection

Search selects support multiple ways to clear the current value:

- Click the **X** (clear) button that appears when a value is selected
- Manually delete the text in the search input
- Press **Backspace** on an empty search input

**When to use SearchSelect vs Select:** Use search select when you have more than 8-10 options or when users will benefit from typing to filter. For short lists, a standard `select` is simpler.

---

## SearchSelectApollo

A searchable single-select that queries your GraphQL API via Apollo Client. Ideal for searching large datasets server-side.

```tsx
import { gql } from '@apollo/client'

const SEARCH_USERS = gql`
  query SearchUsers($input: SearchInput) {
    users(input: $input) {
      id
      name
      email
    }
  }
`

FormFieldClass.searchSelectApollo('userId', {
  label: 'Select User',
  required: true,
  document: SEARCH_USERS,
  dataType: 'users',
  searchFields: ['name', 'email'],
  selectOptionsFunction: (users) =>
    users.map((user) => ({
      value: user.id,
      label: `${user.name} (${user.email})`,
    })),
})
```

### SearchSelectApollo-specific options

| Option                  | Type                                | Default                       | Description                                                         |
| ----------------------- | ----------------------------------- | ----------------------------- | ------------------------------------------------------------------- |
| `document`              | `DocumentNode \| TypedDocumentNode` | —                             | GraphQL query document (required)                                   |
| `dataType`              | `string`                            | —                             | Key in the query result containing the data array (required)        |
| `searchFields`          | `string[]`                          | —                             | Backend fields to search, sent as `input.searchFields`              |
| `selectOptionsFunction` | `(items) => SearchSelectOption[]`   | `name` / `firstName lastName` | Maps query results to select options                                |
| `filter`                | `(items) => items`                  | —                             | Client-side filter applied to the results before mapping            |
| `initialOptions`        | `SearchSelectOption[]`              | —                             | Options shown before data loads, e.g. to label a pre-selected value |

Without `selectOptionsFunction`, each item becomes `{ value: item.id, label: item.name }`, falling back to `` `${item.firstName} ${item.lastName}` `` when there's no `name`.

### How it works

1. The query runs once on mount (with no variables) to load the initial options
2. As the user types, after a 500ms debounce the query is refetched with `{ input: { search, searchFields } }` — so your query must accept an `input` argument
3. Results are mapped through `filter` and `selectOptionsFunction` to create dropdown options
4. When the user selects an option, the whole `{ value, label }` object is stored in form state; on submit it's converted to the ID string
5. Clearing the search refetches with an empty search to restore the full result set
6. If a refetch fails (a network or GraphQL error), the field keeps its current options and stays usable, and the error is logged with `console.warn` (since 0.11.0; earlier releases left it as an unhandled promise rejection)

{% callout type="warning" title="ApolloSearchProvider required" %}
Wrap your app with `<ApolloSearchProvider>` from `@nestledjs/forms/apollo`, placed inside your existing `<ApolloProvider>`. Apollo search fields throw a setup error at render time if the provider is missing. Both Apollo Client v3 and v4 are supported, and search selects can also run on a non-Apollo data layer — see [Apollo integration](/docs/apollo-integration) for setup and custom adapters.
{% /callout %}

These fields also work on React Native via `@nestledjs/forms-native`, using `<ApolloSearchProvider>` from `@nestledjs/forms-native/apollo` — including server-side search.

---

## SearchSelectMulti

A searchable multi-select dropdown. Users can type to filter and select multiple options.

```tsx
FormFieldClass.searchSelectMulti('tags', {
  label: 'Tags',
  placeholder: 'Search tags...',
  options: [
    { value: 'frontend', label: 'Frontend' },
    { value: 'backend', label: 'Backend' },
    { value: 'design', label: 'Design' },
    { value: 'devops', label: 'DevOps' },
    { value: 'mobile', label: 'Mobile' },
    { value: 'security', label: 'Security' },
  ],
})
```

### SearchSelectMulti-specific options

Same as `SearchSelect` — `options`, `placeholder` (defaults to the field label), `loadOptions`, `onSearchChange`, `loading` and `searchDebounceMs`.

The value returned on submit is an array of selected values: `['frontend', 'backend']`.

---

## SearchSelectMultiApollo

A searchable multi-select that queries your GraphQL API via Apollo Client.

```tsx
const SEARCH_CATEGORIES = gql`
  query SearchCategories($input: SearchInput) {
    categories(input: $input) {
      id
      name
    }
  }
`

FormFieldClass.searchSelectMultiApollo('categoryIds', {
  label: 'Categories',
  document: SEARCH_CATEGORIES,
  dataType: 'categories',
  searchFields: ['name'],
  selectOptionsFunction: (categories) =>
    categories.map((cat) => ({
      value: cat.id,
      label: cat.name,
    })),
})
```

### SearchSelectMultiApollo-specific options

Same as `SearchSelectApollo` — `document`, `dataType`, `searchFields`, `selectOptionsFunction`, `filter` and `initialOptions`. The value returned on submit is an array of the selected IDs.

---

## Common patterns

### User picker with avatar-style labels

```tsx
FormFieldClass.searchSelectApollo('reviewerId', {
  label: 'Reviewer',
  document: SEARCH_TEAM_MEMBERS,
  dataType: 'teamMembers',
  searchFields: ['name', 'email'],
  selectOptionsFunction: (members) =>
    members.map((m) => ({
      value: m.id,
      label: `${m.name} — ${m.role}`,
    })),
})
```

### Conditional search field

```tsx
FormFieldClass.searchSelectApollo('managerId', {
  label: 'Manager',
  document: SEARCH_MANAGERS,
  dataType: 'users',
  searchFields: ['name'],
  selectOptionsFunction: (users) =>
    users.map((u) => ({ value: u.id, label: u.name })),
  showWhen: (values) => values.role !== 'admin',
  requiredWhen: (values) => values.role === 'employee',
})
```

### Pre-populated search

Use `defaultValue` with the value string to pre-select an option:

```tsx
FormFieldClass.searchSelect('category', {
  label: 'Category',
  defaultValue: 'tech',
  options: categoryOptions,
})
```

For Apollo variants, set `defaultValue` to the ID and the field will display the matching option when the query loads (until then it shows the raw ID). If the selected item may not be in the first page of results, pass it in `initialOptions` so its label shows straight away.
