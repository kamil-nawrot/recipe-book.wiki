<p align="center">
	<img width="250px" src="https://upload.wikimedia.org/wikipedia/commons/4/4c/Typescript_logo_2020.svg" />
</p>

# What is TypeScript?

> **TypeScript** is a superset to **JavaScript** that extends capabilities of the language by adding extra features to its vanilla version. 

> **TypeScript** is a programming language built on **JavaScript**.

## Static typing

Main difference between JS and TS is **strong and static typing system**. In JavaScript, specifiyng types for objects and variables in not required as it uses **dynamic typing** - types are assigned automatically, by JS engine at runtime. But in **TypeScript**, each entity must have its proper type. **TypeScript** is equipped with checker that will validate the code and verify if types are declared correctly, throwing an error otherwise. Thus, types are validated on the time of writing, and not on the time of running the code as it looks in case of JavaScript.

Technically, **TypeScript** is compiled to JavaScript on build time by Angular CLI.

### Example
Too see how **TypeScript** differs from plain JS, let's consider the following example (written without the use of TS):

```js
function add(a, b) {
  return a + b;
}

const result = add(2, 5)
console.log(result)
```

When we run this code, we will see that `7` was printed in the console. However, if we change the function call to:

```js
const result = add("2", "5")
console.log(result)
```

we will receive `25` as a result. Such inconsistency, where one functions may behave completely different when it receives other set of arguments, may lead to a lot of stress and unexpected issues, especially in case of large projects with many developers involved. And that's where **TypeScript** comes into play. We can refactor the `add()` function to accept only parameters of type `number`.

```ts
function add (a: number, b: number) {
  return a + b
}
```

Now, when someone will try to pass string to this function, they won't be able to compile the code and will see appropriate error message:

```diff
- Argument of type 'string' is not assignable to parameter of type 'number'.
```

## TypeScript and Angular

**TypeScript** can be used with any JavaScript-based web framework, however **Angular** is the one that embraces its features the most and in fact it's almost not possible _not to use_ **TypeScript** when developing **Angular** applications. When project is being generated with `ng new` command, **TypeScript** support is enabled within the project by default.
