# Syntax

**Directives** are instructions in the DOM. In fact, component are technically directives - directives with a template. But there are also directive without a template. Typically, directives uses attribute selector, but it's the same rule as in case of components selectors. 

We can create directive using `@Directive` decorator:

```ts
@Decorator({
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