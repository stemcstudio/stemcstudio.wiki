### Easiest way to create a Sphere

```typescript
const sphere = new EIGHT.Sphere()
scene.add(sphere)
```

### Setting the Sphere properties 

```typescript
sphere.radius = 0.5
sphere.color = EIGHT.Color.yellow
sphere.X = e1
```

### Best way to create a Sphere

The most efficient way to render multiple spheres is to create *one* `Sphere` instance and `render` it in  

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
