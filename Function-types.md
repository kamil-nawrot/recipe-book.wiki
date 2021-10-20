# Types in functions

Typing relates to function in several places. It is possible to assign types to:
- function parameters
- return value

## Function parameters types

Considering the `add()` function, we can specify types for both parameters using such syntax:

```ts
function add(a: number, b: number) {
  return a + b
}
```

## Specifying return value type

In this case, type of the return value will be infered from the types of input parameters so there is no need to specify it explicitly. However, just to present the syntax, we can refactor this function to be:

```ts
function add(a: number, b: number): number {
  return a + b
}
```

## Functions without return value

If function does not return any value, `void` type can be used to declare this:

```ts
function printLog(message: any): void {
  console.log(message)
}
```

# Generics

When we are bulding our applications with reusability in mind, many situations happen, where one function is used to consume data of many types instead of many functions implemented for every single type separately. Let's consider simple function that will be responsible for appending new value to an existing array and returning updated array. Such function shall be able to work on any type of input data, thus we can write it like this:

```ts
function appendValue(array: any[], value: any) {
  return [...array, value]
}
```

If we will pass an array of numbers and additional number to add to this array, as a result we will receive updated array, but of type `any[]`. Using such function will eliminate all benefits we have from writing in **TypeScript**. When we use `any` we are loosing the information about the type of input parameters, as they are not visible in the output.

Solution to that problem are **generics**. They are a way to capture the type of the input and reflect it in the output. The same function written with **generics** will look like this:

```ts
function appendValue<Type>(array: Type[], value: Type) {
  return [...array, value]
}
```

Additional parameter `Type` stores the type of the input and is available only in the context of this particular function. Function written this way will return updated array of type that is the same as the type of the input array.
