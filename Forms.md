# Introduction

Handling user input is key feature in many applications: forms are used to enable authentication, data collection, searching and generally responding to end user's needs. **Angular** framework offers two approaches to deal with forms:

   - template-driven,
   - reactive.

Forms handling in **Angular** relies on built-in modules, called `FormsModule` and `ReactiveFormsModule` (depending on the selected approach), that must be imported in `AppModule`.

# Template-driven approach

In **template-driven** approach, form is declared inside the HTML template, using HTML tags and **Angular** directives. Underlying model of the form state is then bind to the structure defined in the template.

This approach suits well for simple forms with not much validation and custom behaviours. It is very easy to create working form this way.

> ❗ **Note**: Remember to import `FormsModule` in your `AppModule`! ❗ 

## Registering form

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

## Sending form

Form submit can be triggered with standard HTML button with `type="submit"` attribute. However, default behaviour in such case is to send form data to the server - in case of **Angular** SPA, we want to override this and handle form on client-side first. For this, **Angular** offers special directive to use on `<form>` tag, where we can pass function that will handle form data at submit time. Additionally, we would like to pass the form data to this handler - this can be easily achieved by passing local reference to the `<form>` tag enriched by special information, that it should be treated as **Angular** form:

```html
<form (ngSubmit)="onSubmit(form)" #form="ngForm">
  (...)
</form>
```

And handle it in **TypeScript**:

```ts
onSubmit(formData: NgForm) {
  console.log(formData)
}
```

Alternatively, we can use `@ViewChild()` instead of passing local reference as `onSubmit()` parameter:

```ts
@ViewChild("form") formData: NgForm

onSubmit() {
  console.log(this.formData)
}
```

The effect in both cases should be exactly the same. However, using `ViewChild()` approach, we have access to the form data at any point, not only after submitting it - this advantage may be useful in some cases.

Now, `formData` is a JavaScript object crwated by **Angular**, storing all form properties we can use to handle user input. All data entered to inputs by user are accessible in `formData.value` object.

## Validation

**Angular** ships with built-in directive validators we can use in our template to implement basic client-side validation:

   - `max` and `min` for numeric values contraints,
   - `maxLength` and `minLength` for strings length,
   - `required` for marking field as mandatory,
   - `email` for validating e-mail address,
   - `pattern` for checking field against regex.

```html
<input type="number" min="0" max="100" ngModel name="numericInput" />
<input type="email" email required ngModel name="emailInput" />
```

By default, native HTML5 validating (that uses very similar syntax) is disabled by **Angular**. We can overwrite this, by passing `ngNativeValidate` directive to a control in the template.

Moreover, **Angular** automatically attaches classes to input elements based on their current state, allowing conditional styling of the fields:

   - `ng-touched` and `ng-untouched` for marking, whether input field was clicked or not,
   - `ng-dirty` and `ng-pristine` to show whether user modified the initial field value or not,
   - `ng-invalid` and `ng-valid` for marking the result of this field's validation.

## Accessing control state

We can access single control current state directly in the template by creating local reference to it with `ngModel` passed to this reference:

```html
<input type="email" ngModel name="email" email #emailInput="ngModel">
<span class="form-text text-danger" *ngIf="emailInput.invalid && emailInput.touched">Provide valid e-mail address</span>
```

## Databinding

We can use `ngModel` property declared on input fields to implement one- or two-way binding. It may be useful for setting default values, and reacting to changes as they happen, not only after submitting the whole form. This can be implemented as normal property binding:

```html
<input type="text" [ngModel]="defaultValue" id="username" name="username" /> 
```

With such settings, we can initially populate input with value stored in `defaultValue` property in the component. We can also use two-way binding to store current value of the input inside component's property:

```html
<input type="text" [(ngModel)]="currentValue" id="username" name="username" /> 
```

## Grouping

We can wrap several form controls inside a group to structure the model more clearly or get access to the state of only a group instead of whole form. For this, we can use special directive on element that contains desired group:

```html
<form>
  <section ngModelGroup="userData">
    <input type="text" name="username" ngModel />
    <input type="email name="email" ngModel email />
  </section>
  <select id="secret">
    <option value="pet">Your first Pet?</option>
    <option value="teacher">Your first teacher?</option>
  </select>
</form>
```

Such defined group will be reflected in underlying form model. We can also access whole group from the template with local referencing:

```html
<section ngModelGroup="userData" #userData="ngModelGroup">
  (...)
</section>
```

## Setting and patching form values programatically

Using `@ViewChild()`, which gives us access to the form object, we are able to set values of form controls from the **TypeScript** code, for example as a reaction to button click. We can use one of two methods:

   - `setValue()` - we need to pass the object representing *whole* form and set all controls,
   - `patchValue()` - we can pass object containing only selected controls that should be changes; other controls will remain untouched.

We can use `setValue()` directly on `NgForm` element:

```ts
@ViewChild("form") formData: NgForm

onClick() {
  this.formData.setValue({
    userData: {
      username: "Example User",
      email: "user@example.com",
      gender: "female"
    },
    secret: "techer"
  })
}
```

> **Note**: Omitting form controls in object passed to `setValue()` will raise an error!

But to use `patchValue()`, we must utilize child of `formData` - `form` element:

```ts
@ViewChild("form") formData: NgForm

onClick() {
  this.formData.form.patchValue({
    userData: {
      username: "Example User",
    }
  }
}
```

