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