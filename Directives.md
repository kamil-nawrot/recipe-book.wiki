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