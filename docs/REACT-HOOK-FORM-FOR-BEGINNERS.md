# React Hook Form for Beginners: Forms and Validation in React and React Native (with Zod)

_A practical first-step guide to building forms that are fast, typed and validated, with examples you can copy, run and practise on._

Almost every app has forms. Login. Sign up. Edit profile. Create a product. Checkout. Search filters. A form looks simple, but behind it sit a lot of small questions:

- Where do I keep what the user typed?
- When do I show the error: while typing, when they leave the field, or when they press **Submit**?
- How do I stop a double submit?
- How do I turn `"12.50"` from a text box into the number `12.5`?
- How do I show the error that came back from the server?
- How do I keep my TypeScript types and my validation rules in sync?

**React Hook Form** answers the "form state" questions. **Zod** answers the "is this data valid, and what type is it" questions. Together they are the most common way to build forms in React and React Native today, and they are what this project ([expo-layered-crud](../README.md)) uses.

This guide is written for students and developers starting out. By the end you will know:

- What React Hook Form is and why teams use it
- Which validation library to choose (Zod, Yup, Valibot or the built-in rules) and why we chose **Zod**
- The difference between using React Hook Form on the **web** and in **React Native**
- The core building blocks: `useForm`, `Controller`, `useController`, `handleSubmit`, `formState`, `useWatch`, `reset`, `setError`, `useFieldArray` and `FormProvider`
- Real-world patterns: reusable inputs, number fields, password confirmation, edit forms, server errors, dynamic lists and multi-step forms
- Common beginner mistakes, a cheat sheet, practice exercises and the best links to keep learning

You only need basic React knowledge (components, props, state, hooks) and a little TypeScript.

