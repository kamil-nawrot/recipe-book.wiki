In some cases, when we do not spoecify the type explicitly, **TypeScript** is able to figure out the optimal type using its internal inference rules. Declaration like this:

```ts
let x = 8
```

will automatically assign type `number` to variable `x`. Further attempts to assign value of other type to `x` will produce an error.

> **Note**: Type inference shall be laveraged whenever it will produce identical effects as explicit type declaration to avoid redundancy.