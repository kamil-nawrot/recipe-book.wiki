<p align="center">
	<img width="250px" src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/5b/HTTP_logo.svg/1920px-HTTP_logo.svg.png" />
</p>

# Communication

Apps built with **Angular** are front-end part of the web application as a whole. In practice, in most cases it becomes inevitable to also have back-end part, with server and potentially a database, to 

   - make data persistent, 
   - perform computations that cannot or should not be perfomed in the browser,
   - provide some analytics,

and many other reasons. Thus, we need a way of communication between **Angular** application and underlying service. This communication is most often realised via API. API is an interface exposed by server, which front-end application can reach in order to retrieve or send data. Mean of this communication are **requests** of various kind. In majority of cases they are not leveraging **HTTP** protocol.

## HTTP request

**Request** is a single query to the back-end. Each **HTTP** request consists of:

   - URL (API endpoint), for example `/users/1` - identifier of given resource or action that must be fired when this request is delivered;
   - type (HTTP verb), for exaple `GET`, `POST`, `PUT`, `DELETE` - type of request defining which type of action should be taken;
   - headers, for example `Content-Type` - metadata and configuration of the request;
   - body (for some types) - data payload that is passed together with the request.

In order to utilize HTTP protocol in **Angular** application, it is necessary to include `HttpClientModule` in application module - it will allow us to inject the client inside the component and use it for sending request and processing responses.

# Sending requests

**Angular** ships with client that allows fast and easy request sending. To use it, we need to import `HttpClientModule` inside `AppModule` imports array, and import `HttpClient` inside the component where we want to send requests. Additionally, client must be injected in component's constructor:

```ts
import { HttpClient } from "@angular/common/http"

@Component({
   selector: "app-custom-component",
   templateUrl: "./custom-component.component.html"
})
export class CustomComponent {
  
  constructor(private http: HttpClient)
}
``` 

## `POST` requests

To send request of type `POST`, we can use `post()` method of `HttpClient`. We must provide two mandatory parameters: URL endpoint and body of the request. `post()` method returns an Observable with response to the request. **We must remember to subscribe to it, otherwise request won't be sent at all!**

```ts
this.http.post(
  "http://example-domain.com/example/endpoint/1", 
  { username: "John Doe", age: 27 }
).subscribe(response => {
  console.log(response)
})
```

## `GET` requests

`GET` request are used to fetch data from the server. Thus, they do not require any payload - we must only specify URL endpoint of the resources we would like to retrieve. **Rule about the necessary subscription is still valid!**

```ts
this.http.get("http://example-domain.com/example/endpoint/1").subscribe(response => {
  console.log(response)
})
```

`get()` is a generic function, so to utilize TypeScript functionalities, we can pass expected type of the response to it:

```ts
this.http.get<User[]>("http://example-domain.com/example/endpoint/1").subscribe(response => {
  console.log(response)
})
```

`DELETE` requests

To remove entities from the backend, we can use `DELETE` request, working in a similar way as `GET`:

```ts
this.http.delete("http://example-domain.com/example/endpoint/1").subscribe(() => {
  console.log("Successfully deleted!")
})
```

---

As a app design principle, handling request should be outsourced from components to separate services. Components should only manage operations directly related to interface and underlying template. If response of a request has to be used inside the component, we may returned prepared Observable from the service, and utilize readty-to-use response. All preprocessing should be handled in services.


# Error handling

Errors can occur on many stages during Internet communication. They may be caused by:

   - server errors or temporal unavailability,
   - defected data sent in request body,
   - netowrk issues,
   - lack of authentication.

## Using error function in subscription

In **Angular**, we can handle errors using second function passed to `subscribe()` function, triggered when an exception occurs. Inside it, we can set a flag for displaying error message in UI, redirect user, or any other reasonable action.

```ts
this.http.get("http://example-domain.com/example/endpoint/1").subscribe(response => {
  console.log(response)
}, error => {
  console.log(error.message)
  this.errorState = true
})
```

## Using Subject

Sometimes, for example when the request is being handled in a service, we cannot easily update component's template inside `error` function of the `subscribe()` method. In such cases, we can use Subject, which will emit information about the error to all components interested in it.

```ts
errorSubject: Subject<string> = new Subject<string>()

this.http.get("http://example-domain.com/example/endpoint/1")
  .subscribe(response => {
    console.log(response)  
  }, error => {
    this.error.next(error.message)
  })
```

## Using Observable operator

Alternatively, for handling generic errors, we can use `catchError()` operator on the Observable returned from the HTTP request to perform any operations before throwing an actual error. This can be done like this:

```ts
this.http.get("http://example-domain.com/example/endpoint/1")
  .pipe(
    catchError(errorResponse => {
      (...)
      return throwError(errorResponse)
    }
  )
  .subscribe(response => {
    console.log(response)
})
```

