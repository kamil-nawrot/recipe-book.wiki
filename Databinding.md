**Databinding** is a form of communication between **TypeScript** code implementing actual business logic and static HTML template used for presentation. End user can only see this presentational layer of the application, so it must be able to consume data generated, calculated or acquired in any other way in **TypeScript** scripts. There is also a way of combining both approaches, called **two-way databinding**.

# One-way databinding

Sometimes we want to pass the information from **TypeScript** logic and output them in HTML. There are also cases when we want to register some interaction with the template and propagate it down to the **TypeScript**. In the former case we can choose one of two methods: **string interpolation** and **property binding**.

## String Interpolation

When we want to utilize some variables and display them to the user, the simplest method of achieving this result is to use string interpolation. This is a syntax for writing variable names available in the component directly into this component's template. **Angular** will recognize it and interprets by changing the string to the value of the referenced variable.

To make use of this form of databinding, we shall use double curly brackets notation in the template file:

```ts
{{ title }}
```

Consider the following example: in the component class body we specify property with the name `title` that stores the name of the application:

```ts
@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  title = 'Example Application';
}
```

Using string interpolation we can use this property value inside the template by writing:

```html
<main>
  <h1> Welcome to {{ title }}! </h1>
</main>
```

As a result, **Welcome to Example Application!** will be outputed to the user in the browser.

> **Note**: Any single-line expression that could be eventually evaluated to the string value can be written inside these curly braces.


## Property binding

Property binding is a way of setting HTML node properties using values from the **TypeScript** code. We can bind to any HTML property and set it to desired value. General syntax for property binding looks as follows:

```ts
[property] = "data"
```

For example, if we create a boolean variable in TS:

```ts
isButtonDisabled = true
```

we can attach this value to the button `disabled` property in the template:

```html
<button [disabled]="isButtonDisabled">Click me!</button>
```

With such settings, value of `disabled` property will be derived from the value of `isButtonDisabled` variable and the button will be unactive - user won't be able to interact with it. However, if the value of `isButtonDisabled` will change over time of application lifecycle, button will become active.

> **Note**: Any single-line expression that could be eventually evaluated to the value valid for a given property can be written inside these quotation marks.

### String properties

There is a special case in which we can use shorthand syntax for binding to a property. It concerns only properties of type `string`, when we pass a string value directly from the template. Instead of writing:

```html
<p [textProperty]="'Text'"> </p>
```

we can simple do it like this:

```html
<p textProperty="Text"> </p>
```

## Event binding

When we consider communication in the opposite direction: when HTML template propagates information to underlying **TypeScript** component, we can use **event binding**. Syntax is similar to property binding, but this time we shall use parentheses instead of square brackets.

```ts
(event) = "eventHandler()"
```

We can for example bind clicking event on the button:

```html
<button (click)="onClick()"></button>
```

And declare the code that will be triggered after the click inside the component class:

```ts
onClick() {
   console.log("Button was clicked!")
}
```

> **Note**: Names of events to which we can bind we should write without `on` prepend (e.g. `click` instead of `onclick`). On the other hand, event handler function names typically start with `on`.

### Passing data

Most events emit some data on the time of their occurance. We can capture this data and pass it to the event handler. We can do this using special notation during binding to an event.

```html
<button (click)="onClick($event)"></button>
```

Here, `$event` stores all the data emitted with the click event. We can then use this data in our handler:

```ts
onClick(event: Event) {
   console.log(event)
}
```

# Two-way databinding

In fact, two-way databinding is a combination of property binding and event binding. The syntax is also combination of these two:

```ts
[(ngModel)] = "expression"
```

Two-way binding allows us to:

- update data on the **TypeScript** side based on the data emitted by event triggered from the template,
- reflect changes to this data, done on the **TypeScript** side, in the template

on the same time. Using this method, we can keep data synchronised between both two layers. Change in any of them will be automatically reflected on the other.

We can use two-way binding for capturing input entered by the user and storing it in the variable, whlist having this variable value still visible in the input within the template.

Let's consider we have such variable defined in component class in **TypeScript**:

```ts
name = "Initial name"
```

And input for changing this name defined in the template:

```html
<input [(ngModel)]="serverName" />
```

With this configuration, on page load input will be filled with *Initial name* string, but every change user will made on this, will be stored in `name` variable.

> **Note**: `ngModel` is a special directive used to implement two-way databinding, a part of built-in `FormsModule`.