Interfaces are object type definitions - schemas of objects that can be instantiated in the future. In their most basic form they can be written like this:

```ts
interface IPerson {
  firstName: string
  lastName: string
  age: number
  
  greet: () => void
}
```

However, in such form `interface` is exactly the same as `type` keyword and they can be used interchangeably. What distinguishes interfaces from type aliases is the possibility to use tham together with classes.

We can define class to implement given interface - then it will have to implement all fields and methods declared in that interface.

```ts
class Student implements IPerson {
  constructor(public firstName: string, public lastName: string, public age: number) {}
  greet() {
    console.log("Hello!");
  }
}
```

> **Note**: Common convention is to add capital `I` at the beggining of interface name to distinguish it from class.