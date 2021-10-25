# Syntax

**Directives** are instructions in the DOM. In fact, component are technically directives - directives with a template. But there are also directive without a template. Typically, directives uses attribute selector, but it's the same rule as in case of components selectors. 

We can create directive using `@Directive` decorator:

```ts
@Directive({
  selector: '[customDirective]'
})
export class CustomDirective {
  (...)
}
```

and laverage it in the template:

```html
<div customDirective> Content </div>
```

## Types of directives

There are two main types of directives:

   - attribute directives - directives that affect only properties of the element on which the are used; syntax looks just like syntax for attributes,
   - structural directives - directives that modify DOM structure; their name must be prepended with `*`.

> ❗  **Note**: Only one structural directive may be appliad to single element! ❗ 

# Built-in directives

Probably more important than creating custom directives is the knowledge of how to use the most useful built-in ones.

## `ngIf`

Directive `ngIf` is used to display parts of the template conditionally. Tags with this directive will be rendered in browser only if the condition passed to `ngIf` evaluates to `true`.

```html
<p *ngIf="isVisible"> Conditionally visible paragraph </p>
```

In the above example, the paragraph will be displayed only if `isVisible` flag will be set to `true` in **TypeScript** component class code.

Asterisk (`*`) is required as `ngIf` is a structural directive (meaning it modifies the structure of the DOM by adding or not adding a node to it) and using it this way is in fact a shorthand. Expanded syntax of the same example looks like this:

```html
<ng-template [ngIf]="isVisible">
  <p> Conditionally visible paragraph </p>
</ng-template>
```

### `else` block

To take into consideration the opposite result of a given condition, we must have an `else` clause together with initial `if`. In **Angular**, we can define it in the template using `<ng-template>` and local references. We must wrap nodes that should be displayed when `ngIf` condition is not met in `<ng-template>` and give it a unique name using `#` syntax. Then, we must enhance out `ngIf` condition by adding `else` clause followed by the name of the `elseBlock` template.

```html
<p *ngIf="isVisible; else elseBlock"> Conditionally visible paragraph </p>
<ng-template #elseBlock>
  <p> Alternative paragraph </p>
</ng-template>
```

> **Note**: `else` block template may appear anywhere in the template, however for the sake of usability it's est to add it just after `ngIf` clause which references it.

## `ngStyle`

Another type of directives are **attribute directives**. Unline structural directives that impact the structure of the whole DOM, attribute directives only affect node they are defined on. They can be used in similar way as property binding.

One example of such directive is `ngStyle` - used for applying dynamic styling to nodes based on some conditions:

```html
<p [ngStyle]="{ color: getColor() }"> Conditionally styled paragraph </p>
```

> ❗ **Note**: Square brackets (`[]`) are not part of the directive name. They are used to bind to directive property with `ngStyle` name. ❗ 

`[ngStyle]` property accepts objects with pairs of style property names and their values. We can use camel-case notation for style properties (e.g. `backgroundColor`, `fontSize`) or names used within CSS stylesheets (`background-color`, `font-size`). **In the latter case it's important to remember to wrap property names in quotes**.

`ngStyle` directive shall be used only to apply dynamic styles that may change during app runtime. Static styling shall be applied using classic CSS stylesheets.

## `ngClass`

Another way of styling components dynamically is `ngClass` directive. It works similarly to `ngStyle`: we also bind to the `ngClass` property of the directive using square brackets syntax and pass an object to this property. This time, key values represent CSS classes and values - conditions that must be fulfilled in order to add this class to the node.

```html
<section [ngClass]="{ 'alert-success': isDone, 'alert-fail': !isDone }">
  {{ resultMessage }}
</section>
```

Alert will have `alert-success` class if `isDone` flag in code has value of `true`, and `alert-fail` class otherwise. As with styles, `ngClass` shall only be used to work with dynamic classes, not for static styling.

## `ngFor`

Often we need to display a list of components stored in an array in the **TypeScript** code. For this, `ngFor` directive is the best candidate. It is a structural directive that is able to iterate through arrays of item and display specified component associated with every single item on the list. We can use it like this:

