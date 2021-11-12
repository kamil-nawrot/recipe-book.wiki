<p align="center">
	<img width="250px" src="https://rxjs.dev/generated/images/marketing/home/Rx_Logo-512-512.png" />
</p>

> **Observable** is a special type, introduced by **RxJS** library, for developing asynchronous, event-based programs

> **Observables** are lazy push collections of multiple values

> An **Observable** is a lazily evaluated computation that can synchronously or asynchronously return zero to (potentially) infinite values from the time it's invoked onwards

# Definitions

## Observable

**Observables** are lazy push collections of multiple values. They are intended to fill the gap in the following table:

|      |  Single  |  Multiple  |
|:----:|:--------:|:----------:|
| **Pull** | Function |  Iterator  |
| **Push** | Promise  | OBSERVABLE |

*Pull* and *Push* are two approaches to communication between data producer and consumer. 
   - In *Pull* strategy, consumer decides when it will fetch the data from the source, producer does not have any knowledge about when this will happen. 
     Every JavaScript function is using *Pull* approach - consumer simply calls it and receives data from it whenever needed.
   - In case of *Push*, producer is responsible for deciding when data should be sent to consumer, which is unaware of when it will be delivered. The 
     most common *Push* system in JavaScript are Promises. Here, the Promise itself, not its caller, decides when resolved data will be passed to the 
     consumer.

|      |  Producer |  Consumer  |
|:----:|:--------:|:----------:|
| **Pull** | **PASSIVE**: Produces data when requested |  **ACTIVE**: Decides when data is requested  |
| **Push** | **ACTIVE**: Produces data at its own pace  | **PASSIVE**: Reacts to received data  |

> **Note**: Observable is **NOT** a Promise for multiple values!

Observable may emit any number of data packages over time it exists. There is no indication for receivers, when this data will arrive. 

## Observer

**Observer** is a piece of code that binds to an Observable and receives data emitted by this Observable. **Observer** is then responsible for:
   - handling incoming data,
   - handling errors emitted from bound Observable,
   - handling completion of the Observable's existence.

## Subject

**Subject** is a special type of **Observable**. While normal Observables are unicast (each subscribing observer gets owns an independent execution of the **Observable**), **Subjects** may be multicasted. They behave similiarly to event emitters. We can use `next()` method directly on **Subject** to programmatically trigger emission of change.

**Subjects** should be used instead of event emitters for cross-component component communicated whenever it's realized via services. Event binding that uses `@Output()` decorator cannot leverage **subject** mechanism.

### `BehaviorSubject`

Another type of **Subject** is **Behavior Subject**. The main difference between it and standard **Subject** is that it automatically emits its current value to every new subscriber. Thus, we don't need to subscribe to the **subject** before the value was updated to receive information about its current status. Second difference is that `BehaviorSubject` requires initial value passed on the time of declaring it.

# Usage

## Subscribing to an Observable

**Observable** can be a stream of results generated asynchronously over time. We can *observe* this stream by subscribing to the **Observable**. In the following example, very often used for implementing routing, `params` is an **Observable**

```ts
ngOnInit() {
  this.paramsSubscription = this.currentRoute.params.subscribe((data: Params) => {
    (...)
  })
}
```

> **Note**: By storing subscription in a component's property, we make it possible to use it in another lifecycle methods.

Every time `params` yields new data (storing route parameters), function passed to the **Observable** inside the `subscribe()` method will be invoked.

## Unsubscribing from an Observable

Even though built-in **Observables** shipped with **Angular** performs clean-up automatically, in case of custom **Observables**, to prevent memory leaks, we should always unsubscribe from them to stop receiving unwanted data.

```ts
ngOnDestroy() {
  this.paramsSubscription.unsubscribe()
}
```

# Custom Observables

## Predefined utility functions

Library that provides **Observable** type, ships with predefined functions that return **Observables**. One of such functions is `interval()` which yields incremental value every period of time:

```ts
import { interval } from "rxjs"

const counter = interval(1000).subscribe(count => {
  console.log(count)
})
```

Above code will print numbers in incrementing order, one number per second. 

## Building Observable from scratch

To build exactly the same **Observable** from scratch, we can write:

```ts
import { Observable } from "rxjs"

const customCounter = new Observable(observer => {
  let counter = 0
  setInterval(() => {
    observer.next(count)
    count++
  })
})
customCounter.subscribe(count => {
  console.log(count)
})
```

**Observable** constructor method takes callback with `observer` argument as a parameter. It is the representation of a consumer of the data - it has three most significant methods:
   - `observer.next()` - emits a value passed as an argument,
   - `observer.error()` - produces an error and cancels the Observable,
   - `observer.complete()` - informs about the completion of the Observable work.

To handle all three methods in `subscribe()` method, we can write it as follows:

```ts
import { Observable } from "rxjs"

const customCounter = new Observable(observer => {
  let counter = 0
  setInterval(() => {
    observer.next(count)
    count++
    if (count === 5) observer.complete()
    if (count > 5) observer.error(new Error("Counter is greater than 5!"))
  })
})

customCounter.subscribe(
  count => { console.log(count) }, 
  error => { console.log(error.message) }, 
  () => { console.log("Observable was completed") }
)
```

> **Note**: Throwing an error **DOES NOT** complete the Observable!

# Operators

In fact, most of the `rxjs` package usability comes from its built-in operators. They are functions that allow to compose asynchronous code to tailor Observable streams to the needs of a certain project. There are two main kinds of operators:

   - pipeable operators,
   - creation operators.

There are many tools to learn and understand `rxjs` operators, including:

   - [Tutorial with Examples](https://www.learnrxjs.io/learn-rxjs/operators)
   - [Operator Decision Tree](https://rxjs.dev/operator-decision-tree)
   - [Interactive Operator Diagrams](https://rxmarbles.com/)

## Pipeable operators

**Pipeable operators** are functions that accept an Observable as a parameter and return new, modified **Observable**. Such operators can be piped to **Observables** using the following syntax:

```ts
observable.pipe(operator()).subscribe()
``` 

> ❗ **Note**: `pipe()` method can accept multiple operators as subsequent parameters! ❗ 

It is a pure operations, as original Observable remains unchanged. **Pipeable operators** contains for example:

   - `map()` - for making operations on every value mitted from the Observable,
   - `filter()` - for filtering values from the Observable.
   - `mergeMap()`

The code below demostrates basic examples of **pipeable operators** usage:

```ts
const customCounterWithMap = customCounter.pipe(map(data => {
  return data + 1
})).subscribe(data => {
  console.log(data)
})
```

> Expected output: `1 2 3 4 5`

```ts
const customCounterWithFilter = customCounter.pipe(filter(data => {
  return data > 3
})).subscribe(data => {
  console.log(data)
})
```

> Expected output: `4 5`

