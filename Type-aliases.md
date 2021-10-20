To make certain types much more reusable, **TypeScript** offers a way of storing type definitions under alias name. This allows to refer only to this alias when using a type instead of repeating its whole definition each time it's utilized.

To declare an alias, `type` keyword shall be used:

```ts
type Person = {
  name: string,
  age: number
}
```

After such declaration, we can use this custom type in the same way as any other built-in type:

```ts
let user: Person = {
  name: "John",
  age = 34
}
```

Aliases can be also used in array type declarations without any additional modifications:

```ts
let users: Person[]
```

> **Note**: Aliases are pure **TypeScript** construct introduced for the sake of readability and for developer convenience, so they will vanish after compilation.