# Definition

**Pipes** are built-in **Angular** feature that can be used for transforming various types of output in organized manner. **Pipes** allow to change values of properties only for the purpose of presenting them - value stored within a property or any other variable will remain unchanged.

# Usage

## Utilizing pipes in the template

The basic use case of **pipe** mechanism is transforming string values within the string interpolation brackets inside the HTML template. Let's assume we have `username` stored in component property:

```ts
username: "John Doe"
```

And we want to display it on the template using string interpolation:

```html
<h1> {{ username }} </h1>
```

Now, we would like to display this value using uppercase letters, but without changing the value of the `username` property. We can achieve this using built-in `uppercase` **pipe** with the following syntax:

```html
<h1> {{ username | uppercase }} </h1>
```

With this in place, the end user will see `JOHN DOE` printed in the browser.

## Parametrizing pipes

**Pipes** can accept none, one, or multiple parameters. We can pass parameters to pipes using colon after pipe name and then value of the parameter.

```html
<span> {{ currentDate | date : "fullDate" }} </span>
```

> ❗ **Note**: Each pipe accepts different set of parameters! ❗ 

## Chaining multiple pipes

**Pipes** can be easily chained to create multi-stage output transformation. We can do this by simply using `|` syntax multiple times.

```html
<span> {{ currentDate | date : "fullDate" | uppercase }} </span>
```

**Pipes** are always parsed from left to right, which means that the order of them can influence the final result or cause an error. That's why it's important to chain pipes in the same order as desired output transformations should happen.

# Built-in pipes

**Angular** has some basic built-in pipes for modifying the output, including:

   - `uppercase` and `lowercase` - work like `toUppercase()` and `toLowerCase()` methods in JavaScript - transform the string chain to use uppercase or lowercase letters, respectively;
   - `date` - used for parsing date strings;
   - `currency` - for dealing with monetary values;
   - `slice` - used for slicing part of the output;

List of all built-in **pipes**, their parameters and usage notes can be found in the [official documentation](https://angular.io/api?query=pipe&type=pipe)

## `async` pipe

There is one especially useful built-in **pipe** - `async`. We can use it whenever we have to deal with asynchronous action, where we need to wait for some data, wrapped within a Promise or an Observable. With `async` pipe, we can use Promise or Observable within the template, and after it will return data, returned value will be displayed.

```ts
const status = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve("finished")
  })
})
```

If we now try to display `status` in the template:

```html
<p> Current status: {{ status }} </p>
```

We will see `Current status: [Object object]` as a result, because `status` is a Promise - object that cannot be displayed as a string. But if we include `async` pipe:

```html
<p> Current status: {{ status | async }} </p>
```

It will detect that we have to deal with a Promise, and display nothing until it will be resolved, when `Current status: finished` will appear on the screen.

> **Note**: `async` pipe can be also used together with Observables!

# Custom pipes

If built-in **pipes** cannot suit our needs, we can create our own **pipe**. **Pipe** can be created using CLI command:

`ng generate pipe <pipe-name>` \
`ng g p <pipe-name>`

Or manually, by creating `<pipe-name>.pipe.ts` file with the following content:

```ts
@Pipe({
  name: "custom"
})
export class CustomPipe implements PipeTransform {
  transform(value: any): any {
    (...)
    return updatedValue
  }
}
```
> ❗ **Note**: Each pipe must be also included in module's `declarations` array! ❗ 

`transform()` method takes value of entity defined before the pipe in the template, plus optional arguments, and returns transformed value. Custom **pipe** can be used exactly the same as any built-in pipe, using its name specified inside the `@Pipe()` decorator:

```html
<h1> {{ username | custom }} </h1>
```

### Parameterizing custom pipe

We can update custom **pipe** to accept any number of parameters that will be used inside `transform()` function to tune its behaviour. To do this, we must first add second argument to this function in **pipe** class definition:

```ts
@Pipe({
  name: "custom"
})
export class CustomPipe implements PipeTransform {
  transform(value: any, args: any): any {
    (...)
    return updatedValue
  }
}
```

If we want to accept more than one parameter, `args` may have array type and we can use subsequent parameters using their index. Passing parameter in the template looks the same as in case of built-in **pipes**:

```html
<h1> {{ username | custom: <parameter> }} </h1>
```

---

Pipes can be used not only to transform values inside string interpolation. We can use them to modify any kind of output in the template - for example templates returned by `ngIf` and `ngFor` directives. We can for example build a pipe that will filter users based on their name and include it in the template like this:

```html
<section *ngFor="let user of users | filter: 'John'">
  <h1> {{ user.name | uppercase }} </h1>
  <p> {{ user.description }} </p>
</section>
```

# Purity

One important characteristic of **pipe** is its purity. By default, all **pipes** are pure. This means, that `transform()` method is invoked only when values of parameters passed to the pipe change. However, if pipe output relies on other porperties from outside its argument list, this may lead to inconsistencies between desired outcomes and actual behaviour.

This setting can be overwritten, to make the **pipe** run for every data change. We can do this inside `@Pipe()` decorator:

```ts
@Pipe({
  name: "custom",
  pure: false
})
export class CustomPipe implements PipeTransform {
  transform(value: any) {
    (...)
  }
}
```

> ❗ **Note**: Executing pipe on every data change may lead to significant resource usage and slow down your application, so it should be used with caution! ❗ 