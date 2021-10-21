<p align="center">
	<img width="250px" src="https://angular.io/assets/images/logos/angular/angular.png" />
</p>

# Serving Angular application

As was already said, **Angular** is a framework for building Single Page Applications. But how exactly does it work? Let's take a closer look to the the processes performed by the **Angular** framework to generate an interactive application.

## Entry point

When we run `ng serve`, Angular CLI starts by analyzing the whole application's entry point - `src/main.ts` file. If we'll examine its content, we will find one notable instruction there:

```ts
platformBrowserDynamic().bootstrapModule(AppModule)
  .catch(err => console.error(err));
```

## App module

We can clearly see that **Angular** is _bootstraping_ (starting in other words) an `AppModule`. We can find this module in `src/app/app.module.ts`:

```ts
@NgModule({
  declarations: [AppComponent],
  imports: [BrowserModule],
  providers: [],
  bootstrap: [AppComponent]
})

export class AppModule { }
```

In here, we can see that this module i starting some components from the `bootstrap` array in its definition. Initially, the only name present there is `AppComponent`.

## App component

This redirects us to `src/app/app.component.ts`, where we can find the following definition of `App` component:

```ts
@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  title = 'recipe-book';
}
```

Here, the `selector` property defined in `@Component` annotation, corresponds to the name of HTML tag from `index.html` file. 

## HTML entry point

This is the page hosted by the server and loaded at the start of the application:

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>RecipeBook</title>
  <base href="/">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" type="image/x-icon" href="favicon.ico">
</head>
<body>
  <app-root></app-root>
</body>
</html>
```

This `selector` name is used by Angular for interpreting custom tags in HTML templates and replacing them with appropriate component content from the template defined for single component.

***

This is an overall look on the process **Angular** is performing in the background to make the application up and running. Similar steps are taken for other custom components as they are all related to the base on - `AppComponent` from the `AppModule`.
