<p align="center">
	<img width="250px" src="https://ngrx.io/assets/images/badge.svg" />
</p>

> **NgRx** is a reactive state management solution for **Angular**

> **NgRx** is inspired by **Redux**, state management pattern known from React framework

> **NgRx** is based on the foundation of **RxJs**


# Definitions

State of the application is the collection of all currently preserved values, configurations, and data that can reflect both the UI and the logic of the app. Managing state becomes a serious topic especially in case of bigger projects. State of a JavaScript web application is not persistent, it vanishes completely on page reloading. Persistent data shall be stored separately, in the backend.

In **Angular**, by default state is managed mostly inside services. Small chunks of state management happens also inside the component - in fact each property stored inside component's class that can influence the look and behavior of the application is a part of the state (so-called *local state*). This approach is good and the most suitable for the majority of small and mid-size projects.

## **NgRx** library

**NgRx** introduces the concept of centralized, easy-managable state of the whole application. Such approach has a couple of significant advantages:

   - centralized state means easy maintenance,
   - single source of truth,
   - state immutability,
   - clear side effects handling.

**NgRx** relies on several base entities:

   - **state** - object storing current application state,
   - **actions** - unique types of events, carrying payload, dispatched upon user action or by background processes,
   - **reducers** - functions capturing actions, responsible for transitioning (updating) state,
   - **selectors** - functions used for retrieving intended parts of the state.

To use **NgRx** in the project, it must be first installed:

`npm install --save @ngrx/store`

We can also use additional command to auto matically set up initial store:

`ng add @ngrx/store@latest`

And also enable schematics in order to be able to generate **NgRx** building blocks using CLI:

`ng add @ngrx/schematics@latest`

### **NgRx** architecture

<p align="center">
	<img width="80%" src="https://ngrx.io/generated/images/guide/store/state-management-lifecycle.png" />
</p>

# Setting store management

## Creating action

Whole store management relies on various actions being dispatched from different places in the code. Action is a class that has a type identifier and optional payload. We can create new action, following the **NgRx** convention, like so:

```ts
export const CUSTOM_ACTION = "CUSTOM_ACTION"
export class CustomAction implements Action {
  readonly type = CUSTOM_ACTION
  payload: User
}
```

> **Note**: `type` is the only required property for `Action` interface. Other props are optional and can have any valid names.

Actions are reffered to using string identifiers, but creating constant for storing it leads to less error-prone solution, as it will be easier to track typos in action type. **Action identifiers must be unique across the whole application!** One commonly used pattern used too avoid accidental conflicts, is prefixing, where all actions related to a certain reducer or app feature have unique prefix. Commonly this looks like this:

```ts
export const LOGIN = "[Auth] LOGIN"
export const LOGOUT = "[Auth] LOGOUT"
```

> ❗ **Note**: Each dispatched actions reaches **ALL** registered reducers! ❗ 

## Creating reducer

**Reducer** is a function that has access to state, receives actions of certain type and updates this state accordingly, returning modified version. In the simplest version, **reducer** capturing single action may look like this:

```ts
import { CUSTOM_ACTION, CustomAction } from "./custom.action.ts"

const initialState = {
  users: [
    { name: "John", age: 34 },
    { name: "Jane", age: 27 }
  ]
}

export function CustomReducer(state = initialState, action: CustomAction) {
  switch(action.type) {
    case "CUSTOM_ACTION": 
      return { ...state, users: [ ...state.users, action.payload ] }
    default:
      return state
  }
}
```

## Registering a store

To use newly created reducer and dispatch an action, we must register the **NgRx** store. First required step is to include `StoreModule` in application module where we want to use the store together with the list of all declared reducers, defined similarly to routes in case of `RouterModule`:

```ts
import { CustomReducer } from "./store/custom.reducer"

@NgModule({
  (...)
  imports: [
    (...)
    StoreModule.forRoot({
      customReducer: CustomReducer
    })
  ]
})
export class AppModule { }
```

With store imported in the module, we can inject it in any component that we need:

```ts
constructor(private store: Store<customReducer: { users: User[] }>) { }
```

Note that `Store<>` is a generic type. We must pass to it the shape of the store object.

## Selecting state

For retrieving parts of the state, we can use so-called **selectors**. In the basic apporoach, we may simply reference the part of the store we are interested in using string identifier specified inside object passed to `StoreModule.forRoot()`:

```ts
this.store.select("customReducer")  // this will return object storing an array of users
```

## Dispatching action

Actions can be dispatched (*fired*) using `dispatch()` method on injected store. As a parameter, we pass the instance of particular action class with required arguments.

```ts
this.store.dispatch(new CustomAction(new User("Jack", 44)))
```

## Merging multiple reducers

When the number of reducers grows bigger, it may be good idea to store and combine them outside of the `StoreModule.forRoot()` in module definition. For this, we can create global `appReducer` and set feature reducers as its state:

```ts
import * as fromUsers from "../users/store/users.reducer"
import * as fromAuth from "../auth/store/auth.reducer"

export interface AppState {
  users: UsersReducer,
  auth: AuthReducer
}

export const appReducer: ActionReducerMap<AppState> = {
  users: fromUsers.usersReducer,
  auth: fromAuth.authReducer
}
```

And pass this global state inside the module:

```ts
StoreModule.forRoot(appReducer)
```

# Side effects

We call all operations performed within the application, that rely on external resources and intergrations, and uses data from outside function's argument list, **side effects**. HTTP requests, calls to database, using local storage or any other time-based actions are **side effects**. **NgRx** offers a method of handling such operations within the context of reactive store.

To enable library for dealing with side effects from `NgRx`, we must install it:

`npm install --save @nrgx/effects`

