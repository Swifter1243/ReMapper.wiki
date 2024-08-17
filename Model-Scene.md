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

# Groups

