# General Usage

A `Text` class handles creating objects from strings of text.

The constructor takes in a path to a [text model](#text-model) which will act as the "font" for the text.
```ts
const text = await rm.text('my_model')
```

You can use the `toObjects` function on it to create an array of read only [model object](Model-Scene#model-objects)s based on an input string.
```ts
const helloWorldText = text.toObjects('Hello World!')
```

# Text Model

