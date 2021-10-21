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

Instead of `templateUrl`, template can be defined in place (not in separate file) using `template` property. `styleUrls` array is optional and can be omitted, or replaces with `styles` property for defining styling inline.

> **Note**: Selector names must be unique and cannot overwrite built-in HTML tags. Their name is typically starting with `app-`.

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