# Definition

In a single page applications, which are created with **Angular**, changing views that end uses sees is realized via hiding portions of content and displaying others dynamically. Even with multiple views, application still has only one `index.html` page that is modified by JavaScript code under the hood.

Mechanism that allows us to create separate views and switch between them easily is **routing**. Angular is shipped with its own `Router` utility, that interprets changes in the page URL as a request for changing current view.

> **Note**: Even though SPA can have multiple URLs it is still a single page, so no additional page fetchings and reloads are happening.

# Setting up routes

**Angular** neds to know what paths should exist in the application, and which component should be served when certain page is entered. We can declare possible routes in the `AppModule` by creating an array of objects storing paths and respestive components  that hsould available under that paths:

```ts
const appRoutes = [
  { path: "", component: HomepageComponent,
  { path: "users", component: UsersComponent,
  { path: "settings", component: SettingsComponent
]
```

> ❗ **Note**: String for declaring paths **should not start from `/` character**! ❗ 

And afterwards, we need to register these routes in `AppModule`'s `imports` array using `RouterModule` from `@angular/router`:

```ts
@NgModule({
  declarations: [HomepageComponent, UsersComponent, SettingsComponent],
  imports: [RouterModule.forRoot(appRoutes)],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

## Outsourcing routing configuration

For leaner code structure and readability, we can move all configuration of routing to a separate module, typically stored in `src/app-routing.module.ts`. To make this work, we need to declare new module with `appRoutes`, export `RouterModule` from it and import the whole new module in `AppModule` (by adding `AppRoutingModule` to `imports` array):

```ts
@NgModule({
  imports: [
    RouterModule.forRoot(appRoutes)
  ],
  exports: [RouterModule]
})
export class AppRoutingModule { }
```

## Marking place for injecting components

Components defined as content for different paths must know in which place they shall be placed. For this, we need to use `<router-outlet>` built-in directive. We can add it to our template, and it will be changed to component suitable for the current URL by **Angular**.

```html
<main class="container">
  <router-outlet></router-outlet>
</main>
```

In this example, if we enter `http://localhost:4200/` in place of `<router-outlet>` tag, `HomepageComponent` will be loaded. If we go to `http://localhost:4200/settings` - we wil see `SettingsComponent` inside the container.

# Navigation

## Navigating between routes using links

If we will try to switch between routes using standard `<a>` elements with `href` properties set to the route value, we will notice that this approach works, but with every change, the whole application is being reloaded. This is not the best behaviour, as we are loosing application state with each view switch. It is much better idea to use **Angular** built-in directive for handling routing links:

```html
<ul class="navigation">
  <li> <a routerLink="/"> Home </a> </li>
  <li> <a routerLink="/users"> Users </a> </li>
  <li> <a routerLink="/settings"> Settings </a> </li>
</ul>
```

This way we will get the same behaviour but without application reloading.

Alternatively, instead of passing path string to `routerLink`, we can bind to `routerLink` property and pass an array of path parts. Thus, both links declared below should redirect user to the exact same page:

```html
<li> <a routerLink="/users/john/settings"> Settings </a> </li>
<li> <a [routerLink]="['/users', 'john', 'settings']"> Settings </a> </li>
```

Latter approach comes handy when dealing with complex paths that use dynamic values.

> ❗ **Note**: Path specified for `routerLink` directive should contain leading `/` character in order to be **absolute** path! ❗ 

### Absolute vs relative paths

The difference between using path name with or without leading backslash (`/`) in `routerLink` is that in the former case, we are using **absolute path** - referring to the whole slug after the domain name, and it the latter - **relative path** that is part of the slug appended at the end of current path. 

So, let's assume our current URL is for example: `http://localhost:4200/users/user/17` and we use a `routerLink` from that place:

   - if `routerLink` has **absolute path**: `"/settings"` we will be redirected to `http://localhost:4200/settings`;
   - if `routerLink` has **relative path**: `"settings"` we will be redirected to `http://localhost:4200/users/user/17/settings`.