```html
<article id="alerts-list">
  <app-alert *ngFor="let alert of alerts"> </app-alert>
</article>
```

where `app-alert` is a component that displays single alert message, and `alerts` is a list of all alert components stored in **TypeScript**. When we will add a new entry to the `alerts` array, list displayed in the browser will update accordingly. This statement:

`let alert of alerts`

is a form of `for ... of` loop, `alert` being temporary variable representing single record from `alerts`.

### Index value

We can access to the index of current item processed by `ngFor` by extending the syntax a little bit:

```html
<article id="alerts-list">
  <app-alert *ngFor="let alert of alerts; index as i"> </app-alert>
</article>
```

If we add this `index as i` statement, we shall be able to use `i` variable anywhere within the node with `ngFor` to get access to the index of current item on the list.

## `ngSwitch`

Sometimes condition on which what shall be displayed to the end user cannot be reduced to binary problem. When number of possible cases is bigger, we shall use `ngSwitch` structural directive. It works like a normal switch in JavaScript or any other language: select one of possible cases based on some declared value.

```html
<section [ngSwitch]="value">
  <p *ngSwitchCase="first"> First case </p>
  <p *ngSwitchCase="second"> Second case </p>
  <p *ngSwitchCase="third"> Third case </p>
  <p *ngSwitchDefault"> Default case </p>
</section>
```

With `ngSwitch` we can displayed one of paragraphs based on the current value of `value` property in component class. Only one of all defined cases will be displayed eventually.

# Custom directives

Custom directives can be created just like components, but using `@Directive()` decorator. Just like component, each directive must be included in `declarations` array in appropriate module to be accesible. 

## Creating new directive

New directive file can be created manually by adding new file `<directive-name>.directive.ts`. Directives do not have their tample, so HTML and CSS parts files are not used. Alternatively, directive can be generated using CLI commands:

`ng generate directive <directive-name>` \
`ng g d <directive-name`

## Attribute directives

In case of **attribute directives**, `selector` most often will have the form of attribute (`[]` syntax). Directive can gain access to the element on which it is defined by using property of type `ElementRef` defined in the constructor.

```ts
@Directive({
  selector: '[appHighlight]'
})
export class Highlight implements OnInit {
  constructor(private elementToHighlight: ElementRef) {}

  ngOnInit() {
    this.elementToHighlight.nativeElement.backgroundColor = "yellow"
  }
}
```

> **Note**: Custom directives names often start with `app` and use camelCase notation.

Then, modifications of referenced HTML element can be performed inside `ngOnInit()` hook. **However, it is not recommended solution!**. 

### Renderer

Better approach is to use `Renderer`. It provides wrapper for operations on HTML elements accessed with local references.

```ts
@Directive({
  selector: '[appHighlight]'
})
export class Highlight implements OnInit {
  constructor(private elementToHighlight: ElementRef, private renderer: Renderer2) {}

  ngOnInit() {
    this.renderer.setStyle(this.elementToHighlight.nativeElement, "background-color", "yellow")
  }
}
```

Of course, `Renderer` supports much more operation than just setting styling. It can be used to modify DOM structure by adding, removing or modifying child nodes, setting attributes, classes and styles, and even starting event listener on a given element. List of all `Renderer`'s method can be found i [official documentation](https://angular.io/api/core/Renderer2).

## Structural directives

Unlike **attribute directives**, **structural directives** have real impact on the structure of the DOM being rendered. Their usage in the template differs from **attribute directives** by the asterisk (`*`) symbol. However, in fact it is only a *syntactic sugar*, intended to help developers to write more concise, readable code. It is not a mechanism of **Angular** itself. 

Under the hood, directives annotated with `*` are transformed to something that uses actual **Angular** features, like property binding. So, if we write `ngIf` directive like this:

```html
<p *ngIf="isVisible"> Conditionally visible paragraph </p>
```

It is transformed by the framework to look like this:

```html
<p>
  <ng-template [ngIf]="isVisible"> Conditionally visible paragraph </ng-template>
</p>
```

Structural directive creation process is the same as for any other directive, but we can use two additional properties: `templateRef` and `viewContainerRef`. They can be initialized within the constructor. Let's try to create custom structural directive `Unless` that will be the opposite of `ngIf` - it will display inner content if the condition passed to it will evaluate to `false`.

