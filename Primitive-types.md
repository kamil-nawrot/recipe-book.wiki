# Primitives

## Types of Primitives

**Primitive** is a data that is not an object and does not contain any methods. In JavaScript, there are seven primitive types:
- `string`
- `number`
- `boolean`
- `bigint`
- `symbol`
- `undefined`
- `null`

> **Note**: Names of primitive types start with lowercase letter and they have corresponding object versions (f.e. `String`, `Number`) starting with uppercase letter.

## Declaring Primitives

In **TypeScript**, we can assign primitive type to a given variable at the time of declaration:

```ts
let index: number
let name: string = "John Doe"
const isLoaded: boolean = true
```

Now, when anyone will try to assign value of different type to these variables, it will result in a compiler error.

## Changes

Primitive types are stored directly in-memory, so change of their value equals the change of all entities referencing them.