### Styling active links

Often we want to indicate which `routerLink` is currently active by changing its appearance. For this purpose we can use `routerLinkActive` property that we can declare on link element or its wrapper. As an argument, we need to send name of the class which will be added to this element when it becomes active.

```html
<ul class="navigation">
  <li routerLinkActive="active"> <a routerLink="/"> Home </a> </li>
  <li routerLinkActive="active"> <a routerLink="/users"> Users </a> </li>
  <li routerLinkActive="active"> <a routerLink="/settings"> Settings </a> </li>
</ul>
```

This will add the `active` class to the `<li>` element when URL will match the route provided in `routerLink`. However, in case of base `"/"` route, the class will be added every time, because this part is present in any other route. To fix this, we can use `routerLinkActiveOptions` to activate this class only when current URL **exactly** matches the route of the link:

```html
<li routerLinkActive="active" [routerLinkActiveOptions]="{ exact: true }"> <a routerLink="/"> Home </a> </li>
```

## Navigating between routes programmatically

Sometimes we want to trigger switching between views from the **TypeScript** code, for example when we want to navigate to new page after fetching data from the Internet or only after performing time-consuming calculations. We can do this by injecting `Router` into the component and using its function `navigate()`.

```ts
export class CustomComponent {
  
  constructor(private router: Router)
  
  onChangeRoute() {
    this.router.navigate(["/settings"])
  }
}
```

In this case, no matter whether we specify absolute or relative path - `navigate()` will redirect us to the provided URL relatively to base `/` URL a not to the current view from which it is fired. However, we can change this, by adding configuration to the function call. We can access the information about current route by injecting `ActivatedRoute` in the constructor.

```ts
export class CustomComponent {
  
  constructor(private router: Router, private currentRoute: ActivatedRoute)
  
  onChangeRoute() {
    this.router.navigate(["settings"], { relativeTo: this.currentRoute })
  }
}
```

# Parameters

## Path parameters

Not all routes can be typed statically into the `appRoutes` array before the application start. It's often necessary to create dynamic routes which will give access to elements of dynamic arrays, for example. For this we can use **route parameters**.

### Passing parameters to routes

We can declare that part of the route is in fact a dynamic parameter by using semicolon (`:`) syntax in the `appRoutes`:

```ts
const appRoutes = [
  { path: "", component: HomepageComponent,
  { path: "users", component: UsersComponent,
  { path: "users/:userId", component: UserComponent,
  { path: "settings", component: SettingsComponent
]
```

Here, we added additional route `users/:userId` which will be the URl of the component storing data about single user from the users list visible in `UsersComponent`. In this path, `:userId` is in fact a parameter which for now can be anything. If we, for instance, enter URL: `http://localhost:4200/users/test` we will see `UserComponent` on the screen.

### Accessing parameters from the component

We can get access to parameters passed in the route URL (this would be value `test` in the above example) by utilizing `ActivatedRoute` injected in the constructor.

```ts
export class UserComponent {

  id = 0
  
  constructor(private currentRoute: ActivatedRoute)
  
  ngOnInit() {
    this.id = this.currentRoute.snapshot.params["userId"]
  }
}
``` 

Using this syntax, we will retrieve parameters from the snapshot of the current route. This value will be static within the component. If the route will be changed to contain different parameters within the same component, the navigation will not update parameter value. By default **Angular*8 wil not reinstantiate the same component when only route parameters were updated, so such changes won't be reflected in the component.

To change this, we need to constantly monitor values of params by subscribing to an Observable that we can store as a property of type `Subscription` from `rxjs` library:

```ts
export class UserComponent implements OnInit, OnDestroy {

  id = 0
  paramsSubscription: Subscription
  
  constructor(private currentRoute: ActivatedRoute)
  
  ngOnInit() {
    this.paramsSubscription = this.currentRoute.params.subscribe((updatedParams: Params) => {
      this.id = updatedParams["userId"]
    })
  }
  
  ngOnDestroy() {
    this.paramsSubscription.unsubscribe()
  }
}
```

> **Note**: Unsubscribing from an observable in this case is not a must, because **Angular** takes care about this action when component is being destroyed.

If the component is not ment to be reloaded from within, subscribing will give the exact same result as using static snaphot. However in every other cases, it must be implemented to capture changes in the route parameters.

## Query parameters

Another way of passing data using routing mechanism is to utilize **query params**. These are key value pairs stored directly in the URL. Syntax for passing query params looks like this:

`http://localhost:4200/users` **`?name=John&mode=edit&administrator=true`**

Part after the questionmark (`?`) stores all query parameters pairs, each pair separated with an ampersand (`&`). Additionaly, we can append a **fragment** name to the URL. **Fragment** is a part of the page that we are targeting encoded into URL. It typically reffers to the ID of specific HTML tag.

`http://localhost:4200/users` `?name=John&mode=edit&administrator=true` **`#details`**

### Passing query params and fragments

We can pass required query parameters or fragments in the URL both from the `routerLink` directive and from component class. To include query params in the route created with `routerLink` in the template we must bind to additional property of the directive like so:

```html
<li> <a [routerLink]="['/users', 3]" [queryParams]="{ name: 'John', mode: 'edit', administrator: true }" [fragment]="details"> Users </a> </li>
```

To do the same thing from the **TypeScript** code:

```ts
export class CustomComponent {
  
  constructor(private router: Router, private currentRoute: ActivatedRoute)
  
  onChangeRoute() {
    this.router.navigate(["settings"], { queryParams: { name: 'John', mode: 'edit', administrator: true }, fragment: 'details' })
  }
}
```

### Accessing query params and fragments from the component

Approach for retrieving passed params and fragments is the same as in case of route parameters: we can either use static snaphot to get their values at the time of component initialization, or subscribe to observables to monitor changes:

```ts
export class UserComponent implements OnInit, OnDestroy {

  id = 0
  queryParamsSubscription: Subscription
  fragmentSubscription: Subscription
  
  queryParams: Params
  fragment: string

  constructor(private currentRoute: ActivatedRoute)
  
  ngOnInit() {
    console.log(this.currentRoute.snapshot.queryParams)
    console.log(this.currentRoute.snaphot.fragment)
    this.queryParamsSubscription = this.currentRoute.queryParams.subscribe(updatedQueryParams: Params) => {
      this.queryParams = updatedQueryParams
    })
    this.fragmentSubscription = this.currentRoute.fragment.subscribe(updatedFragment: string) => {
      this.fragment = updatedFragment
    })
  }
  
  ngOnDestroy() {
    this.paramsSubscription.unsubscribe()
  }
}
```

## Handling query params during rerouting

By default, if we navigate from a route with query params to another path, all previous parameters will be dropped and new ones will be appended. To prevent this, we can include additional property in the call to the `navigate()` function:

```ts
this.router.navigate(["add"], { relativeTo: this.currentRoute, queryParamsHandling: "preserve" })
``` 

Or, alternatively, we can combine both sets of parameters by using:

```ts
this.router.navigate(["add"], { relativeTo: this.currentRoute, queryParamsHandling: "merge" })
``` 

## Passing data to routes

### Static data

We can pass static data to the component using additional parameter in `appRoutes` path entry:

```ts
{ path: "server", component: ServerComponent, data: { id: 1, name: "Dev Server" } }
```

And use it similarly to any other `currentRoute` properties: extracting them from snapshot or subscribing to an observable.

