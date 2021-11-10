# Initial setup

To handle animations difficult to implement using standard CSS methods (`translate` and `transform`), we can leverage built-in **Angular** functionality. To enable support for animations, we must start by installing additional library:

`npm install --save @angular/animations`

And additionally, we must add an extra module to the custom module in which we want to use animations:

```ts
import { BrowserAnimationsModule } from "@angular/platform-browser/animations";

@NgModule({
  declarations: [
    (...)
  ],
  imports: [
    (...)
    BrowserAnimationsModule
    (...)
  ]
})
export class AppModule { }
```

# Usage

## Defining and registering animation

Basic principle of animations is switching between various states defined for given HTML element. To define animation within a given component, we must add additional array inside `@Component()` decorator - `animations`. It stores triggers for multiple animations. Trigger is a function to which we pass name of animation and list of its possible states. Each state has its own name and set of styles connected with it:

```ts
import { trigger, state, style } from "@angular/animations"

@Component({
  (...)
  animations: [
    trigger("customanimation", [
      state("initial-state", style({
        backgroundColor: "white"
      })),
      state("alternate-state", style({
        backgroundColor: "red"
      }))
    ])
  ]
})
export class CustomComponent {
  state = "initial"
}
```

We must also remeber about creating a property inside the component that will hold the current value of state. In order to bind HTML element to newly created animation, we must reference it by name inside the template:

```html
<section>
  <div [@custom-animation]="state"> Animated element </div>
</section
```

## Switching states

When animation was created, we can fire trigger by simply switching the value of `state`. We can do it anywhere in the code, as a response to user actions or any other events.

```ts
onAnimate() {
  this.state === "initial" ? this.state = "alternate" : this.state = "initial
}
``` 

In the above example, each call to `onAnimate()` function will trigger state change and, as a consequence, an animation defined for it.

## Transitions

For now, switching between states change element's styling immediately, without any *actual* animation. We can change this by defining a transition inside the trigger. Transition is the process of switching from one state to another. It can be difned like this:


```ts
import { trigger, state, style, transition, animate } from "@angular/animations"

@Component({
  (...)
  animations: [
    trigger("customanimation", [
      state("initial-state", style({
        backgroundColor: "white"
      })),
      state("alternate-state", style({
        backgroundColor: "red"
      })),
      transition("initial-state => alternate-state", animate(1000)),
      transition("alternate-state => initial-state", animate(1000))
    ])
  ]
})
export class CustomComponent {
  state = "initial"
}
```

First argument for `transition()` method is string containing starting and resulting state names separated by `=>`, and second - function used for animating (`animate()` which takes the duration in milliseconds as parameter). When the animation should be exactly the same in both directions, we can use shorthand syntax:

```ts
transition("initial-state <=> alternate-state", animate(1000))
```

We can also use wildcard character (`*`) to apply animation for all transition starting from or ending with defined state:

```ts
transition("* => initial-state", animate(500))
```

### Transition phases

By default, transition smoothly changes styling related to one state to styles associated with the second state. However, we can create more advanced transition with intermediate steps, by passing array instead of single function as second `transition()` parameter:

```ts
transition("initial-state => alternate-state", [
  style({
    borderRadius: "50%"
  }),
  animate(500, style({
    backgroundColor: "yellow"
  })),
  animate(500)
])
```

> **Note**: Last element of the transition phases array should be `animate()` with single argument, to smoothly finish the animation at resulting state

We can use multiple animations during the transition, or simply change styles without animating it. In the second parameter of `animate()` we can pass `style()` function with object containing styles that should be changed on that step.

## Adding and deleting elements

Special type of animations are those which fires upon adding new element to the DOM or removing it. To reflect such cases, we can use special state with reserved name - `void`. We can use this name in transition to define animation for element being added (`"void => *"`) or removed (`* => void"`). As a shorthand, we can also use `:enter` and `:leave` aliases in the name of transition.

### Adding element

```ts
transition("void => *", [
  style({
    opacity: 0
  }),
  animate(500, style({
    opacity: 1
  }))
])
```

### Deleting element

```ts
transition("* => void", [
  animate(500, style(
    opacity: 0
  ))
])
```

## Specifying keyframes

We can specify keyframes inside `animate()` to gain more precise control over the animation by defining styling at various stages of the animation process. We can do this by simply wrapping array of animation step inside `keyframes()` function:

```ts
animate(1000, keyframes([
  style({
    opacity: 0,
    offset: 0
  }),
  style({
    opacity: 0.5,
    offset: 0.3
  }),
  style({
    opacity: 0.9,
    offset: 0.6
  }),
  style({
    opacity: 1,
    offset: 1
  }),
]))
```

Offset is a relative value of the animation progress, where `0` means the start of the transition, and `1` - its end.

## Grouping animations

In some cases, we want to run concurrent animations on the same time (but for example with different timings). But if we specify multiple animations as array inside `transition()`, they will be triggered sequentially. To change this, we can use `group()` function to wrap together multiple animations:

```ts
transition("initial-state => alternate-state", group([
  animate(500, style({
    backgroundColor: "yellow"
  })),
  animate(1000, style({
    transform: "translateX(200px)
  }))
]))
```

All animations wrapped inside single `group()` will be then fired synchronously.

## Callbacks

When we defined animation on a specific HTML element, we can also listen to one of two events related to animations:

   - `start` - when the animation was triggered and is starting,
   - `done` - when animation was finished.

To listen to these events, we must use event binding like this:

```html
<section>
  <div 
    [@custom-animation]="state" 
    (@custom-animation.start)="onAnimationStart()"
    (@custom-animation.done)="onAnimationEnd()"
  > 
    Animated element 
  </div>
</section
```