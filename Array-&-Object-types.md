# Arrays

In order to declare a variable for storing an array of primitive values, we shall do it this way:

```ts
let shoppingList: string[]
const users: number[] = [100017, 100056, 100099]
```

# Objects

If we will try to store an object, writing this operation like this will be correct for TS compiler, as it by default assigns the type of `any` to the `person` variable:

```ts
let person
person = {
  name: 'John',
  age: 34
}
```

However, that is the exact same result that we could achieve using plain JavaScript, so there would be no reason to use **TypeScript** at all. Thus, this is approach that shall be avoided. Instead, `person` type shall be defined explicitly to store `name` of type `string`, and `age` of type `number`. It can be achieved with this syntax:

```ts
let person: {
  name: string,
  age: number
}
```

Now, any attempt to assign object with different pattern of fields will result in an error.

# Arrays of Objects

Combining two before-mentioned types to store arrays of objects is straightforward and can be written as:

```ts
let peopleList: {
  name: string,
  age: number
}[]
```

# Changes

Complex types are not stored directly in memory. Instead, variables stores only reference to an object located elsewhere. Thus, when the value of some object property changes, the reference remains the same.
