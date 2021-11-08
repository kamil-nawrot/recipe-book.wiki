# Definition

**Components** are key elements of the **Angular** framework. They are single building blocks of the application. Each component consists of the following parts:

- an **HTML** template describing the structure of the component within the DOM tree,
- **TypeScript** class defining its behaviour,
- selector name defining how to use component within other components' templates,
- optionally, **CSS** stylesheet linked with the template.

# Structure

Each component has its own directory in `src` folder with the following structure: \
` | src/` \
` | --- <component-name>/` \
` | ------ <component-name>.component.html` \
` | ------ <component-name>.component.css` \
` | ------ <component-name>.component.ts` \
` | ------ <component-name>.component.spec.ts`

## Component class

Component is defined in **TypeScript** as a class precedeed with appropriate `@Component` **decorator**. Initial `App` component without any logic can look like this:

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  title = 'recipe-book';
}
```

Instead of `templateUrl`, template can be defined in place (not in separate file) using `template` property. `styleUrls` array is optional and can be omitted, or replaced with `styles` property for defining styling inline.

> **Note**: Selector names must be unique and cannot overwrite built-in HTML tags. Their name is typically starting with `app-`.

### Component selector

Selector used in `@Component` decorated in most cases selects just the tagname, they same way we select built-in HTML tags in CSS. But it may be other valid CSS selector. For example, if we change declaration in `@Component` to:

```ts
@Component({
  selector: '[app-custom-component]',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
```

> **Note**: `[]` syntax is CSS selector for attributes

we shall be able to use our `CustomComponent` in a template like this:

```html
<div app-custom-component></div>
```

Or, if we change the `selector` to select by class:

```ts
@Component({
  selector: '.app-custom-component',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
```

we could then use our component in this way:

```html
<div class="app-custom-component"></div>
```

> ❗ **Note**: Not all selector are supported by **Angular**! You cannot select components by ID or pseudoelements (like `:after` or `:hover`)! ❗ 

### Component constructor

Constructor is a method built-in to any component that is called once whenever given component is instantiated. Constructor is often used to initialize the component's fields with values. Syntax for construction method looks as follows:

```ts
constructor() {}
```

The is a shorthand method for creating and initializing class fields directly in the constructor:

```ts
constructor(private name: string, public age: number) {}
```

## Nesting
Unlike the root `AppComponent`, other custom components will not be included in `index.html` file directly. Instead, their selectors will be used in `App` component template, or in other parent components that will be eventually included in `App` template, which is the only one used directly in `index.html`.

# Usage

## Creating new component

New components can be easily creating with the help of Angular CLI. Running the following command:

`ng generate component <component-name>`

or shorthand version:

`ng g c <component-name>`

will create all files with boilerplate code required for the component. All files can be also created manually.

## Registering component in module

Entire application is divided into packages, called **modules**, used for bundling individual components. In smaller project, typically the only module is initial `AppModule`. Technically, module is also an **TypeScript** class, decorated with `@NgModule`. Initial configuration may look like this:

```ts
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';

import { AppComponent } from './app.component';

@NgModule({
  declarations: [
    AppComponent,
  ],
  imports: [
    BrowserModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }

```

There are four porperties associated with a module:
- `declarations` - list of all components register within the module,
- `imports` - list of external modules imported to this module (mostly built-in Angular modules),
- `providers`
- `bootstrap` - list of components that needs to be bootstraped when the whole module is starting,

To make new component recognizable by the `AppModule` it is sufficient to add it to `declarations` array. When we generate new component using Angular CLI, this is done automatically.

## Using component

When component is correctly created and register in module, we can use its selector in templates. For example, we can include `app-custom-component` in `app-component` template:

```html
<app-custom-component></app-custom-component>
```

## Styling component

We can add classes to the component selector using exactly the same syntax as in normal HTML:

```html
<app-custom-component class="component-class__wrapper"></app-custom-component>
```

> **Note**: Only styles declared in component's `styleUrls` property will be recognizable in the template!

# Communication

Communication between components is crucial in developing almost any application. Passing data between various blocks of the app can be implemented using the same techniques as in case of databinding but instead of binding to built-in properties of elements and capturing built-in events, we can create and use custom properties and emit own events to leverage the databinding.

## Custom properties

Binding to custom component's properties may be used to pass data from a parent component to its child. In the parent template, where we are rendering a child component using its selector, we can bind to this component property of choice and pass to it the data present in parent.

Let's assume we have some object defined in parent component:

```ts
export class ParentComponent {
  parentElement = { type: "student", name: "John Doe", id: 10044 }
}
```

And child component has `element` property of the same type defined. We can then, in parent's template, bind to this property by doing:

```html
<app-child-component [element]="parentElement"></app-child-component>
```

This way, `parentElement` will be passed to child and accessible using child's `element`. **For this to work, child `element` property must be decorated with `@Input()` decorator!**

```ts
export class ChildComponent {
  @Input()
  element: { type: string, name: string, id: number }
}
```
> ❗ **Note**: By default, all properties of the component are available only within its own scope, so `@Input()` decorator is **required** for properties we want to bind to! ❗

### Aliases

By default, binding to input properties of a child component uses the same name as the property within this component. If the child has property named `element`, we must write `[element]` in the parent's template to bind to it. However, this may be configured. We can pass an additional argument to `@Input` decorator, of type string, to create an alias for the property - the name that will be used to bind to it from outside the component. So if we modify `ChildComponent` to be:

```ts
export class ChildComponent {
  @Input("childElem")
  element: { type: string, name: string, id: number }
}
```

Then, in every other component, we must use `childElem` name to reference `element` property:

```html
<app-child-component [childElem]="parentElement"></app-child-component>
```

> **Note**: If alias is created, original property name **cannot** be used anymore to bind to it.

## Custom events

To implement communication in the opposite direction - from child component up to its parent - emitting custom events is the way to go. Again, it works similarly to using built-in events. In order to bind to a custom event we must:

1. Create event emitter as a property in the child component:
```ts
addRecord = new EventEmitter<Record>()
```
`EventEmitter` is a generic type, thus we shall pass the type of the data we want to send together with this event in `<>`.

2. Emit event from the child component when it should be trigerred:
```ts
addRecord.emit(new Record(name: recordName, type: recordType))
```
`emit()` function fires custom event loaded with data provided as argument.

3. Bind to the custom event in parent component's template, so it will be captured when emitted:
```html
<app-child-component (addRecord)="onRecordAdded($event)"></app-child-component>
```

4. Handle captured event inside parent component, in function provided in previous step:
```ts
onRecordAdded(record: Record) {
  (...)
}
```

### Aliases

Exactly as in case of custom properties, custom event can also have aliases.

```ts
export class ChildComponent {
  @Output("childEvent")
  addRecord = new EventEmitter<Record>()
}
```

> **Note**: If alias is created, original event name **cannot** be used anymore to bind to it.

# Lifecycle

Each component has its own lifecycle - from initialization to destroying. **Angular** performs the process of component initialization, updates and removing in several steps. Each of these steps has its own hook which we can use if we want to change the default behaviour on this particular step.

## Order of functions

During component lifecycle, **Angular** calls these functions in the following order:

   - `constructor`
   - `ngOnChanges` - first function call during initialization, also called on each change in properties decorated with `@Input()`;
   - `ngOnInit` - called after constructor, *only once*; 
   - `ngDoCheck` - called each time detection run is fired, when framework detects possible changes to component's tamplate or properties;
   - `ngAfterContentInit` - called **once** when external content projected with `<ng-content`> was initialized;
   - `ngAfterContentChecked` - called when external content was checked by **Angular**; called after each change detection cycle;
   - `ngAfterViewInit` - called **once** when component is rendered to the DOM;
   - `ngAfterViewChecked` - called after checking state of the view (and child views) was finished after every `ngAfterContentChecked` on each change detection run; 
   - `ngOnDestroy` - called just before removing the component; space for clean-up code.

Each of these function can be implemented inside custom component class. It is a good practice to add information about its interface to the component's definition:

```ts
export class CustomComponent implements OnInit, OnChanges {
  ngOnInit() {
    (...)
  }

  ngOnChanges() {
    (...)
  }
}
```

## `ngOnChanges()`

This hook is trigerred each time bound input properties change. These are properties marked as inputs with `@Input()` decorator. `ngOnChanges` is the only lifecycle function accepting argument:

```ts
ngOnChanges(changes: SimpleChanges) {
  console.log(changes)
}
```

Parameter of type `SimpleChanges` stores list of previous and updated states of input properties that changed. Each item on that list has the type of `SimpleChange` that represents single input property. It consists of three properties:

- `previousValue: any` - value of the property before the change,
- `currentValue: any` - updated, new value of the property,
- `firstChange: boolean` - flag for informing if this is first change of this property (`previousValue` is `undefined` then).

We can use `isFirstChange()` method to check the value of `firstChange` flag.

# Dynamic components

For now, to display component in the application, it must be present in one of the templates. But sometimes, it would be more convenient to create components dynamically and inject them at runtime. It is the usecase for all kinds of alert, modal windows and other generic parts that are displayed in the response to some user actions. And **Angular** offers a way to to do so.

Of course, it is possible to use `*ngIf` directive to add component to DOM and display it conditionally. It is correct solution, but not always suitable.  To programatically create a component, assuming we alreadfy created both parent and child components, we must first create component factory inside the parent and pass child type to it:

```ts
import { ChildComponent } from '../child.component';

export class ParentComponent {
  
  constructor(private componentFactoryResolver: ComponentFactoryResolver)

  onCreateComponentProgramatically() {
    const childCmpFactory = this.componentFactoryResolver.resolveComponentFactory(ChildComponent)
  }
}
```

Then, we must mark a place in the template, where component should be injected. It's typically done with `<ng-template>` directive and custom placeholder directive used only to get access to this element container's reference:

```ts
@Directive({
  selector: "[appPlaceholder]"
})
export class PlaceholderDirective {
  constructor(viewContainerRef: ViewContainerRef) { }
}
```

Marking place in HTML structure can be then done like this:

```html
<div>
  (...)
    <ng-template appPlaceholder></ng-template>
  (...)
</div>
```

Now, we are able to reach the view container reference in code and render child component within it:

```ts
import { ChildComponent } from '../child.component';

export class ParentComponent {

  @ViewChild(appPlaceholder) childCmpHost
  
  constructor(private componentFactoryResolver: ComponentFactoryResolver)

  onCreateComponentProgramatically() {
    const childCmpFactory = this.componentFactoryResolver.resolveComponentFactory(ChildComponent)
    const hostViewContainerRef = this.childCmpHost.viewContainerRef
    hostViewContainerRef.clear()
    const componentRef = hostViewContainerRef.createComponent(childCmpFactory)
  }
}
```

> ❗ **Note**: In **Angular** versions <9, additional step of adding dynamically created component types to `entryComponents` array in `ngModule` is required! ❗ 

With such setup, component should render in specified place on the time of `onCreateComponentProgramatically()` call. We can also use databinding with component created from the code by referencing its single instance:

```ts
componentRef.instance.boundProperty = "new property value"
componentRef.instance.boundEvent.subscribe(data => {
  console.log(data)
})
```

> ❗ **Note**: Binding to event of programatically created component is the only valid use case of directly subscribing to event emitter! ❗ 