> **Versions used in this guide (December 2026)**
>
> | Package                 | Version    | Note                                                                                     |
> | ----------------------- | ---------- | ---------------------------------------------------------------------------------------- |
> | `react-hook-form`       | **7.92.x** | Latest stable. v8 is in beta; stay on v7 for production until v8 is stable.              |
> | `zod`                   | **4.6.x**  | Zod 4. Some APIs changed from Zod 3 (see [Zod 4 notes](#zod-4-what-changed-from-zod-3)). |
> | `@hookform/resolvers`   | **7.0.x**  | Connects Zod (and other libraries) to React Hook Form.                                   |
> | Expo SDK / React Native | 58 / 0.88  | What this repo runs on.                                                                  |

---

## Table of contents

1. [What is React Hook Form?](#what-is-react-hook-form)
2. [Which validation library? Zod vs Yup vs Valibot vs built-in rules](#which-validation-library-zod-vs-yup-vs-valibot-vs-built-in-rules)
3. [Installation](#installation)
4. [The mental model in 60 seconds](#the-mental-model-in-60-seconds)
5. [Your first form in React (web)](#your-first-form-in-react-web)
6. [Your first form in React Native](#your-first-form-in-react-native)
7. [Adding Zod validation](#adding-zod-validation)
8. [When are errors shown? Validation modes](#when-are-errors-shown-validation-modes)
9. [formState: errors, isSubmitting, isDirty and friends](#formstate-errors-issubmitting-isdirty-and-friends)
10. [Zod recipes every form needs](#zod-recipes-every-form-needs)
11. [A reusable input component with useController](#a-reusable-input-component-with-usecontroller)
12. [Common patterns](#common-patterns)
13. [How this project does it (the layered way)](#how-this-project-does-it-the-layered-way)
14. [Common beginner mistakes](#common-beginner-mistakes)
15. [Cheat sheet](#cheat-sheet)
16. [Practice exercises](#practice-exercises)
17. [References and further reading](#references-and-further-reading)

---

## What is React Hook Form?

**React Hook Form (RHF) is a small library that manages form state for you: field values, validation, errors, touched/dirty flags and submission.** You describe your fields, it gives you back everything you need to render them and a `handleSubmit` function that only calls your code when the data is valid.

### Why not just `useState`?

You _can_ build a form with `useState`:

```tsx
const [email, setEmail] = useState('');
const [password, setPassword] = useState('');
const [errors, setErrors] = useState<Record<string, string>>({});
const [submitting, setSubmitting] = useState(false);
// ...plus touched state, validation timing, reset, dirty checks, focusing the first error...
```

That works for two fields. At ten fields it becomes a lot of repeated code, and every keystroke re-renders the whole form. React Hook Form gives you:

| You get                        | Why it matters                                                             |
| ------------------------------ | -------------------------------------------------------------------------- |
| **Fewer re-renders**           | Typing in one field doesn't re-render the whole form. Big forms stay fast. |
| **Less code**                  | No `useState` per field, no manual error objects.                          |
| **Validation timing built in** | On submit, on blur, on change, or "after the user touched it".             |
| **Schema validation**          | Plug in Zod and get rules + TypeScript types from one place.               |
| **Same API on web and native** | What you learn here works in React, Next.js, Expo and bare React Native.   |
| **Tiny and dependency-free**   | No extra runtime dependencies.                                             |

### Where does it sit among other form libraries?

- **React Hook Form**: the most widely used React form library. Hook-based, fast, huge community. **Our choice.**
- **Formik**: the older popular choice. Still works, but is slower on large forms and much less actively developed. Not recommended for new projects.
- **TanStack Form**: a newer, fully type-safe option from the TanStack team (React Query's authors). Promising, but smaller ecosystem and fewer examples for beginners.

---

## Which validation library? Zod vs Yup vs Valibot vs built-in rules

React Hook Form does not care _how_ you validate. You have four realistic choices:

| Option             | What it is                                               | Good                                                                                                                                                     | Not so good                                                          |
| ------------------ | -------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| **Built-in rules** | `rules={{ required: true, minLength: 3 }}` on each field | Zero extra libraries. Fine for 1–3 simple fields.                                                                                                        | Rules live inside the UI, no shared types, can't reuse for API data. |
| **Zod** (v4)       | TypeScript-first schema library                          | Types are **inferred** from the schema. Same schema validates forms _and_ API responses. Biggest ecosystem. Zod 4 is much faster and smaller than Zod 3. | Slightly larger than Valibot.                                        |
| **Yup**            | The classic schema library (popular with Formik)         | Mature, readable, lots of old tutorials.                                                                                                                 | Types are weaker than Zod's; fewer new projects choose it.           |
| **Valibot**        | Modular schema library, very small bundles               | Smallest bundle size, similar ideas to Zod.                                                                                                              | Smaller community, different (pipe-based) style.                     |

### Our recommendation: **Zod**

For React Native projects (and this repo in particular) choose **Zod**, for four reasons:

1. **One schema, two jobs.** This project already validates every **API response** with Zod (`src/modules/*/data/*.schema.ts`, `parseResponse`). Using Zod for **forms** too means one library, one way of thinking, and shared pieces between them.
2. **Types for free.** `z.input<typeof schema>` and `z.output<typeof schema>` give you the form's types with no hand-written interfaces that can drift out of sync.
3. **Transforms.** React Native text inputs always give you **strings**. Zod can validate _and_ convert `"12.50"` to `12.5` in the same step (see [number fields](#numbers-from-a-text-input)).
4. **Ecosystem.** Zod is the most used schema library in the TypeScript world, with first-class support in `@hookform/resolvers`, tRPC, React Query examples, Expo examples and AI SDKs. Answers are easy to find.

Yup is not _wrong_: if you join a team that already uses Yup, keep using it. The React Hook Form part of this guide is identical; only the schema code changes. Valibot is a good pick when bundle size is your top concern (mostly on the web).

> **Standard Schema.** Zod 4, Valibot and ArkType all implement [Standard Schema](https://standardschema.dev), a shared interface for validation libraries. `@hookform/resolvers` also has a `standardSchemaResolver`, so switching libraries later is easier than it used to be.

---

## Installation

**Expo / React Native** (always use `npx expo install` in Expo projects so versions match your SDK):

```bash
npx expo install react-hook-form zod @hookform/resolvers
```

**React (web: Vite, Next.js, etc.)**:

```bash
npm install react-hook-form zod @hookform/resolvers
```

Optional but very useful on mobile, so the keyboard never covers the input:

```bash
npx expo install react-native-keyboard-controller
```

(Already installed in this repo.)

---

## The mental model in 60 seconds

```
              ┌─────────────────────────── useForm() ───────────────────────────┐
              │                                                                 │
 defaultValues ──►  field values  ──► resolver (Zod) ──► errors ──► formState   │
              │         ▲                                              │        │
              │         │ onChange / onBlur                            ▼        │
              │   <Controller /> / register()               errors.email?.message
              │         │                                                       │
              └─────────┼───────────────────────────────────────────────────────┘
                        │
                  your <TextInput />          handleSubmit(onValid) ──► onValid(values)
                                                       │                 (only if valid)
                                                       └──► onInvalid(errors)
```

Five words to remember:

1. **`useForm`** creates the form. You give it `defaultValues` and a `resolver`.
2. **`control` / `register`** connects an input to the form.
3. **`resolver`** runs your Zod schema and produces `errors`.
4. **`formState`** tells you `errors`, `isSubmitting`, `isDirty`, `isValid`, etc.
5. **`handleSubmit`** validates everything and calls your function **only with valid data**.

---

## Your first form in React (web)

On the web, inputs are real DOM elements, so React Hook Form can attach to them directly with **`register`**. This is the simplest form you can write:

```tsx
import { useForm } from 'react-hook-form';

type LoginForm = {
  email: string;
  password: string;
};

export function LoginFormWeb() {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<LoginForm>({
    defaultValues: { email: '', password: '' },
  });

  const onSubmit = async (values: LoginForm) => {
    await new Promise((r) => setTimeout(r, 1000)); // pretend API call
    alert(JSON.stringify(values));
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <label htmlFor="email">Email</label>
      <input id="email" type="email" {...register('email', { required: 'Email is required' })} />
      {errors.email && <p role="alert">{errors.email.message}</p>}

      <label htmlFor="password">Password</label>
      <input
        id="password"
        type="password"
        {...register('password', { minLength: { value: 8, message: 'At least 8 characters' } })}
      />
      {errors.password && <p role="alert">{errors.password.message}</p>}

      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? 'Signing in…' : 'Sign in'}
      </button>
    </form>
  );
}
```

What happens here:

- `register('email')` returns `{ name, onChange, onBlur, ref }`, which we spread onto the `<input>`.
- The input stays **uncontrolled**: the browser holds the value, RHF reads it through the `ref`. That's why typing doesn't re-render the component.
- `handleSubmit(onSubmit)` validates first. `onSubmit` only runs when there are no errors.
- `isSubmitting` is `true` while the `async` `onSubmit` is running, so the button can't be double-pressed.

---

## Your first form in React Native

Here's the single most important difference for mobile developers:

> **In React Native, use `Controller` (or `useController`), not `register`.**
>
> `register` is built for DOM inputs. React Native's `TextInput` uses `onChangeText` (not `onChange` with an event) and has no DOM `ref` to read the value from. `Controller` bridges that gap.

The same login form, in React Native:

```tsx
import { Controller, useForm } from 'react-hook-form';
import { Button, Text, TextInput, View } from 'react-native';

type LoginForm = {
  email: string;
  password: string;
};

export function LoginScreen() {
  const {
    control,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<LoginForm>({
    defaultValues: { email: '', password: '' },
  });

  const onSubmit = async (values: LoginForm) => {
    await new Promise((r) => setTimeout(r, 1000)); // pretend API call
    console.log(values);
  };
  // Call handleSubmit's result without the press event (see the note below).
  const submit = () => void handleSubmit(onSubmit)();

  return (
    <View style={{ padding: 16, gap: 12 }}>
      <Controller
        control={control}
        name="email"
        rules={{ required: 'Email is required' }}
        render={({ field: { onChange, onBlur, value } }) => (
          <TextInput
            value={value}
            onChangeText={onChange} // TextInput gives us the string directly
            onBlur={onBlur} // lets RHF know the field was "touched"
            placeholder="Email"
            autoCapitalize="none"
            autoComplete="email"
            keyboardType="email-address"
            style={{ borderWidth: 1, padding: 10, borderRadius: 8 }}
          />
        )}
      />
      {errors.email && <Text style={{ color: 'red' }}>{errors.email.message}</Text>}

      <Controller
        control={control}
        name="password"
        rules={{ minLength: { value: 8, message: 'At least 8 characters' } }}
        render={({ field: { onChange, onBlur, value } }) => (
          <TextInput
            value={value}
            onChangeText={onChange}
            onBlur={onBlur}
            placeholder="Password"
            secureTextEntry
            style={{ borderWidth: 1, padding: 10, borderRadius: 8 }}
          />
        )}
      />
      {errors.password && <Text style={{ color: 'red' }}>{errors.password.message}</Text>}

      <Button
        title={isSubmitting ? 'Signing in…' : 'Sign in'}
        onPress={submit}
        disabled={isSubmitting}
      />
    </View>
  );
}
```

Things to notice:

- `control` replaces `register`. Every field is a `<Controller control={control} name="..." render={...} />`.
- Wire **three** things: `value`, `onChangeText={onChange}` and `onBlur={onBlur}`. Forgetting `onBlur` breaks `mode: 'onBlur'` / `'onTouched'` and `touchedFields`.
- There is no `<form>` element. You call `handleSubmit(onSubmit)` from a button's `onPress`.
- **Wrap it in an arrow function**: `const submit = () => void handleSubmit(onSubmit)();` then `onPress={submit}`. `handleSubmit` returns a function that expects a _web_ event; React Native's press event has a different shape, so `onPress={handleSubmit(onSubmit)}` is a TypeScript error on current React Native versions. Calling it with no argument avoids that (this is what `product-form.tsx` does).
- The rest (`errors`, `isSubmitting`, `handleSubmit`) is **exactly the same** as on the web.

The `rules` prop works, but rules spread across JSX get messy quickly and give you no shared types. Let's move them into a Zod schema.

---

## Adding Zod validation

### Step 1: describe the data with a schema

```ts
// login.schema.ts
import { z } from 'zod';

export const loginSchema = z.object({
  email: z.email('Enter a valid email address'),
  password: z.string().min(8, 'Password must be at least 8 characters'),
});

// The type is generated from the schema. No separate interface to maintain.
export type LoginValues = z.infer<typeof loginSchema>;
// => { email: string; password: string }
```

### Step 2: plug it into `useForm` with `zodResolver`

```tsx
import { zodResolver } from '@hookform/resolvers/zod';
import { Controller, useForm } from 'react-hook-form';
import { Button, Text, TextInput, View } from 'react-native';

import { loginSchema, type LoginValues } from './login.schema';

export function LoginScreen() {
  const {
    control,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<LoginValues>({
    resolver: zodResolver(loginSchema),
    defaultValues: { email: '', password: '' },
    mode: 'onTouched',
  });

  const onSubmit = async (values: LoginValues) => {
    // values is fully typed AND guaranteed valid here
    console.log(values.email, values.password);
  };
  const submit = () => void handleSubmit(onSubmit)();

  return (
    <View style={{ padding: 16, gap: 12 }}>
      <Controller
        control={control}
        name="email"
        render={({ field: { onChange, onBlur, value } }) => (
          <TextInput
            value={value}
            onChangeText={onChange}
            onBlur={onBlur}
            placeholder="Email"
            autoCapitalize="none"
            keyboardType="email-address"
          />
        )}
      />
      {errors.email && <Text style={{ color: 'red' }}>{errors.email.message}</Text>}

      <Controller
        control={control}
        name="password"
        render={({ field: { onChange, onBlur, value } }) => (
          <TextInput
            value={value}
            onChangeText={onChange}
            onBlur={onBlur}
            placeholder="Password"
            secureTextEntry
          />
        )}
      />
      {errors.password && <Text style={{ color: 'red' }}>{errors.password.message}</Text>}

      <Button title="Sign in" onPress={submit} disabled={isSubmitting} />
    </View>
  );
}
```

The rules have moved out of the UI and into `loginSchema`. The `rules` props are gone. **When you use a resolver, the `rules` prop is ignored**, so don't mix the two.

### Input type vs output type (important!)

A schema can **transform** data: for example turn the string `"42"` into the number `42`. Then the form holds one type (what the user typed) and your submit handler receives another (the cleaned-up data). Zod gives you both:

```ts
export const ageSchema = z.object({
  age: z.string().trim().min(1, 'Age is required').transform(Number),
});

type AgeInput = z.input<typeof ageSchema>; //  { age: string }  -> what the TextInput holds
type AgeOutput = z.output<typeof ageSchema>; // { age: number }  -> what onSubmit receives
```

Tell `useForm` about both with its three generics, `useForm<Input, Context, Output>`:

```ts
const form = useForm<AgeInput, unknown, AgeOutput>({
  resolver: zodResolver(ageSchema),
  defaultValues: { age: '' },
});

form.handleSubmit((values) => {
  values.age; // number ✅
});
```

> Since `@hookform/resolvers` v5, `zodResolver` infers input and output types for you, so `useForm({ resolver: zodResolver(schema) })` usually needs no generics at all. Writing them explicitly, as this repo does in `product-form.tsx`, makes the intent obvious to readers. Either is fine.

### Zod 4: what changed from Zod 3

Most tutorials online were written for Zod 3. The changes you'll meet in forms:

| Zod 3 (old)                            | Zod 4 (current)                                        |
| -------------------------------------- | ------------------------------------------------------ |
| `z.string().email()`                   | `z.email()` (old form still works, but deprecated)     |
| `z.string().url()` / `.uuid()`         | `z.url()` / `z.uuid()`                                 |
| `{ message: '...' }`                   | `{ error: '...' }` (`message` still works, deprecated) |
| `required_error`, `invalid_type_error` | `{ error: (issue) => ... }`                            |
| `z.nativeEnum(MyEnum)`                 | `z.enum(MyEnum)`                                       |
| `.superRefine(...)` everywhere         | `.check(...)` or `.superRefine(...)`                   |

A string as the second argument, like `.min(3, 'Too short')`, works in both and is what you'll use most.

---

## When are errors shown? Validation modes

The `mode` option decides **when** validation first runs. `reValidateMode` decides when it runs again _after_ the first submit.

| `mode`                 | Validates…                                     | User experience                                             |
| ---------------------- | ---------------------------------------------- | ----------------------------------------------------------- |
| `'onSubmit'` (default) | Only when the user presses Submit              | Calm, but errors appear late                                |
| `'onBlur'`             | When a field loses focus                       | Good for long forms                                         |
| `'onChange'`           | On every keystroke                             | Instant feedback, but shouts "invalid email" after 1 letter |
| **`'onTouched'`**      | First on blur, then on every change after that | **Best default for mobile.** Used in this repo.             |
| `'all'`                | Both blur and change                           | Rarely needed                                               |

```ts
useForm({
  resolver: zodResolver(schema),
  mode: 'onTouched',
  reValidateMode: 'onChange', // default: after a submit, fix-as-you-type
});
```

---

## formState: errors, isSubmitting, isDirty and friends

`formState` is how you read the status of the form:

| Property             | Meaning                                        | Typical use                                         |
| -------------------- | ---------------------------------------------- | --------------------------------------------------- |
| `errors`             | Errors per field: `errors.email?.message`      | Show the message under the input                    |
| `isSubmitting`       | `true` while your `async` submit function runs | Disable the button, show "Saving…"                  |
| `isDirty`            | Any value differs from `defaultValues`         | "Save" disabled until something changed (edit form) |
| `dirtyFields`        | Which fields changed                           | Send only changed fields (PATCH)                    |
| `touchedFields`      | Which fields the user has focused and left     | Custom error timing                                 |
| `isValid`            | The whole form passes validation               | Enable/disable Submit                               |
| `isSubmitSuccessful` | Last submit finished without throwing          | Show a success message, reset the form              |
| `submitCount`        | How many times Submit was pressed              | Show a summary after the first attempt              |

> **`formState` is a Proxy.** RHF only tracks (and re-renders for) the properties you actually read. Destructure what you need at the top: `const { formState: { errors, isSubmitting } } = useForm(...)`. Reading `formState.isValid` subscribes you to validity changes; not reading it costs nothing.

---

## Zod recipes every form needs

Copy these into your schemas.

### Required text, trimmed, with length limits

```ts
name: z.string().trim().min(1, 'Name is required').max(50, 'Max 50 characters'),
```

`.trim()` removes leading/trailing spaces _before_ checking, so `"   "` fails `min(1)`.

### Email, URL, phone

```ts
email: z.email('Enter a valid email'),
website: z.url('Enter a valid URL'),
phone: z.string().regex(/^\+?[0-9]{10,15}$/, 'Enter a valid phone number'),
```

### Optional fields (empty string is allowed)

A text input that's left empty holds `''`, not `undefined`. So "optional" for a form usually means "either empty or valid":

```ts
// Optional website: '' is fine, anything else must be a URL
website: z.union([z.literal(''), z.url('Enter a valid URL')]),

// Optional free text with a max length
brand: z.string().trim().max(40, 'Max 40 characters').optional(),
```

### Numbers from a text input

`TextInput` always gives you a **string**, even with `keyboardType="number-pad"`. Validate the string, then convert it. This is the helper this repo uses in `product.schema.ts`:

```ts
const numberFromText = (label: string, { integer = false } = {}) =>
  z
    .string()
    .trim()
    .min(1, `${label} is required`)
    .refine((v) => !Number.isNaN(Number(v)), `${label} must be a number`)
    .transform(Number)
    .refine((v) => v >= 0, `${label} cannot be negative`)
    .refine((v) => !integer || Number.isInteger(v), `${label} must be a whole number`);

export const productFormSchema = z.object({
  price: numberFromText('Price').refine((v) => v > 0, 'Price must be greater than 0'),
  stock: numberFromText('Stock', { integer: true }),
});
// input:  { price: string; stock: string }
// output: { price: number; stock: number }
```

> Why not `z.coerce.number()`? Because `Number('')` is `0`, so an empty field silently becomes `0` and passes. Validating the string first gives a proper "is required" message.

### Choices: enum, boolean, checkbox that must be ticked

```ts
role: z.enum(['student', 'mentor', 'admin'], { error: 'Choose a role' }),
notifications: z.boolean(),
acceptTerms: z.literal(true, { error: 'You must accept the terms' }),
```

### Password + confirm password (cross-field validation)

Rules that compare two fields go on the **object**, and `path` says which field shows the error:

```ts
export const signUpSchema = z
  .object({
    email: z.email('Enter a valid email'),
    password: z
      .string()
      .min(8, 'At least 8 characters')
      .regex(/[A-Z]/, 'Add at least one capital letter')
      .regex(/[0-9]/, 'Add at least one number'),
    confirmPassword: z.string(),
  })
  .refine((data) => data.password === data.confirmPassword, {
    error: 'Passwords do not match',
    path: ['confirmPassword'], // show it under the confirm field
  });
```

### Dates

```ts
// From a date picker that gives you a Date
dueDate: z.date({ error: 'Pick a date' }).min(new Date(), 'Date must be in the future'),
```

### Conditional fields

"If delivery is `home`, an address is required":

```ts
export const checkoutSchema = z.discriminatedUnion('delivery', [
  z.object({ delivery: z.literal('pickup') }),
  z.object({
    delivery: z.literal('home'),
    address: z.string().trim().min(5, 'Enter your full address'),
  }),
]);
```

---

## A reusable input component with useController

Writing `<Controller ... render={...} />` for every field gets repetitive. Make one typed component and reuse it everywhere. `useController` is the hook version of `Controller`:

```tsx
// ControlledInput.tsx
import { useController, type Control, type FieldPath, type FieldValues } from 'react-hook-form';
import { Text, TextInput, View, type TextInputProps } from 'react-native';

type Props<T extends FieldValues> = Omit<TextInputProps, 'value' | 'onChangeText' | 'onBlur'> & {
  control: Control<T>;
  name: FieldPath<T>;
  label: string;
};

export function ControlledInput<T extends FieldValues>({
  control,
  name,
  label,
  ...inputProps
}: Props<T>) {
  const {
    field: { value, onChange, onBlur, ref },
    fieldState: { error },
  } = useController({ control, name });

  return (
    <View style={{ gap: 6 }}>
      <Text>{label}</Text>
      <TextInput
        ref={ref} // lets setFocus() and "focus first error" work
        value={value ?? ''}
        onChangeText={onChange}
        onBlur={onBlur}
        aria-invalid={!!error}
        style={{
          borderWidth: 1,
          borderColor: error ? 'red' : '#ccc',
          padding: 10,
          borderRadius: 8,
        }}
        {...inputProps}
      />
      {error ? <Text style={{ color: 'red' }}>{error.message}</Text> : null}
    </View>
  );
}
```

Now a whole form is short and readable, and `name` is type-checked (a typo like `name="emial"` is a compile error):

```tsx
<ControlledInput control={control} name="email" label="Email" keyboardType="email-address" autoCapitalize="none" />
<ControlledInput control={control} name="password" label="Password" secureTextEntry />
```

> In this repo the label + error layout is `FormField` (`src/shared/components/form-field.tsx`) and the inputs are the `Input` / `Textarea` primitives in `src/shared/ui`. Combine them the same way.

---

## Common patterns

### 1. Move to the next field and submit from the keyboard

Pass `ref` to the `TextInput` (as above), then use `setFocus`:

```tsx
const { control, handleSubmit, setFocus } = useForm<LoginValues>({ ... });

<ControlledInput
  control={control}
  name="email"
  label="Email"
  returnKeyType="next"
  onSubmitEditing={() => setFocus('password')}
  submitBehavior="submit" // keep the keyboard open while moving to the next field
/>
<ControlledInput
  control={control}
  name="password"
  label="Password"
  secureTextEntry
  returnKeyType="done"
  onSubmitEditing={submit} // const submit = () => void handleSubmit(onSubmit)();
/>
```

With `ref` connected, RHF also **focuses the first invalid field** automatically when a submit fails (`shouldFocusError: true` is the default).

### 2. Keep the keyboard from covering inputs

Wrap the form in `KeyboardAwareScrollView` from `react-native-keyboard-controller`:

```tsx
import { KeyboardAwareScrollView } from 'react-native-keyboard-controller';

<KeyboardAwareScrollView bottomOffset={24} keyboardShouldPersistTaps="handled">
  {/* fields */}
</KeyboardAwareScrollView>;
```

`keyboardShouldPersistTaps="handled"` means tapping the Submit button works on the first tap instead of only closing the keyboard.

### 3. Switch, checkbox, picker: anything with `value` + `onChange`

`Controller` works with _any_ component, not just text inputs:

```tsx
<Controller
  control={control}
  name="notifications"
  render={({ field: { value, onChange } }) => <Switch value={value} onValueChange={onChange} />}
/>
```

For a custom picker (a bottom sheet, a modal), call `onChange(selected)` and then `onBlur()` yourself so "touched" validation fires. That's how `CategoryPickerSheet` works in `product-form.tsx`.

### 4. React to what the user typed: `useWatch`

Show a live character counter, or show a field only when another field has a value:

```tsx
import { useWatch } from 'react-hook-form';

const delivery = useWatch({ control, name: 'delivery' });
const bio = useWatch({ control, name: 'bio' }) ?? '';

return (
  <>
    <Text>{bio.length}/160</Text>
    {delivery === 'home' && <ControlledInput control={control} name="address" label="Address" />}
  </>
);
```

`useWatch` re-renders **only the component that calls it**. Prefer it over `watch()` at the top of a big form, which re-renders everything on every keystroke.

### 5. Edit forms: load existing data with `reset` or `values`

When the data arrives asynchronously (for example from React Query), either reset the form once it loads:

```tsx
const { data: product } = useProduct(id);
const form = useForm<ProductFormInput, unknown, ProductFormValues>({
  resolver: zodResolver(productFormSchema),
  defaultValues: emptyProductForm,
});

useEffect(() => {
  if (product) form.reset(productToFormInput(product));
}, [product, form]);
```

…or, simpler, **only render the form when the data is ready** and pass it as `defaultValues`. This is what this repo does: the edit screen waits for the product, then renders `<ProductForm defaultValues={productToFormInput(product)} requireChanges />`. Combined with `isDirty`, the Save button stays disabled until the user changes something.

`reset()` also clears the form after a successful "create": call `reset()` in your submit handler, or watch `isSubmitSuccessful`.

### 6. Show server errors: `setError`

Validation in the app can't know everything: "this email is already registered" only the server knows. Map server errors back onto the form:

```tsx
const { control, handleSubmit, setError, formState: { errors } } = useForm<SignUpValues>({ ... });

const submitForm = handleSubmit(async (values) => {
  try {
    await signUp.mutateAsync(values);
  } catch (error) {
    if (isEmailTakenError(error)) {
      // Error under a specific field
      setError('email', { type: 'server', message: 'This email is already registered' }, { shouldFocus: true });
    } else {
      // Error for the whole form
      setError('root.serverError', { type: 'server', message: getErrorMessage(error) });
    }
  }
});
const submit = () => void submitForm();

{errors.root?.serverError && <Text style={{ color: 'red' }}>{errors.root.serverError.message}</Text>}
```

Errors set on `root` are **not** cleared by re-validation; they disappear on the next submit. (This repo's `ProductForm` uses a simple `useState` for the same idea, both work.)

### 7. Submit with React Query mutations

Keep the form ignorant of the API. The form takes an `onSubmit` prop; the screen supplies a mutation:

```tsx
// screen
const createProduct = useCreateProduct(); // React Query useMutation

<ProductForm
  defaultValues={emptyProductForm}
  submitLabel="Create product"
  onSubmit={async (values) => {
    const product = await createProduct.mutateAsync(values); // await -> isSubmitting stays true until done
    router.replace(catalogRoutes.detail(product.id));
  }}
/>;
```

Use **`mutateAsync`** (not `mutate`) inside `handleSubmit`, so the promise is awaited and `isSubmitting` stays `true` until the request finishes. That's what prevents double submits.

### 8. Dynamic lists: `useFieldArray`

For "add another phone number", "add ingredient", "add item to invoice":

```tsx
const schema = z.object({
  title: z.string().min(1, 'Title is required'),
  ingredients: z
    .array(z.object({ name: z.string().trim().min(1, 'Name is required') }))
    .min(1, 'Add at least one ingredient'),
});
type RecipeValues = z.infer<typeof schema>;

const {
  control,
  handleSubmit,
  formState: { errors },
} = useForm<RecipeValues>({
  resolver: zodResolver(schema),
  defaultValues: { title: '', ingredients: [{ name: '' }] },
});
const { fields, append, remove } = useFieldArray({ control, name: 'ingredients' });

return (
  <>
    {fields.map((field, index) => (
      <View key={field.id} style={{ flexDirection: 'row', gap: 8 }}>
        <View style={{ flex: 1 }}>
          <ControlledInput
            control={control}
            name={`ingredients.${index}.name`}
            label={`Ingredient ${index + 1}`}
          />
        </View>
        <Button title="Remove" onPress={() => remove(index)} />
      </View>
    ))}
    <Button title="Add ingredient" onPress={() => append({ name: '' })} />
    {errors.ingredients?.root && (
      <Text style={{ color: 'red' }}>{errors.ingredients.root.message}</Text>
    )}
  </>
);
```

Two rules: use **`field.id` as the `key`** (never the index), and each array item must be an **object** (`{ name: '' }`, not a plain string).

### 9. Big or multi-step forms: `FormProvider` + `useFormContext`

Passing `control` down through many components is tedious. Put the form in context once:

```tsx
const methods = useForm<SignUpValues>({ resolver: zodResolver(signUpSchema), defaultValues });

<FormProvider {...methods}>
  <AccountStep />
  <ProfileStep />
</FormProvider>;

// deep inside any child
function AccountStep() {
  const { control } = useFormContext<SignUpValues>();
  return <ControlledInput control={control} name="email" label="Email" />;
}
```

For a wizard, validate only the current step before going next:

```ts
const goNext = async () => {
  const ok = await methods.trigger(['email', 'password']); // validate just these fields
  if (ok) setStep((s) => s + 1);
};
```

### 10. One-time setup vs per-render

Define your schema **outside** the component (module level). Creating it inside the component makes a new schema on every render:

```ts
// ✅ module level
const schema = z.object({ ... });

export function MyForm() {
  const form = useForm({ resolver: zodResolver(schema) });
}
```

---

## How this project does it (the layered way)

This repo follows a vertical-slice, layered architecture (see [ARCHITECTURE.md](ARCHITECTURE.md)). Forms fit into it like this:

```
src/modules/catalog/
  data/
    product.schema.ts        ← Zod: API schema (server data) AND form schema (user input)
    product.service.ts       ← HTTP calls, validates responses with Zod
    product.queries.ts       ← React Query hooks (queries + mutations)
  components/
    product-form.tsx         ← useForm + zodResolver + Controller; knows nothing about the API
    category-picker-sheet.tsx
  features/
    create-product/
      create-product-screen.tsx  ← renders <ProductForm onSubmit={mutation} />
      use-create-product.ts      ← useMutation
    edit-product/ ...
```

Rules we follow:

1. **The Zod schema is the single source of truth.** `productFormSchema` lives in `data/product.schema.ts`, next to the API schema. Types come from it: `ProductFormInput = z.input<...>` (strings in the inputs) and `ProductFormValues = z.output<...>` (numbers, sent to the API).
2. **Form components don't know about the API.** `ProductForm` takes `defaultValues`, `submitLabel` and `onSubmit`. The screen passes a mutation. The same form is used for create _and_ edit.
3. **Mapping functions live with the schema.** `productToFormInput(product)` turns server data into form strings; `emptyProductForm` is the blank state.
4. **`mode: 'onTouched'`** for every form.
5. **UI primitives from `src/shared/ui`** (`Input`, `Textarea`, `Button`) inside the shared `FormField` (label + error/hint).
6. **Mobile polish:** `KeyboardAwareScrollView`, `keyboardShouldPersistTaps="handled"`, haptics on success/error, button disabled while `isSubmitting`.

Read `src/modules/catalog/components/product-form.tsx` and `src/modules/catalog/data/product.schema.ts` side by side after this guide; you'll recognise every piece.

---

## Common beginner mistakes

| Mistake                                                                        | What happens                                                                       | Fix                                                                           |
| ------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Using `register` with React Native `TextInput`                                 | Values never update                                                                | Use `Controller` / `useController`                                            |
| `onChange={onChange}` on `TextInput`                                           | The value becomes an event object                                                  | Use `onChangeText={onChange}`                                                 |
| `onPress={handleSubmit(onSubmit)}` in React Native                             | TypeScript error: RN press event isn't a web event                                 | `const submit = () => void handleSubmit(onSubmit)();` then `onPress={submit}` |
| Forgetting `onBlur={onBlur}`                                                   | `onTouched` / `onBlur` modes never show errors                                     | Always wire `onBlur`                                                          |
| No `defaultValues`                                                             | "uncontrolled to controlled" warnings, `reset()` and `isDirty` don't work properly | Always give every field a default (`''` for text)                             |
| `defaultValues: { age: 0 }` for a text input                                   | Type mismatch; `TextInput` needs a string                                          | Keep form values as strings, convert in Zod (`numberFromText`)                |
| `z.coerce.number()` for required numbers                                       | Empty field becomes `0` and passes                                                 | Validate the string first, then `.transform(Number)`                          |
| Mixing `resolver` and `rules`                                                  | `rules` are silently ignored                                                       | Put all rules in the schema                                                   |
| `mutate()` inside `handleSubmit`                                               | `isSubmitting` goes back to `false` immediately; double submits                    | `await mutation.mutateAsync(values)`                                          |
| Using `index` as the key in `useFieldArray`                                    | Inputs swap values when you remove an item                                         | `key={field.id}`                                                              |
| `watch()` at the top of a big form                                             | Whole form re-renders on every keystroke                                           | `useWatch` in a small child component                                         |
| Setting `defaultValues` from async data that isn't loaded yet                  | Form stays empty                                                                   | Render the form after loading, or call `reset(data)` when it arrives          |
| Zod 3 tutorials with Zod 4 (`message`, `required_error`, `z.string().email()`) | Deprecation warnings or type errors                                                | Use `error`, `z.email()`; see [Zod 4 notes](#zod-4-what-changed-from-zod-3)   |
| Schema created inside the component                                            | New schema every render                                                            | Define it at module level                                                     |

---

## Cheat sheet

```ts
// Setup
const { control, handleSubmit, reset, setError, setFocus, trigger, getValues, formState } =
  useForm<Input, unknown, Output>({
    resolver: zodResolver(schema),
    defaultValues,          // every field!
    mode: 'onTouched',      // when to validate
  });

// A field (React Native)
<Controller control={control} name="email"
  render={({ field: { value, onChange, onBlur, ref }, fieldState: { error } }) => (
    <TextInput ref={ref} value={value} onChangeText={onChange} onBlur={onBlur} />
  )} />

// A field (web)
<input {...register('email')} />

// Submit
const submit = () => void handleSubmit(onValid, onInvalid)(); // no event on RN
<Button onPress={submit} disabled={formState.isSubmitting} />                  // web: <form onSubmit={handleSubmit(onValid)}>

// Read values
const email = useWatch({ control, name: 'email' }); // reactive, re-renders this component only
const all = getValues();                             // one-off read, no re-render

// Change the form
reset(newValues);                         // load data / clear the form
setValue('email', 'a@b.com', { shouldValidate: true, shouldDirty: true });
setError('root.serverError', { message: 'Server said no' });
setFocus('email');
await trigger(['email', 'password']);     // validate some fields now

// Lists
const { fields, append, remove } = useFieldArray({ control, name: 'items' });

// Context
<FormProvider {...methods}> ... useFormContext() ... </FormProvider>
```

---

## Practice exercises

Work through these in order. Each builds on the previous one. Do them inside this repo (a new feature in an existing module, or a sandbox screen) so you also practise the project structure.

### Exercise 1: Login form (basics)

Build a login screen with **email** and **password**.

- [ ] Zod schema in a `*.schema.ts` file: valid email; password at least 8 characters
- [ ] `useForm` + `zodResolver` + `mode: 'onTouched'`
- [ ] Errors shown under each field
- [ ] "Next" on the email keyboard moves focus to password; "Done" submits
- [ ] Button shows "Signing in…" and is disabled while submitting (fake a 1-second API call)

### Exercise 2: Sign-up form (cross-field validation)

Add **name**, **email**, **password**, **confirm password**, **accept terms** (switch or checkbox).

- [ ] Password needs 8+ characters, one capital letter and one number; show each rule's message
- [ ] "Passwords do not match" appears under _confirm password_
- [ ] Submitting without accepting the terms shows an error
- [ ] Use a reusable `ControlledInput` (or `FormField` + `Input`) so no field repeats the `Controller` boilerplate

### Exercise 3: Profile form with numbers and optional fields

Fields: **age** (number pad), **website** (optional URL), **bio** (max 160 characters, with a live counter).

- [ ] `age` is a string in the form and a **number** in `onSubmit` (check with `console.log(typeof values.age)`)
- [ ] Empty `website` is allowed; `"abc"` is not
- [ ] Live `bio` counter with `useWatch`, turning red above 160

### Exercise 4: Edit form + server errors (with React Query)

Reuse the form from Exercise 3 for **editing**.

- [ ] Load existing data (a fake `useQuery` is fine) and pass it as `defaultValues`
- [ ] "Save" is disabled until something changed (`isDirty`)
- [ ] Submit with `mutateAsync`; if the fake API throws "username taken", show it under the field with `setError`; any other error goes to `root.serverError`

### Exercise 5: Dynamic list

A "Create invoice" form: **customer name** and a list of **items** (description + quantity + price).

- [ ] Add / remove items with `useFieldArray`, `key={field.id}`
- [ ] At least one item required
- [ ] Quantity and price use the `numberFromText` pattern
- [ ] Show a live **total** with `useWatch` on `items`

### Exercise 6: Two-step wizard

Split Exercise 2 into **Step 1: account** (email, password, confirm) and **Step 2: profile** (name, age).

- [ ] One `useForm` wrapped in `FormProvider`; each step uses `useFormContext`
- [ ] "Next" calls `trigger([...step 1 fields])` and only advances when valid
- [ ] "Back" keeps what the user typed

### Exercise 7 (in this repo): read and extend the product form

- [ ] Read `src/modules/catalog/components/product-form.tsx` and `src/modules/catalog/data/product.schema.ts` and explain to a colleague how `price` goes from `"12.50"` to `12.5`
- [ ] Add a **discount percentage** field (optional, 0–90, whole number) to `productFormSchema`, the form and `productToFormInput`
- [ ] Run `npm run validate` before opening your pull request

---

## References and further reading

### Official documentation (start here)

- [React Hook Form: Get started](https://react-hook-form.com/get-started) — the official tutorial; includes a [React Native section](https://react-hook-form.com/get-started#ReactNative)
- [useForm API](https://react-hook-form.com/docs/useform) — every option (`mode`, `defaultValues`, `values`, `resolver`, …)
- [Controller](https://react-hook-form.com/docs/usecontroller/controller) and [useController](https://react-hook-form.com/docs/usecontroller) — what you'll use for every React Native input
- [handleSubmit](https://react-hook-form.com/docs/useform/handlesubmit), [reset](https://react-hook-form.com/docs/useform/reset), [setError](https://react-hook-form.com/docs/useform/seterror)
- [useWatch](https://react-hook-form.com/docs/usewatch), [useFormState](https://react-hook-form.com/docs/useformstate), [useFieldArray](https://react-hook-form.com/docs/usefieldarray), [useFormContext](https://react-hook-form.com/docs/useformcontext)
- [Advanced usage](https://react-hook-form.com/advanced-usage) — accessibility, wizards, smart form components, performance
- [TypeScript support](https://react-hook-form.com/ts) and [FAQs](https://react-hook-form.com/faqs)
- [React Hook Form DevTools](https://react-hook-form.com/dev-tools) (web) — see form state live while you learn
- [@hookform/resolvers on GitHub](https://github.com/react-hook-form/resolvers) — `zodResolver`, `yupResolver`, `valibotResolver`, `standardSchemaResolver`
- [React Hook Form releases](https://github.com/react-hook-form/react-hook-form/releases) — what's new in each version (and the v8 beta)

### Zod

- [Zod documentation](https://zod.dev) and [Defining schemas (API)](https://zod.dev/api)
- [Introducing Zod 4](https://zod.dev/v4) and the [Zod 4 migration guide / changelog](https://zod.dev/v4/changelog) — read this if a tutorial uses Zod 3 syntax
- [Customizing errors in Zod](https://zod.dev/error-customization) — the `error` parameter, friendly messages
- [Total TypeScript: free Zod tutorial](https://www.totaltypescript.com/tutorials/zod) — interactive exercises by Matt Pocock

### Other validation libraries (for comparison)

- [Yup](https://github.com/jquense/yup) · [Valibot](https://valibot.dev) · [ArkType](https://arktype.io) · [Standard Schema](https://standardschema.dev)

### React Native specifics

- [React Native TextInput](https://reactnative.dev/docs/textinput) — `keyboardType`, `returnKeyType`, `autoComplete`, `secureTextEntry`
- [Expo: Keyboard handling guide](https://docs.expo.dev/guides/keyboard-handling/)
- [react-native-keyboard-controller docs](https://kirillzyusko.github.io/react-native-keyboard-controller/)

### Great articles to go deeper

- [TkDodo: React Query and Forms](https://tkdodo.eu/blog/react-query-and-forms) — how to combine server state and form state correctly (by the React Query maintainer)
- [Kent C. Dodds: Improve the performance of your React forms](https://epicreact.dev/improve-the-performance-of-your-react-forms) — why re-renders matter in forms
- [TanStack Form](https://tanstack.com/form/latest) — the alternative worth knowing about

### In this repository

- [`src/modules/catalog/components/product-form.tsx`](../src/modules/catalog/components/product-form.tsx) — the reference form
- [`src/modules/catalog/data/product.schema.ts`](../src/modules/catalog/data/product.schema.ts) — API schema + form schema side by side
- [`src/shared/components/form-field.tsx`](../src/shared/components/form-field.tsx) — label + error layout
- [LIBRARIES.md](LIBRARIES.md) · [ARCHITECTURE.md](ARCHITECTURE.md) · [Expo Router for Beginners](EXPO-ROUTER-FOR-BEGINNERS.md)

---

_If this guide helped you, keep it open next to your editor while you build your first few forms. After three or four forms, `useForm` + `Controller` + a Zod schema becomes second nature, and every new form is just a new schema._
