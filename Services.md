# Definition

**Services** are classes intended for performing a narrow set of well-defined operations. When **components** should be focused on enabling user experience and creating view, **services** ought to contain as much business logic as possible. This modularity and division between *view component* and *logic components* (**services**) results in cleaner and more reusable code.

Services are mainly utilized for:
   - logic centralization,
   - common data storage,
   - communication between components.

## Dependency Injection

**Services** in **Angular** rely on a concept called **dependency injection**. **Dependency** is a resource on which a given component depends - for example, it uses methods provided in this dependency or make use of it in any other possible way. All these dependencies can be provided to a component via injection - their instances will be added to the component's class automatically by the framework. All we need to do is to inform **Angular**, which dependencies will be required.

### Hierarchy

When we inject a service to a particular component, the same instance of that service is propagated down to all component's children. In fact, we can inject service in:
   - module, especially `AppModule` - the service instance will be then available in the whole module or even application,
   - `AppComponent` - the service instance will be available for all components in the application (but not to other services),
   - any other component - the service instance will be then available to the component where it was injected and all its children.

If we inject a service separately into the parent component and one of its children, we will get two separate instances of this service. Sometimes it is intended, but in many cases it may lead to errors and unexpected behaviour because for example, instead of single source of data, we have two separate sources which causes inconsistency.

# Usage

## Creating new service

The easiest way to create a new service is to use the Angular CLI command:

`ng generate service <service-name>` \
`ng g s <service-name>`

But it can also be done manually: it is enough to create a new `<service-name>.service.ts` file anywhere in the project source code, and export a service class there:

```ts
export class LoggingService {
  (...)
}
```

The next important step is to inject this service into a component. To do this, we must:
   - inform **Angular** about the dependency by adding service class to new `providers` array in component configuration object,
   - instantiate service in the component's constructor.

```ts
@Component({
  selector: "app-custom-component",
  templateUrl: "./custom-component.component.html",
  styleUrls: ["./customcomponent.component.css"],
  providers: [LoggingService]
})
export class CustomComponent {
  constructor (private loggingService: LoggingService) {}
}
```

> ❗ **Note**: We should not include service in `providers` if it was already injected in a parent component, unless we want to have two separate instances of that service! ❗ 

### `@Injectable()`

Alternatively, instead of registering service at the component level in `providers` array, we can use `@Injectable` decorator on a service class to declare, where this service should be provided:

```ts
@Injectable({
  providedIn: "root"
})
export class Logging Service {
  (...)
}
```

This solution is newer and allows lazy loading, which may lead to better performance, especially in case of bigger applications. But still, both syntaxes are equally correct.

## Using service inside service

If we want to use the instance of a service inside the methods of another service, we must declare them at the level of `AppModule`, in `providers` array. Another requirement is that services to which other service will be injected, must be decorated with @Injectable()` (in other cases it's recommended, but not necessary). Besides that, we can use services in other services in the same fashion as we are working with them inside components.

## Using services for communication

One common use case when services prove a helpful concept is communication between components. Chaining `@Input()` and `@Output()` properties in order to pass the data from one component to another (which may exist in completely different part of the application structure) may become inconvenient and messy. Thus, we can utilize services that will be medium of the direct communication.

Let's start with defining the new event emitter inside service:

```ts
logUpdated = new EventEmitter<string>()
```

Now, we can leverage this `EventEmiter` in any component where this service is injected. If we emit event in one component:

```ts
this.loggingService.logUpdated.emit("Log was updated!")
```

We can capture it in the second component:

```ts
this.loggingService.logUpdated.subscribe((logData: string) => console.log(logData))
```