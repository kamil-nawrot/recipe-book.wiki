# Definition

**Services** are classes intended for performing a narrow set of well-defined operations. When **components** should be focused on enabling user experience and creating view, **services** ought to contain as much business logic as possible. This modularity and division between *view component* and *logic components* (**services**) results in cleaner and more reusable code.

Services are mainly utilized for:
   - logic centralization,
   - common data storage,
   - communication between components.

## Dependency Injection

**Services** in **Angular** rely on a concept called **dependency injection**. **Dependency** is a resource on which a given component depends - for example, it uses methods provided in this dependency or make use of it in any other possible way. All these dependencies can be provided to a component via injection - their instances will be added to the component's class automatically by the framework. All we need to do is to inform **Angular**, which dependencies will be required.

# Usage

## Creating new service

The easiest way to create new service is to use Angular CLI command:

`ng generate service <service-name>` \
`ng g s <service-name>`

But it can also be done manually: it is enough to create new `<service-name>.service.ts` file anywhere in the proces sourcecode, and export a service class there:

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
