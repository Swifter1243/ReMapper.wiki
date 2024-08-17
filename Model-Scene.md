# Model Objects

A "model" processed by a `ModelScene` composes of an array of `ModelObject`s. A `ModelObject` is structured like so:
```ts
{
   position: [x,y,z] or [[x,y,z,t,easing?], ...],
   rotation: [x,y,z] or [[x,y,z,t,easing?], ...],
   scale: [x,y,z] or [[x,y,z,t,easing?], ...],
   color?: [r,g,b,a?]
   group?: string
}
```
* Note: `?` notates the element is optional

- `position`, `rotation`, and `scale` describe the position or movement of the object.
- `color` can be interpreted differently depending on the context of the model. For example, in [model to wall](Walls#model-to-wall) it encodes the color of the walls.
- `group` describes the name of the [group](#groups) this object will be represented by.

# Groups

