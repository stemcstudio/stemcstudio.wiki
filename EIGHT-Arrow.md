![Arrow](https://raw.githubusercontent.com/stemcstudio/stemcstudio/master/images/eight-arrow.png)

[Arrow Example](https://www.stemcstudio.com/#/gists/37e9e5fa96f71e345e7933937b5bb293)

### Easiest way to create an Arrow

The easiest way to create an Arrow is by supplying no arguments to the Arrow constructor.

```typescript
/**
 * The arrow created does not yet have access to the graphics context.
 */
const arrow = new EIGHT.Arrow(engine)
// Adding the arrow to the Scene gives it access to the graphics context. 
scene.add(arrow)

// In the animation callback function ...
// The arrow is rendered because it is in the list of `Renderable`
// objects maintained by the scene.
scene.draw(ambients)
```

### Setting the common Arrow properties 

```typescript
// The default vector is e2.
arrow.h = 0.5
// The default color is not defined.
arrow.color = EIGHT.Color.yellow
// The position of the arrow is given by the uppercase `X` (vector) property.
// The position corresponds to the tail of the arrow.
arrow.X = e1
// The attitude of the arrow is given by the uppercase `R` (spinor) property.
arrow.R = ...
```

### Best way to create an Arrow

The most efficient way to render multiple arrows is to create *one* `Arrow` graphics instance and `render` it in multiple places corresponding to your model. In other words, the best practice is to separate your model from the graphical representation.

```typescript
/**
 * Providing the contextManager allows the arrow to be drawn independently of a Scene.
 * This is because the contextManager provides access to the graphics context.
 */
const arrow = new EIGHT.Arrow({contextManager: engine})

// In the animation callback function ...
arrow.color = EIGHT.Color.red
arrow.X = -0.5 * e1
arrow.render(ambients);

arrow.color = EIGHT.Color.blue
arrow.X = +0.5 * e1
arrow.render(ambients);
```
