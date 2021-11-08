# Definiton

**Modules** are wrappers for other **Angular** building blocks. They organize components, services, directive and pipes into groups, so they can be loaded and used together. Each **Angular** application must have at least one module, called `AppModule`, that will bundle all pieces used in the app. 

The framework itself also uses built-in modules to split functionalities into separate packages that can be loaded selectively according to the needs.

There are five main properties associated with a module:

   - `declarations` - list of all components, directives, and pipes registered within the module,
   - `imports` - list of external modules imported to this module (built-in Angular modules and custom user modules),
   - `exports` - list of pieces that module exports and which are imported to another module when this module is present in its `imports` array,
   - `providers` - list of services provided at module level,
   - `bootstrap` - list of components that needs to be bootstraped when the whole module is starting (components present in `index.html`, typically only one),

Exemplary module file structure may look like this:

```ts
@NgModule({
  declarations: [
    CustomComponent,
    CustomDirective, 
    CustomPipe
  ],
  imports: [
    FormsModule
  ],
  providers: [
    CustomInjectableService
  ],
  bootstrap: [
    AppComponent
  ]
})
export class AppModule { }
```

Modules are independent from one another. They cannot communicate directly, thus correctly structured imports and exports are required to combine multiple modules into one working app.

Smaller applications can rely on a single module - its is completely fine and correct approach. However, when the codebase grows bigger it becomes much easier to maintain it, when it splitted into logical, separated parts. 

# Feature Modules

One intuitive approach to splitting application into modules is doing so feature-wise - each module shall bundle components and other resources associated with a given functionality of the application. 

We can create new module manually by creating `<module-name>.module.ts` file and exporting class annotated with `@NgModule()` from it, or we can use CLI command:

`ng generate module <module-name>` \
`ng g m <module-name>`

Every single component, directive or pipe can be declared in **ONLY ONE** module (present in only one `declarations` array).

# Lazy loading

```ts
{ path: "users", loadChildren: "./users/UsersModule#UsersModule" }
```

```ts
{ path: "users", loadChildren: () => import("./users/UsersModule").then(m => m.UsersModule) }
```