## Resetting the form

Form can be resetted to the initial state by invoking a `reset()` method on `NgForm` object. We can pass an object as a parameter to set values according to needs (object must have the same structure as in case of `setValue()`).

```ts
this.formData.reset()
```

# Reactive approach

**Reactive** approach offers a way to directly access form model in code where it can be declared and synchronized with the DOM. It is more reusable, scalable, and robust solution. 

> ❗ **Note**: Remember to import `ReactiveFormsModule` in your `AppModule`! ❗ 

## Registering form

Development of reactive form starts with exactly the same blank HTML template that will be used in case of template-driven method. But afterwards, instead of registering form controls in the template, we do this from the **TypeScript** code.

```ts
export class ReactiveFormComponent implements OnInit {
  
  form: FormGroup = new FormGroup({})
}
```

`FormGroup` object constructor accepts an object with controls to register as a parameter - passing empty object will create a form with no controls. We can register controls directly in the constructor, or add them later on. To register controls in the constructor, we can write:

```ts
export class ReactiveFormComponent implements OnInit {
  
  form: FormGroup = new FormGroup({
    "username": new FormControl(),
    "email": new FormControl()
  })
}
```

`FormControl` constructor accepts couple of optional parameters:

   - initial state of the control,
   - validator(s)
   - asynchronous validator(s)

## Syncing form model with template

Form model created inside the component is initially not connected with the HTML template in any way. We must register form group and individual form controls to synchronize those two parts. After defining form model in **TypeScript**, we must use special directives in the template: one for `<form>` element to declare `FormGroup` and one for each form control.

```html
<form [formGroup]="form">
  <input type="text" formControlName="username" />
  <input type="email" formControlName="email" />
</form>
```

Names passed to `formControlName` directive must correspond to names declared during `FormControl` objects creation.

## Sending form

Form can be submitted using the same approach as n case of template-driven method, but without the possibility to use local referencing - form data must be taken from `FormGroup` object.

```html
<form [formGroup]="form" (ngSubmit)="onSubmit()">
  <input type="text" formControlName="username" />
  <input type="email" formControlName="email" />
</form>
```

Hadling form in **TypeScript** shall utilize `FormGroup` object:

```ts
form: FormGroup

onSubmit() {
  console.log(this.form)
}
```

## Validation

As form configuration in reactive approach is done inside component's class, validation also must be implemented there. **Angular** offers variety of built-in validators we can add on the time of registering new `FormControl` - second argument in this object's constructor is a single validator or an array of validator functions. All built-in functions can be accessed using `Validators` object from `@angular/forms`.

```ts
export class ReactiveFormComponent implements OnInit {
  
  form: FormGroup = new FormGroup({
    "username": new FormControl(null, [Validators.required]),
    "email": new FormControl(null, Validators.required)
  })
}
```
> ❗ **Note**: Only reference to the validator function shall be passed to `FormControl` constructor, not its call! ❗ 

`Validators` object has different validator functions that can be used. The list is the same as one for template-driven forms.

### Custom validators

Even though built-in validators set should be sufficient in most cases, we have a way of building custom validators to verify correctness of the form. Technically, every validator is a function that takes `FormControl` and automatically checks it, returning result. We can declare basic validator as such:

```ts
customValidator(control: FormControl): { [s: string]: boolean } {
  if (!customCondition) {
    return { "conditionNotMet": true }
  }
  return null
}
```

Even if it sounds counterintuitive, validator should return either:
   - object containing one key-value pair, where key is a string, and value - boolean **if the validation was not successful**,
   - nothing or null **if validation was successful**.

> ❗ **Note**: Do not return any object if validation went successfully! ❗ 

Then, we must include custom validator in form control definition, so in `FormControl` constructor. We must remeber to bind `this` so **Angular** will be able to correctly interpret context of this function, or to use arrow syntax:

```ts
"username": new FormControl(null, [Validators.required, this.customValidator.bind(this)]
```

## Accessing controls

To access form control state inside a template or in code, we can use helper function `get()` on `FormGroup` object.

```html
<input type="text" formControlName="username" />
<p *ngIf="form.get('username').valid && form.get('username').touched"> Username is incorrect! </p>
```

We can pass name of the form control to it and then access any valid property of returned control. CSS classes describing current state of the control are added in the same way as previously, and they can be used in the same manner to style controls conditionally.

## Grouping

We can group form controls as was done in template-driven forms. First, we need to register new `FormGroup` inside main `FormGroup` storing whole form:

```ts
export class ReactiveFormComponent implements OnInit {
  
  form: FormGroup = new FormGroup({
    "userData": new FormGroup({
      "username": new FormControl(),
      "email": new FormControl()
    }),
    "gender": new FormControl()
  })
}
```

Then, we must reflect this structure in the template, by wrapping controls belonging to newly created `userData` group in any HTML tag with `formGroupName` directive:

```html
<form [formGroup]="form">
  <section formGroupName="userData">
    <input type="text" formControlName="username" />
    <input type="email" formControlName="email" />
  </section>
  <section>
    <input type="radio" value="male" formControlName="gender" />
    <input type="radio" value="female" formControlName="gender" />
    <input type="radio" value="other" formControlName="gender" />
  </section>
</form>
```

In order to access controls nested in form groups, we must use the whole path inside `get()` function. So now, instead of using plain `username`, we must write `userData.username` to access this form control.