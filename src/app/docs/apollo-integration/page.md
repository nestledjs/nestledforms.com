---
title: Apollo integration
nextjs:
  metadata:
    description: Connect Nestled Forms fields to your GraphQL API with Apollo-powered search selects — debounced queries, loading states, and server-side filtering built in.
---

Connect form fields directly to your GraphQL API with Apollo-powered search selects — debounced queries, loading states, and server-side filtering built in. {% .lead %}

{% callout type="warning" title="Breaking change: Apollo is now an opt-in adapter" %}
The main `@nestledjs/forms` bundle no longer contains or imports `@apollo/client`. To use `searchSelectApollo` or `searchSelectMultiApollo`, wrap your app with `<ApolloSearchProvider>` from `@nestledjs/forms/apollo`, placed inside your existing `<ApolloProvider>`. Without it, Apollo search fields throw an error at render time with these setup instructions. Apps that don't use Apollo fields no longer need `@apollo/client` installed at all.
{% /callout %}

---

## Setup

Install Apollo Client and GraphQL:

```shell
npm install @apollo/client graphql
```

Both Apollo Client v3 and v4 are supported.

Wrap your app with `<ApolloSearchProvider>` from `@nestledjs/forms/apollo`, placed inside your existing `<ApolloProvider>`:

```tsx
import { ApolloClient, InMemoryCache } from '@apollo/client'
import { ApolloProvider } from '@apollo/client/react'
import { ApolloSearchProvider } from '@nestledjs/forms/apollo'

const client = new ApolloClient({
  uri: 'https://your-api.com/graphql',
  cache: new InMemoryCache(),
})

function App() {
  return (
    <ApolloProvider client={client}>
      <ApolloSearchProvider>
        <MyForm />
      </ApolloSearchProvider>
    </ApolloProvider>
  )
}
```

On React Native, import the same component from `@nestledjs/forms-native/apollo`:

```tsx
import { ApolloSearchProvider } from '@nestledjs/forms-native/apollo'
```

Native Apollo search fields are now fully functional, including server-side search — earlier releases shipped non-working stubs.

The `@nestledjs/forms/apollo` subpath is the only entry point that imports `@apollo/client` — the main `@nestledjs/forms` import stays Apollo-free, so `@apollo/client` remains an optional dependency.

---

## SearchSelectApollo

A single-select dropdown that searches your GraphQL API as the user types.

```tsx
import { gql } from '@apollo/client'

const SEARCH_USERS = gql`
  query SearchUsers($input: SearchInput) {
    users(input: $input) {
      id
      name
      email
      avatar
    }
  }
`

FormFieldClass.searchSelectApollo('userId', {
  label: 'Assign To',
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

### Configuration options

| Option                  | Type                                | Description                                                              |
| ----------------------- | ----------------------------------- | ------------------------------------------------------------------------ |
| `document`              | `DocumentNode \| TypedDocumentNode` | The GraphQL query to execute (required)                                  |
| `dataType`              | `string`                            | The key in the query result that contains the data array (required)      |
| `searchFields`          | `string[]`                          | Backend fields to search, sent to your query as `input.searchFields`     |
| `selectOptionsFunction` | `(items) => SearchSelectOption[]`   | Maps query results to `{ value, label }` options                         |
| `filter`                | `(items) => items`                  | Client-side filter applied to the results before they're mapped          |
| `initialOptions`        | `SearchSelectOption[]`              | Options shown before the query loads, e.g. to label a pre-selected value |

Without `selectOptionsFunction`, each item maps to `{ value: item.id, label: item.name }`, falling back to `firstName` and `lastName` when there's no `name`.

The selected `{ value, label }` option is held in form state so its label can be displayed; on submit it's converted to the ID string. A `defaultValue` can be the plain ID.

---

## SearchSelectMultiApollo

A multi-select variant that allows selecting multiple results from a GraphQL search.

```tsx
const SEARCH_TAGS = gql`
  query SearchTags($input: SearchInput) {
    tags(input: $input) {
      id
      name
      color
    }
  }
`

FormFieldClass.searchSelectMultiApollo('tagIds', {
  label: 'Tags',
  document: SEARCH_TAGS,
  dataType: 'tags',
  searchFields: ['name'],
  selectOptionsFunction: (tags) =>
    tags.map((tag) => ({
      value: tag.id,
      label: tag.name,
    })),
})
```

The value returned on submit is an array of the selected IDs.

---

## How search works

### Query lifecycle

1. **Initial load** runs the query once when the field mounts
2. **User types** in the search input
3. **Debounce** waits 500ms after the user stops typing
4. **GraphQL query** is refetched with the search string
5. **Results** are passed through `filter` (if set) and mapped through `selectOptionsFunction`
6. **Dropdown** shows the mapped options
7. **Selection** stores the chosen option(s)

### Search variables

Searches refetch your query with a single `input` variable: `{ input: { search, searchFields } }`, where `searchFields` is included only when the field sets it. Your query must accept an `input` argument and filter on the server:

```graphql
input SearchInput {
  search: String
  searchFields: [String!]
}

