# Definition

When you generate a new component using `ng generate component` command, or when you create it manually, CSS (or CSS preprocessor) stylesheet is a part of each component structure. By such structure, **Angular** ensures that **view encapsulation** is preserved within the application.

**View encapsulation** is a method of separating styles defined for each particular component. When you declare styles at the component level, they are visible and applicable only to this component. This is the default **Angular** configuration and it shall be used whenever possible.

# Overwriting encapsulation

Even though view encapsulation is by default enabled in every component, a way to overwrite these settings exists. However, it shall be used with caution as global styling is much more difficult to maintain, and this change may cause unexpected behaviour in all other components.

In fact, the framework supports three modes of **view encapsulation**:

- `Emulated` - default setting; **Angular** adds unique attribute to every node in a given component so styles defined for this component are applicable only to it.
- `ShadowDom` - native encapsulation with the use of **ShadowDOM** - mechanism built-in in browser but still lacking [full support](https://caniuse.com/shadowdomv1).
- `None` - no encapsulation; styles declared in such component's directory will be treated as global.

This setting can be changed in component metadata:

```ts
@Component({
  selector: "app-custom-component",
  templateUrl: "./custom-component.component.html",
  styleUrls: ["./custom-component.component.css"],
  encapsulation: ViewEncapsulation.[ENCAPSULATION_MODE]
})
export class CustomComponent {
  (...)
}