```ts
export class ServerComponent implements OnInit {

  data: { id: number, name: string }

  constructor(private currentRoute: ActivatedRoute) { }

  ngOnInit(): void {
    this.data = this.currentRoute.snapshot.data
    this.currentRoute.data.subscribe((updatedData: Data) => {
      this.data= updatedData
    })
  }
}
```

### Resolving dynamic data

If data is not dynamic, requires fetching or calculating, we can use resolver to resolve it dynamically and asynchronously. Resolver is a guard, service implementing `Resolve<>` interface that is responsible for collecting data and passing it down to the component. We can create resolver like this:

```ts
@Injectable({
  providedIn: 'root'
})
export class ServerResolver implements Resolve<Server> {

  constructor(private serversService: ServersService) { }

  resolve(currentRoute: ActivatedRouteSnapshot, state: RouterStateSnapshot): Observable<Server> | Promise<Server> | Server {
    return this.serversService.getServer(+currentRoute.params["id"])
  }
}
```

And then bind it to certain path at `appRoutes` level:

```ts
{ path: "server", component: ServerComponent, resolve: { server: ServerResolver } }
```

We shall be, from now on, able to use data resolved by resolver in `ServerComponent`:

```ts
export class ServerComponent implements OnInit {
  
  server: Server

  constructor(private serversService: ServersService, private currentRoute: ActivatedRoute, private router: Router) { }

  ngOnInit() {
    this.currentRoute.data.subscribe((data: Data) => {
      this.server = data.server
    })
  }
}
```

# Nesting

Paths are very often multilevel structures. Our application can have main navigation and each subpage can have its own menu, where components may have additional options available under their own routes. In such (common) case, writing every possible route in the full form in `appRoutes` may lead to many typos and reduce readability of the code significantly. Thus, we can nest routes inside others to simply append additional part of the URL to the parent path. So, instead of declaring routes like this:

```ts
const appRoutes = [
  { path: "", component: HomepageComponent },
  { path: "users", component: UsersComponent },
  { path: "users/:userId", component: UserComponent },
  { path: "users/:userId/settings", component: UserSettingsComponent },
  { path: "users/add", component: AddUserComponent },
  { path: "users/:userId/edit", component: EditUserComponent }
  { path: "settings", component: SettingsComponent },
]
```

We can nest all path starting with `/users` in parent route:

```ts
const appRoutes = [
  { path: "", component: HomepageComponent },
  { path: "users", component: UsersComponent, children: [
      { path: ":userId", component: UserComponent },
      { path: ":userId/settings", component: UserSettingsComponent },
      { path: "add", component: AddUserComponent },
      { path: ":userId/edit", component: EditUserComponent }  
    ]
  },
  { path: "settings", component: SettingsComponent },
]
```

However, nesting is not used only to make code look better. With nested (child) routes, we are able to load nested component inside their parent, and not on the top `AppComponent` level. Therefore, such structure will require defining another `<router-outlet>` for all routes nested in `UsersComponent` to mark the place, where inside this component they should load.

# Redirects

Redirection is an action of automatic navigation to a specified URL if the path that should redirect was entered.

```ts
const appRoutes = [
  { path: "not-found", component: PageNotFoundComponent },
  { path: "**", redirectTo: "/not-found" }
]
```

> ❗ **Note**: Path using `**` wildcard must be defined as last in the `appRoutes` array, as routes are parsed from the top! ❗ 

By default, redirect matches are found by prefix, which means that if we specify redirect for `""` (base) path, it will also fire for any other path, because each path starts with this base `/` part. To change this and make redirect work for only exact matches, we need to add such statement to the redirect configuration:

```ts
{ path: "", redirectTo: "home", pathMatch: "full" }
```

> **Note**: Default configuration is `pathMatch: "prefix"`

# Guards

**Route guards** client-side mechanisms of restricting user access to certain routes. They are interfaces which tells router whether or not given user should be able to navigate to a particular path. Each guard is created as a service implementing guard interface. There are several types of guards:

   - `CanActivate` - protects from accessing route and all its child routes,
   - `CanActivateChild` - defined on a given route, protects only its children,
   - `CanDeactivate` - protects route from being left,
   - `CanLoad`
   - `Resolve`

