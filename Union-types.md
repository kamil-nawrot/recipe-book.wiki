It's not always possible scenario that a variable will be able to store values of only one type through the whole application lifecycle. Sometimes it's necessary to allow variable to store values of multiple types. Specifying union types looks like this:

```ts
let nameOrId: string | number = "John"
nameOrId = 100017
```

Above code shall be compiled without any errors as we allowed `nameOrId` variable to store both strings and numbers.

Same syntax may be used if we want to declare a value to be either string or array of strings in case of multiple values:

```ts
let users: string | string[] = "John"
users = ["John", "Jane"]
```