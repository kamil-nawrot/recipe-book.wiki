# Defining class

Class can be defined with static typing like this:

```ts
class Student {
  firstName: string,
  lastName: string,
  age: number,
  courses: string[]

  constructor(firstName: string, lastName: string, age: number, courses: string[]) {
    this.firstName = firstName
    this.lastName = lastName
    this.age = age
    this.courses = courses
  }

  enroll(courseName: string) {
    this.courses.push(courseName)
  }
}
```

And instantiated just like regular JavaScript class:

```ts
const student = new Student("John", "Doe", 32, ["mathematics", "physics"])
```

## Controlling access

Additionally, **TypeScript** provides a way to control the access to particular fields and method within the class using `private` and `public` keyword. By default, all properties are public, so they can be accessed from outside the class using dot notation. If this setting will be changed to private for some field, it wil be accessible only from inside the class.

```ts
class Student {
  firstName: string,
  lastName: string,
  age: number,
  private courses: string[]

  constructor(firstName: string, lastName: string, age: number, courses: string[]) {
    this.firstName = firstName
    this.lastName = lastName
    this.age = age
    this.courses = courses
  }

  enroll(courseName: string) {
    this.courses.push(courseName)
  }

  listCourses() {
    return this.courses.slice()
  }
}
```

## Shorthand for defining properties

To make the class definition more consise and readable, we can move properties definition into the constructor parameters. The class will look like the following:

```ts
class Student {
  constructor(
    public firstName: string, 
    public lastName: string, 
    public age: number, 
    private courses: string[]
  ) {}
}
```