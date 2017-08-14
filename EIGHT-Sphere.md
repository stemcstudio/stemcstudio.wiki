![Sphere](https://raw.githubusercontent.com/stemcstudio/stemcstudio/master/images/eight-sphere.png)

[Sphere Example](https://www.stemcstudio.com/#/gists/5c58e76429c8679e80fb6c7722ed5b7e)

<iframe width="560" height="315" src="https://www.stemcstudio.com/#/gists/5c58e76429c8679e80fb6c7722ed5b7e" frameborder="0"></iframe>

### Easiest way to create a Sphere

The easiest way to create a Sphere is by supplying no arguments to the Sphere constructor.

```typescript
/**
 * The sphere created does not yet have access to the graphics context.
 */
const sphere = new Sphere(engine)
// Adding the sphere to the Scene gives it access to the graphics context. 
scene.add(sphere)

// In the animation callback function ...
// The sphere is rendered because it is in the list of `Renderable`
// objects maintained by the scene.
scene.draw(ambients)
```

### Setting the common Sphere properties 

```typescript
// The default radius is 1.
sphere.radius = 0.5
// The default color is not defined.
sphere.color = Color.yellow
// The position of the sphere is given by the uppercase `X` (vector) property.
// The position corresponds to the center of the sphere.
sphere.X = e1
// The attitude of the sphere is given by the uppercase `R` (spinor) property.
sphere.R = ...
```

### Best way to create a Sphere

The most efficient way to render multiple spheres is to create *one* `Sphere` graphics instance and `render` it in multiple places corresponding to your model. In other words, the best practice is to separate your model from the graphical representation.

```typescript
/**
 * Providing the contextManager allows the sphere to be drawn independently of a Scene.
 * This is because the contextManager provides access to the graphics context.
 */
const sphere = new Sphere(engine)

// In the animation callback function ...
sphere.color = Color.red
sphere.X = -0.5 * e1
sphere.render(ambients);

sphere.color = Color.blue
sphere.X = +0.5 * e1
sphere.render(ambients);
```

### Creating a solid Sphere 

```typescript
const sphere = new Sphere(engine, {mode: 'mesh'})
```

### Creating a wireFrame Sphere

```typescript
const sphere = new EIGHT.Sphere(engine, {mode: 'wire'})
```

### Creating a point Sphere

```typescript
const sphere = new EIGHT.Sphere(engine, {mode: 'points'})
```
