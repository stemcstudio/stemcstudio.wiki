### Easiest way to create a Sphere

The easiest way to create a Sphere is by supplying no arguments to the Sphere constructor.

```typescript
const sphere = new EIGHT.Sphere()
scene.add(sphere)

// In the animation callback function ...
scene.draw(ambients)
```

### Setting the common Sphere properties 

```typescript
// The default radius is 1.
sphere.radius = 0.5
// The default color is not defined.
sphere.color = EIGHT.Color.yellow
// The position of the sphere is given by the uppercase `X` (vector) property.
sphere.X = e1
// The attitude of the sphere is given by the uppercase `R` (spinor) property.
sphere.R = ...
```

### Best way to create a Sphere

The most efficient way to render multiple spheres is to create *one* `Sphere` graphics instance and `render` it in multiple places corresponding to your model. In other words, the best practice is to separate your model from the graphical representation.

```typescript
/**
 * Providing the contextManager allows the sphere to be drawn independently of a Scene.
 */
const sphere = new EIGHT.Sphere({contextManager: engine})

// In the animation callback function ...
sphere.color = EIGHT.Color.red
sphere.X = -0.5 * e1
sphere.render(ambients);

sphere.color = EIGHT.Color.blue
sphere.X = +0.5 * e1
sphere.render(ambients);
```

### Creating a solid Sphere 

```typescript
const sphere = new EIGHT.Sphere({contextManager: engine, k: 2})
```

### Creating a wireFrame Sphere

```typescript
const sphere = new EIGHT.Sphere({contextManager: engine, k: 1})
```

### Creating a point Sphere

```typescript
const sphere = new EIGHT.Sphere({contextManager: engine, k: 0})
```
