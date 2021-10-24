Sometimes, instead of setting up two-way binding for capturing some value from the view and then using it again in the template, it is possible to use **local referencing** mechanism to achieve this goal.

**Local reference** is an anchor to an HTML element within the template, we could use to extract data from this element's properties. We can create local reference using `#` syntax:

```html
<input type="text" #exampleInput />
```

And then use it anywhere on the template using this defined name.

> **Note**: Local references can be used **only** inside the template, not in the **TypeScript** code!

Local reference stores a whole HTML element (in case of input, of type `HTMLInputElement`) so in most cases we need to extract some properties from that node.

### Example

One common scenario in which local referencing may be useful, is sending value from input field on button click. We can simply reference the input element a pass this reference to a click handler function.

```html
<input type="text" id="name" #nameInput />
<button (click)="onClick(nameInput)"> Send </button>
```

```ts
export class CustomComponent {
  onClick(nameInput: HTMLInputElement) {
    const value = nameInput.value
    (...)
  }
}
```