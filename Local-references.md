# Definition

Sometimes, instead of setting up two-way binding for capturing some value from the view and then using it again in the template, it is possible to use **local referencing** mechanism to achieve this goal.

**Local reference** is an anchor to an HTML element within the template, we could use to extract data from this element's properties. We can create local reference using `#` syntax:

```html
<input type="text" #exampleInput />
```

And then use it anywhere on the template using this defined name.

> **Note**: Local references can be used **only** inside the template, not in the **TypeScript** code!

Local reference stores a whole HTML element (in case of input, of type `HTMLInputElement`) so in most cases we need to extract some properties from that node.

# Usage

## Passing reference to code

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

Using this technique, we can easily pass HTML elements from template to component class.

> ❗ **Note**: Template elements obtained in code via local references should not be modified in **TypeScript**! ❗ 

## Fetching reference with `@ViewChild()`

Using local references to pass HTML element to **TypeScript** code is one solution. But accessing the DOM directly from the component can be realized also using `ViewChild()` decorator. If we pass the name of local reference as its first argument, we will have `ElementRef` type property which is a wrapper on the actual HTML element fetched from the DOM.

```ts
@ViewChild("nameInput", { strict: true })
nameInputElement: ElementRef
```

In order to access the actual element, we shall use `nativeElement` property of `ElementRef`.

```ts
const value = nameInputElement.nativeElement.value
```

Not only local references can be passed to `@ViewChild()` - it accepts also names of other components or directives. In case of passing component name, the property will store `ElementRef` to the component element.

> ❗ **Note**: Template elements obtained in code via local references should not be modified in **TypeScript**! ❗

## Using references in lifecycle hooks

Starting from **Angular 9**, all `@ViewChild()` properties have `static` property set to `false` by default. This means that the query results will be dynamically resolved after change detection run. This is required especially when component structure is based on some conditions (declared f.e. in structural directives like `ngIf` or `ngFor`). If `{ static: true }` will be set, queries will be static and only static results will be visible.

From the practical point of view:
   - if `@ViewChild()` uses `{ static: false }`, local references can be used starting from `ngAfterViewInit()` hook,
   - if `@ViewChild()` uses `{ static: true }`, local references can be used even in `ngOnInit()`.

> ❗ **Note**: Same rule applies to `@ContentChild()` decorated properties that are by default available starting from `ngAfterContentInit()` hook. Wor more detailed info, go [here](/kamil-nawrot/recipe-book/wiki/Local-references) ❗ 