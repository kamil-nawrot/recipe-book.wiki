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

All components, pipes, and directives related to the feature should be declared in this module's `declarations` array. Remember that every single component, directive or pipe can be declared in **ONLY ONE** module (present in only one `declarations` array). Feature modules must be then imported in `AppModule`. If using router mechanism, routes for feature module can be defined separately using `RouterModule.forChild()` method in the module, using feature path as base path. So, if we delegate user management to separate module called `UsersModule`, we can change this setup in `AppModule`:

```ts
const appRoutes = [
  { path: "", component: HomepageComponent },
  { path: "users", component: UsersComponent, canActivateChild: [AuthGuardService], children: [
      { path: ":userId", component: UserComponent },
      { path: ":userId/settings", component: UserSettingsComponent },
      { path: "add", component: AddUserComponent },
      { path: ":userId/edit", component: EditUserComponent }  
    ]
  },
  { path: "settings", component: SettingsComponent },
]
```

To this:

```ts
const appRoutes = [
  { path: "", component: HomepageComponent },
  { path: "settings", component: SettingsComponent },
]
```

And include routes related to `/users` inside `UsersModule`:

```ts
const usersRoutes = [
  { path: "", component: UsersComponent, canActivateChild: [AuthGuardService], children: [
      { path: ":userId", component: UserComponent },
      { path: ":userId/settings", component: UserSettingsComponent },
      { path: "add", component: AddUserComponent },
      { path: ":userId/edit", component: EditUserComponent }  
    ]
  }
]

@NgModule({
  declarations: [UsersComponent, UserComponent, EditUserComponent, AddUserComponent],
  imports: [RouterModule.forChild(usersRoutes)
})
export class UsersModule { }
```

Now, if `UsersModule` will be imported inside `AppModule` all routes should work as expected.

> ❗ **Note**: Order of imports in module is **important**! Module with wildcard route definition should be also implemented as last! ❗ 

# Shared Modules

If a set of pieces are required in multiple feature modules, it may be reasonable to extract them into separate, shared module instead of adding them separately multiple times. Shared module is a standard module, which exports all declared directives and pipes so they may be imported in bundled form inside another module.

```ts
@NgModule({
  declarations: [SharedComponent, SharedPipe, SharedDirective],
  exports: [SharedComponent, SharedPipe, SharedDirective]
})
export class SharedModule { } 
```

# Lazy loading

One significant advantage of using feature modules is **lazy loading** - optimization technique of fetching and loading particular modules only when they are required. If, for example, we extract all features related to admin panel into separate module, we can then set is as lazy and end users who cannot access it anyway (unless they're app administrators), won't need to retrieve this part of the application during loading. 

To implement lazy loading, we must have routing already defined for the application. Then, inside `appRoutes`, we need to add entry with path pointing to base path for the feature module and change `children` array property into `loadChildren` property. We can pass it either a string in the form of `relativePathToModule#moduleClassName` (older solution):

```ts
{ path: "users", loadChildren: "./users/UsersModule#UsersModule" }
```

or arrow function (recommended), which will call `import()` function and resolve module name afterwards:

```ts
{ path: "users", loadChildren: () => import("./users/UsersModule").then(m => m.UsersModule) }
```

This way, `UsersModule` will be loaded at the time of entering `/users` route or any of its children. This will make initial code bundle smaller, and hence, speed up loading. However, upon entering `/users`, this module will be downloaded nevetheless, which may cause delayed performance hit. To avoid this, we can change preloading strategy to preload all modules before they will be accessed. This will speed up initial loading (separate modules are loaded in background, using browser's idle time) and prevent additional loading during working with the application. To set this, we must add additional property to `forRoot()` method of `RouterModule`:

```ts
RouterModule.forRoot(appRoutes, { preloadingStrategy: PreloadAllModules })
```

> **Note**: `PreloadAllModules` is not a string, but constant value that must be imported from `@angular/router`.