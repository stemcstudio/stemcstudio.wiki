![Box](https://raw.githubusercontent.com/stemcstudio/stemcstudio/master/images/eight-box.png)

[Box Example](https://www.stemcstudio.com/#/gists/2ab1e6d8d63200623e4dba63d9f5e5ad)

### Easiest way to create a Box

The easiest way to create a Box is by supplying no arguments to the Box constructor.

```typescript
/**
 * The box created does not yet have access to the graphics context.
 */
const box = new EIGHT.Box(engine)
// Adding the box to the Scene gives it access to the graphics context. 
scene.add(box)

// In the animation callback function ...
// The box is rendered because it is in the list of `Renderable`
// objects maintained by the scene.
scene.draw(ambients)
```

### Setting the common Box properties 

```typescript
// The default width is 1.
box.width = 0.5
// The default height is 1.
box.height = 0.5
// The default depth is 1.
box.depth = 0.5
// The default color is not defined.
box.color = EIGHT.Color.yellow
// The position of the box is given by the uppercase `X` (vector) property.
// The position corresponds to the center of the box.
box.X = e1
// The attitude of the box is given by the uppercase `R` (spinor) property.
box.R = ...
```

### Best way to create a Box

The most efficient way to render multiple boxes is to create *one* `Box` graphics instance and `render` it in multiple places corresponding to your model. In other words, the best practice is to separate your model from the graphical representation.

```typescript
/**
 * Providing the contextManager allows the box to be drawn independently of a Scene.
 * This is because the contextManager provides access to the graphics context.
 */
const box = new EIGHT.Box({contextManager: engine})

// In the animation callback function ...
box.color = EIGHT.Color.red
box.X = -0.5 * e1
box.render(ambients);

box.color = EIGHT.Color.blue
box.X = +0.5 * e1
box.render(ambients);
```

### Creating a solid Box 

```typescript
const box = new EIGHT.Box({contextManager: engine, k: 2})
```

### Creating a wireFrame Box

```typescript
const box = new EIGHT.Box({contextManager: engine, k: 1})
```

### Creating a point Box

```typescript
const box = new EIGHT.Box({contextManager: engine, k: 0})
```
