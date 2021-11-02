# Handling Forms

Handling user input is key feature in many applications: forms are used to enable authentication, data collection, searching and generally responding to end user's needs. **Angular** framework offers two approaches to deal with forms:

   - template-driven,
   - reactive.

Forms handling in **Angular** relies on built-in module, called `FormsModule`, that must be imported in `AppModule`.

## Template-driven approach

In **template-driven** approach, form is declared inside the HTML template, using HTML tags and **Angular** directives. Underlying model of the form state is then bind to the structure defined in the template.

This approach suits well for simple forms with not much validation and custom behaviours. It is very easy to create working form this way.

### Registering form

Starting point for creating template-driven form is plain HTML template wrapped in `<form>` tag:

```html
<form>
  <div id="user-data">
    <div>
      <label for="username">Username</label>
      <input type="text" id="username" />
    </div>
    <div>
      <label for="email">Mail</label>
      <input type="email" id="email" />
    </div>
  </div>
  <div>
    <label for="secret">Secret Questions</label>
    <select id="secret">
      <option value="pet">Your first Pet?</option>
      <option value="teacher">Your first teacher?</option>
    </select>
  </div>
  <button type="submit">Submit</button>
</form>
```

To make **Angular** understand this structure correctly and transform it into a model, we have to use `ngModel` directive to mark every single form control (typically - `<input>` tags). Additionally, each form control must have its own, unique name that will be used inside the model:

```html
<input type="text" id="username" ngModel name="username" />
```

> ❗ **Note**: Not only `<input>` tags can be defined as form controls! You can use `ngModel` on other nodes (like `<select>`) as well! ❗ 

Such structured control will be registered as form control by the **Angular**.

### Sending form

```html
<form (ngSubmit)="onSubmit()">
  (...)
</form>
```

## Reactive approach

**Reactive** approach offers a way to directly access form model in code where it can be declared and synchronized with the DOM. It is more reusable, scalable, and robust solution. 