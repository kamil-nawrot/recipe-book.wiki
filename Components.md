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