# Request configuration

To every method from `HttpClient` responsible for sending a request, we can pass additional object with this request config. Inside it, we can specify more detailed properties of the request being sent.

## Headers

To include extra headers in the request, we can attach them in the config object like this:

```ts
this.http.get("http://example-domain.com/example/endpoint/1", {
  headers: new HttpHeaders({
    "CustomHeaderName": "Custom Header Content"
  })
}).subscribe(response => {
  console.log(response)
})
```

## Query parameters

To concatenate single quey param to the URL endpoint, we could write:

```ts
this.http.get("http://example-domain.com/example/endpoint/1", {
  params: new HttpParams().set("custom", "key")
}).subscribe(response => {
  console.log(response)
})
```

If we want to pass multiple parameters, we can create an object and append subsequent key-value pairs to it:

```ts
let queryParams = new HttpParams()
queryParams = queryParams.append("custom", "key")
queryParams = queryParams.append("another-custom", 2)

this.http.get("http://example-domain.com/example/endpoint/1", {
  params: queryParams
}).subscribe(response => {
  console.log(response)
})
```

> **Note**: `HttpParams` is immutable, meaning we must each time overwrite old value with the new one!

## Response format

By default, **Angular** automatically extracts the actual content from the whole response sent by the server, which in most cases is the most interesting part for front-end application. However, we may also want to get access to other parameters of the response (i.e. status code or headers). So we can change this setting using `observe` property within request config object. Possible values of this prop are:

   - `body` - default setting; response available in subscription is in fact only the body of the response;
   - `response` - we get access to the whole response object with status code, headers, and other metadata; body is available under `response.body`;
   - `events` - for observing events that may be fired during the process of communication (request was sent, uploading status, downloading status, custom events)

```ts
this.http.get("http://example-domain.com/example/endpoint/1", {
  observe: "response"
}).subscribe(response => {
  console.log(response)
})
```

## Response content type

We can also manipulate the output format of the response body. By default it is parsed to JSON, but we can change that by setting `responseType` property accordingly to our needs: we can get response as text or blob, for example.

```ts
this.http.get("http://example-domain.com/example/endpoint/1", {
  responseType: "text"
}).subscribe(response => {
  console.log(response)
})
```

# Interceptors

**HTTP interceptor** is a service capable of inspecting and modifying request on its way from application to the server and during returning. They can be used for variety of tasks, including authentication, and logging. Each interceptor in the chain gets access to the request, can work on it, and then passes the data to the next interceptor or to the server if this was the last one. 

## Creating an interceptor

Technically, an interceptor is a service implementing `HttpInterceptor` interface:

```ts
import { HttpInterceptor } from "@angular/common/http"

@Injectable()
export class AuthInterceptorService implements HttpInterceptor {
  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    (...)
    return next.handle(req)
  }
}
```

The `next.handle(req)` method i a way for passing the request further and it should be a return value from any interceptor to not block the flow of the request. Inside required method `intercept()`, we can access the request data and modify it or perform any other necessary actions.

We can also generate interpcetor's boilerplate code using CLI command:

`ng generate interceptor <interceptor-name>`

## Providing an interceptor

To enable created interceptor it must be provided. However, the way of doing so is different than in case of standard services. To add an injector to the `AppModule` we must pass a special object to the `providers` array:

```ts
@NgModule({
  (...)
  providers: [{
    provide: HTTP_INTERCEPTORS, useClass: AuthInterceptorService, multi: true
  }]
})
export class AppModule { }
```

> **Note**: Property `multi` is used to allow multiple interceptor chaining!

To provide multiple interceptors, it is sufficient to add same-structured object to the providers array for each register interceptor. **The order of declaration matters!**

## Modifying request config

Even though we can modify the request inside `intercept()`, the `req` object itself is immutable. Thus, in order to apply changes we must clone it and then pass modified version to the next step:

```ts
@Injectable()
export class AuthInterceptorService implements HttpInterceptor {
  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    const modifiedReq = req.clone({
      headers: req.headers.append("Auth", "<AUTH_TOKEN_VALUE>")
    })
    return next.handle(modifiedReq)
  }
}
``` 

## Modifying response

Interceptor's `next.handle()` returns an Observable. This allows us, to use it in order to log or modify the response being sent through. To do this, we must chain `pipe()` to the return value, inside which we can use any operators to see and/or transform the response:

```ts
@Injectable()
export class AuthInterceptorService implements HttpInterceptor {
  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    const modifiedReq = req.clone({
      headers: req.headers.append("Auth", "<AUTH_TOKEN_VALUE>")
    })
    return next.handle(modifiedReq).pipe(tap(event => {
      if(event.type === HttpEventType.Response) {
        console.log(event.body)
      }
    }))
  }
}
```