## `canActivate` and `canActivateChild`

Both `canActivate` and `canActivateChild` guards are used for protecting routes from unauthorized access. To implement them, we first need to create service implementing appropriate interfaces: `CanActivate` and/or `CanActivateChild`:

```ts
export class AuthGuardService implements CanActivate, CanActivateChild {
  canActivate(
    route: ActivatedRouteSnapshot,
    state: RouterStateSnapshot
  ): Observable<boolean> | Promise<boolean> | boolean { }

  canActivateChild(
    route: ActivatedRouteSnapshot,
    state: RouterStateSnapshot
  ): Observable<boolean> | Promise<boolean> | boolean { }
}
```

Both functions take activated route and router state snaphots as parameters and return decision (`true`/`false`), either synchronously or asynchronously (wrapped in Observable or Promise). When we declare logic inside them, we then need to reference guards in `appRoutes`:

```ts
const appRoutes = [
  { path: "", component: HomepageComponent },
  { path: "users", component: UsersComponent, canActivate: [AuthGuardService], children: [
      { path: ":userId", component: UserComponent },
      { path: ":userId/settings", component: UserSettingsComponent },
      { path: "add", component: AddUserComponent },
      { path: ":userId/edit", component: EditUserComponent }  
    ]
  },
  { path: "settings", component: SettingsComponent },
]
```

Alternatively, instead of boolean value, we can return object of type `UrlTree` (possibly wrapped in Promise or Observable) to perform automatic redirection (f.e. returning user back to authentication page if they cannot enter specified route). We can do this by returning from `canActivate()`:

```ts
export class AuthGuard implements CanActivate {

  constructor(private router: Router) { }
  
  canActivate(
    route: ActivatedRouteSnapshot,
    state: RouterStateSnapshot
  ): Observable<boolean | UrlTree> | Promise<boolean | UrlTree> | boolean | UrlTree { 
    (...)
    return this.router.createUrlTree(["/auth"])
  }
}
```

> **Note**: `createUrlTree()` accepts parameter in the same form as in `navigate()` method!

From now on, all routes starting from `/users` (including base `/users`) will not be accesible if `canActivate` function returns `false`. If we use `canActivateChild` instead:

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

the only difference will be that `/users` endpoint won't be protected, but all its children will.


## `canDeactivate`

The `canDeactivate` guard can be used to protect from unwanted or accidental leaving the current path (for example with unsaved changes). We can declare guard service similarly as previous guards, but there is one fundamental difference. Decision about deactivating route must be done based on data from the component, thus the logic must be stored within the component. Because `CanDeactivate` interface is a generic (it accepts type parameter) we must pass component type to it. We can solve this problem in more general manner by defining custom interface:

```ts
export interface CanComponentDeactivate {
  canDeactivate: () => Observable<boolean> | Promise<boolean> | boolean
}
```

And make our component implement it:

```ts
export class CustomComponent implements CanComponentDeactivate {
  canDeactivate(): Observable<boolean> | Promise<boolean> | boolean {
    if(<condition>) {
      (...)
      return false
    }
    else return true
  }
}
```

Now, we should be able to pass this interface as generic type to the `CanDeactivate` interface and use it with any component implementing `CanComponentDeactivate`.

```ts
export class CanDeactivateGuardService implements CanDeactivate<CanComponentDeactivate> {
  canDeactivate(
    component: CanComponentDeactivate
    route: ActivatedRouteSnapshot,
    state: RouterStateSnapshot,
    nextState?: RouterStateSnapshot
  ): Observable<boolean> | Promise<boolean> | boolean { 
    return component.canDeactivate()
  }
}
```

To enable this guard, we must also add it to path's `canDeactivate` array in `appRoutes`.