```ts
@Directive({
  selector: "[appUnless]"
})
export class UnlessDirective {
  constructor(private templateRef: TemplateRef<any>, private viewContainerRef: ViewContainerRef) {}
}
```

`templateRef` gives us access to underlying `<ng-template>` contents, and `viewContainerRef` is for accessing the view container, where template should be injected. We can now add bound input property that will be also a **setter** (so each time its value changes, this function will run):

```ts
@Input("appUnless") set unless(condition: boolean) {
  if(!condition) 
    this.viewContainerRef.createEmbeddedView(this.templateRef)
  else 
    this.viewContainerRef.clear()
}
```

This way, with each change of the `condition` value, directive will either:

   - inject `<ng-template>` to the view container using `createEmbeddedView()` function with `templateRef` argument - content will be displayed,
   - clear view container using `clear()` function - content will not be displayed at all.

## Binding to host element

### `@HostListener()`

Example presented above is in fact a static change of the component attributes done by directive. The same result could be achieved using much simpler methods like just writing appropriate styles within CSS sheet. More reasonable usecase is when we want to dynamically modify the element's attribute as a response to events emitted from that element. For this purpose, we can use `@HostListener` decorator to create function property that will listen to events emmited by host element and react to them. If we move `setStyle()` to those functions:

```ts
@Directive({
  selector: '[appHighlight]'
})
export class Highlight {
  constructor(private elementToHighlight: ElementRef, private renderer: Renderer2) {}
  
  @HostListener("mouseenter") onMouseIn() { this.renderer.setStyle(this.elementToHighlight.nativeElement, "background-color": "yellow" }
  @HostListener("mouseleave") onMouseOut() { this.renderer.setStyle(this.elementToHighlight.nativeElement, "background-color": "inherit" }
}
```

we will achieving dynamic highlighting of currently hovered elements. When mouse enter an element (`mouseenter` built-in JS event), its background color is changed by `setStyle()`. When cursor leaves area of that element, `mouseleave` event is fired in the host, that are then captured by `@HostListener` and color change is reverted to initial state.

### `@HostBinding()`

In a similar fashion as binding to host events, we can bind to host element properties. For this, `@HostBinding()` decorator should be leveraged. We can refactor `Highlight` directive to use property binding instead of using `Renderer`'s function:

```ts
@Directive({
  selector: '[appHighlight]'
})
export class Highlight {
  @HostBinding("style.backgroundColor") backgroundColor: string
  
  @HostListener("mouseenter") onMouseIn() { this.backgroundColor = "yellow" }
  @HostListener("mouseleave") onMouseOut() { this.backgroundColor = "inherit" }
}
```

If directive should only impact elements properties, it looks like using `@HostBinding()` is a bit cleanar solution that `Renderer`. However, both approaches are equally valid and good.

## Binding to directive

As in case of components, directives can have their own properties and events we can bind to from outside. Mechanisms that realizes databinding remains the same.

### Property binding

To bind to a custom directive property, first we need to create one decorated with `@Input()`:

```ts
@Directive({
  selector: '[appHighlight]'
})
export class Highlight {
  @Input() color: string = "inherit"
}
```

And then bind to it from the element tag in the template on which the directive is used:

```html
<p appHighlight [color]="'lightblue'"> Paragraph using directive for highlighting </p>
```

> **Note**: If type of custom property is a string, we need to pass it as a string inside double quotation marks (second pair of quotes required) or make use of [shorthand syntax](/kamil-nawrot/recipe-book/wiki/Databinding#string-properties)!

To make syntax more concise and readable, especially in case when directive has only one main input property, we can alias it to match the name of the directive like so:

```ts
@Directive({
  selector: '[appHighlight]'
})
export class Highlight {
  @Input("appHighlight") color: string = "inherit"
}
```

In this configuration, we should be able to pass value to this property and declare the directive in one expression:

```html
<p [appHighlight]="'lightblue'"> Paragraph using directive for highlighting </p>
```

or with shorthand syntax:

```html
<p appHighlight="lightblue"> Paragraph using directive for highlighting </p>
```
