If  the data we would like to pass to the child component is complex HTML structure, or number of variables is big, it may be not convenient to us property binding to communicate with the child component. Instead, we can use `<ng-content>` directive. It is responsible for **content projection** from parent to child.

By default, **Angular** removes all the content placed between opening and closing tags of our custom component. However, we are able to override this by using `<ng-content>` directive (even if it looks like a component, it's just a directive as it does not have its own template). If we include some content between tags of child component in parent's template:

```html
<app-child-component *ngFor="let child of children">
  <h1> {{ child.name }} </h1>
  <p> {{ child.content }} </p>
</app-child-component>
```

it will be projected and displayed in child **if we add `<ng-content>` to child's template:

```html
<section class="child-component">
  <ng-content> </ng-content>
</section>
```

`<ng-content>` tag will be replaced with content passed between `<app-child-component>` tags in parent's template.

# Referencing projected content

We can combine mechanisms of local referencing and content projection in order to get access to projected DOM nodes from within the **TypeScript** code. We can add reference name inside parent's template:

```html
<app-child-component *ngFor="let child of children">
  <h1> {{ child.name }} </h1>
  <p #paragraphElement> {{ child.content }} </p>
</app-child-component>
```

And then use it by creating property decorated with `@ContentChild()` decorator inside child component class:

```ts
@ContentChild("paragraphElement")
paragraphElement: ElementRef
```

Usage is the same as in case of `@ViewChild()` properties, but it is important to remember that by default, value of the content is accesible only after `ngAfterViewInit()` lifecycle hook. Way to change this is to set `{ static: true }` property in decorator declaration.
