---
title: Date & time fields
nextjs:
  metadata:
    description: Nestled Forms date picker, time picker, and datetime picker fields for capturing temporal data.
---

Date picker, time picker, and datetime picker fields for capturing temporal data. {% .lead %}

---

## DatePicker

A date input field with a calendar picker.

```tsx
FormFieldClass.datePicker('birthDate', {
  label: 'Date of Birth',
  required: true,
})
```

### DatePicker-specific options

| Option          | Type      | Default        | Description                                                                |
| --------------- | --------- | -------------- | -------------------------------------------------------------------------- |
| `defaultValue`  | `string`  | —              | Initial date, `YYYY-MM-DD` (a full ISO string is trimmed to its date part) |
| `min`           | `string`  | —              | Earliest selectable date, `YYYY-MM-DD`                                     |
| `max`           | `string`  | `'9999-12-31'` | Latest selectable date, `YYYY-MM-DD`                                       |
| `placeholder`   | `string`  | —              | Placeholder text                                                           |
| `useController` | `boolean` | `false`        | Render through react-hook-form's `Controller` instead of `register`        |

### Date format

Dates are stored as `YYYY-MM-DD` strings. If the form value is a full ISO string (for example `'2024-01-15T00:00:00.000Z'` from a server), the field keeps its date part as-is, so calendar dates never shift with the timezone.

---

## DateTimePicker

A combined date and time input field.

```tsx
FormFieldClass.dateTimePicker('eventStart', {
  label: 'Event Start',
  required: true,
  helpText: 'When does the event begin?',
})
```

### DateTimePicker-specific options

| Option          | Type      | Default | Description                                                         |
| --------------- | --------- | ------- | ------------------------------------------------------------------- |
| `defaultValue`  | `string`  | —       | Initial datetime, `YYYY-MM-DDTHH:mm`                                |
| `min`           | `string`  | —       | Earliest selectable datetime, `YYYY-MM-DDTHH:mm`                    |
| `max`           | `string`  | —       | Latest selectable datetime, `YYYY-MM-DDTHH:mm`                      |
| `step`          | `number`  | —       | Step in seconds                                                     |
| `placeholder`   | `string`  | —       | Placeholder text                                                    |
| `useController` | `boolean` | `false` | Render through react-hook-form's `Controller` instead of `register` |

### DateTime format

DateTime values are stored as local `YYYY-MM-DDTHH:mm` strings (the native `datetime-local` format), with no timezone. A full ISO value with `Z` or an offset is converted to the viewer's local time when the field mounts. Use `submitTransform` if your API expects a UTC ISO string.

---

## TimePicker

A time-only input field (a native `type="time"` input). `FormFieldClass` has no `timePicker()` factory, so define it as a plain `FormField` object with `type: FormFieldType.TimePicker`:

```tsx
import { FormField, FormFieldType } from '@nestledjs/forms'

const openingTime: FormField = {
  key: 'openingTime',
  type: FormFieldType.TimePicker,
  options: {
    label: 'Opening Time',
    required: true,
  },
}
```

### TimePicker-specific options

TimePicker takes only the common field options. Its value is the input's `HH:mm` string, so set `defaultValue` in that format (for example `'09:00'`).

---

## Common patterns

### Date range

```tsx
const fields = [
  FormFieldClass.datePicker('startDate', {
    label: 'Start Date',
    required: true,
    wrapperClassName: 'col-span-1',
  }),
  FormFieldClass.datePicker('endDate', {
    label: 'End Date',
    required: true,
    wrapperClassName: 'col-span-1',
    validateWithForm: (value, formValues) => {
      if (
        formValues.startDate &&
        new Date(value) < new Date(formValues.startDate)
      ) {
        return 'End date must be after start date'
      }
      return true
    },
    validationDependencies: ['startDate'],
  }),
]
```

### Event scheduling

```tsx
const fields = [
  FormFieldClass.text('eventName', {
    label: 'Event Name',
    required: true,
  }),
  FormFieldClass.dateTimePicker('startTime', {
    label: 'Start Time',
    required: true,
  }),
  FormFieldClass.dateTimePicker('endTime', {
    label: 'End Time',
    required: true,
    validateWithForm: (value, formValues) => {
      if (
        formValues.startTime &&
        new Date(value) <= new Date(formValues.startTime)
      ) {
        return 'End time must be after start time'
      }
      return true
    },
    validationDependencies: ['startTime'],
  }),
  FormFieldClass.select('timezone', {
    label: 'Timezone',
    defaultValue: 'America/New_York',
    options: [
      { value: 'America/New_York', label: 'Eastern Time' },
      { value: 'America/Chicago', label: 'Central Time' },
      { value: 'America/Denver', label: 'Mountain Time' },
      { value: 'America/Los_Angeles', label: 'Pacific Time' },
    ],
  }),
]
```

### Business hours

```tsx
const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday']

const fields: FormField[] = days.flatMap((day): FormField[] => [
  FormFieldClass.checkbox(`${day.toLowerCase()}Enabled`, {
    label: day,
    defaultValue: true,
  }),
  {
    key: `${day.toLowerCase()}Open`,
    type: FormFieldType.TimePicker,
    options: {
      label: `${day} Open`,
      defaultValue: '09:00',
      showWhen: (values) => values[`${day.toLowerCase()}Enabled`],
      wrapperClassName: 'col-span-1',
    },
  },
  {
    key: `${day.toLowerCase()}Close`,
    type: FormFieldType.TimePicker,
    options: {
      label: `${day} Close`,
      defaultValue: '17:00',
      showWhen: (values) => values[`${day.toLowerCase()}Enabled`],
      wrapperClassName: 'col-span-1',
    },
  },
])
```

### Conditional date fields

```tsx
FormFieldClass.datePicker('deadline', {
  label: 'Deadline',
  showWhen: (values) => values.hasDeadline === true,
  requiredWhen: (values) => values.hasDeadline === true,
  validateWithForm: (value) => {
    if (new Date(value) < new Date()) {
      return 'Deadline must be in the future'
    }
    return true
  },
})
```

### Transform dates on submit

```tsx
FormFieldClass.datePicker('birthDate', {
  label: 'Date of Birth',
  submitTransform: (value) => new Date(value).toISOString(),
})
```