query SearchProducts($input: SearchInput) {
  products(input: $input) {
    id
    name
    sku
    price
  }
}
```

### Initial load

When the field mounts, the query runs once with no variables, so declare `$input` as optional and return a sensible default list (recent or popular items) when it's missing. Clearing the search later refetches with `{ input: { search: '' } }` to restore that full list.

---

## Clearing selections

Apollo search selects support multiple ways to clear:

- **Clear button (X)**: Appears when a value is selected; click to clear
- **Delete text**: Manually delete the text in the search input
- **Backspace**: Press backspace on an empty search input

When the search text is cleared, the component refetches with an empty search string.

---

## Loading states

Apollo search selects show a loading state while the query is in flight: the dropdown displays the `loading` string (`'Loading...'` by default, see [Localization](/docs/localization)) until results arrive.

## Failed searches

Since 0.11.0, a search refetch that fails — a network error, or a GraphQL error that makes `refetch` reject — is caught. The field keeps the options it already had and stays usable, and the error is logged with `console.warn('Search select refetch failed:', error)`, as `loadOptions` failures already are. Earlier releases called `refetch` without handling its rejection, so a failed search surfaced as an unhandled promise rejection. This applies to `SearchSelectApollo` and `SearchSelectMultiApollo` on web and React Native, and to custom adapters whose `refetch` rejects.

---

## Error handling

If the GraphQL query fails, the options aren't updated — the dropdown keeps what it had (`initialOptions`, or empty, on the first load) — and typing a new search term sends the query again.

---

## Advanced patterns

### Multi-field search

List the fields to search in `searchFields`; they're sent as `input.searchFields`, and your resolver matches the search term against each of them:

```tsx
const SEARCH_CONTACTS = gql`
  query SearchContacts($input: SearchInput) {
    contacts(input: $input) {
      id
      firstName
      lastName
      email
      company
    }
  }
`

FormFieldClass.searchSelectApollo('contactId', {
  label: 'Contact',
  document: SEARCH_CONTACTS,
  dataType: 'contacts',
  searchFields: ['firstName', 'lastName', 'email', 'company'],
  selectOptionsFunction: (contacts) =>
    contacts.map((c) => ({
      value: c.id,
      label: `${c.firstName} ${c.lastName} — ${c.company}`,
    })),
})
```

### Rich option labels

```tsx
selectOptionsFunction: (products) =>
  products.map((p) => ({
    value: p.id,
    label: `${p.name} (${p.sku}) — $${p.price}`,
  })),
```

### Conditional Apollo search

```tsx
FormFieldClass.searchSelectApollo('teamId', {
  label: 'Team',
  document: SEARCH_TEAMS,
  dataType: 'teams',
  searchFields: ['name'],
  selectOptionsFunction: (teams) =>
    teams.map((t) => ({ value: t.id, label: t.name })),
  showWhen: (values) => values.role === 'member',
  requiredWhen: (values) => values.role === 'member',
})
```

### Multiple related Apollo selects

```tsx
const fields = [
  FormFieldClass.searchSelectApollo('organizationId', {
    label: 'Organization',
    document: SEARCH_ORGS,
    dataType: 'organizations',
    searchFields: ['name'],
    selectOptionsFunction: (orgs) =>
      orgs.map((o) => ({ value: o.id, label: o.name })),
  }),
  FormFieldClass.searchSelectApollo('departmentId', {
    label: 'Department',
    document: SEARCH_DEPARTMENTS,
    dataType: 'departments',
    searchFields: ['name'],
    selectOptionsFunction: (depts) =>
      depts.map((d) => ({ value: d.id, label: d.name })),
    showWhen: (values) => !!values.organizationId,
  }),
]
```

---

## Custom adapters

Apollo is just the built-in adapter. You can back the same search select fields with any data layer — urql, TanStack Query, or plain `fetch` — by implementing the `UseSearchQuery` hook type from `@nestledjs/forms-core` and passing it to `<SearchQueryProvider>`. With a custom adapter, `@apollo/client` never needs to be installed.

The adapter is a React hook typed as `UseSearchQuery`: it receives the field's GraphQL document (plus optional `variables`) and returns `{ data, loading, refetch }`, where `refetch(variables)` resolves to `{ data }`. A minimal REST-backed implementation:

```tsx
import type { SearchQueryResult, UseSearchQuery } from '@nestledjs/forms-core'
import { useCallback, useEffect, useState } from 'react'

export const useMySearchQuery: UseSearchQuery = (document, options) => {
  const [state, setState] = useState<SearchQueryResult>({
    data: undefined,
    loading: true,
    refetch: async () => ({}),
  })

  const fetchData = useCallback(
    async (variables?: Record<string, unknown>) => {
      const response = await fetch('/api/search', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ query: String(document), variables }),
      })
      const { data } = await response.json()
      return { data }
    },
    [document],
  )

  useEffect(() => {
    let active = true
    fetchData(options?.variables).then(({ data }) => {
      if (active) setState({ data, loading: false, refetch: fetchData })
    })
    return () => {
      active = false
    }
  }, [fetchData])

  return state
}
```

Define the hook at module level (not inline) and make sure the returned `data` is referentially stable between renders unless the result actually changed — GraphQL clients guarantee this, and hand-rolled adapters must too, or consuming fields will re-render in a loop.

Then provide it to your app:

```tsx
import { SearchQueryProvider } from '@nestledjs/forms-core'
import { useMySearchQuery } from './my-search-adapter'

function App() {
  return (
    <SearchQueryProvider useSearchQuery={useMySearchQuery}>
      <MyForm />
    </SearchQueryProvider>
  )
}
```

`searchSelectApollo` and `searchSelectMultiApollo` fields will now fetch their options through your hook instead of Apollo Client.

---

## Without Apollo

If you don't need server-side search at all, use the standard `searchSelect` and `searchSelectMulti` fields with static options:

```tsx
FormFieldClass.searchSelect('country', {
  label: 'Country',
  options: countries.map((c) => ({ value: c.code, label: c.name })),
})
```

For server-side search backed by a client other than Apollo, see [Custom adapters](#custom-adapters) above.
