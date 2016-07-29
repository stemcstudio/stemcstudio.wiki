## Overview

EIGHT integrates Geometric Algebra with 3D graphics abstractions. This allows objects to be configured in space using position (vector) and attitude (rotor) as the kinematic variables. Furthermore, this can be done with a single *multivector* datatype. You may be more familiar with 3D libraries that use separate *vector* and *quaternion* data types.

## Geometric3

EIGHT gives the name `Geometric3` to the multivector class for 3D geometry in Euclidean space. It should be noted that, for performance reasons, the Geometric3 class creates mutable instances. However, Geometric3 posseses two APIs. When used through the *dunder* (double underscore) methods, the Geometric3 instances are not mutated and behave as immutable types.

For example (don't normally do this)

```typescript
/**
 *  B = e1 ^ e2 
 */
const B = e1.__wedge__(e2);
```  

The syntax looks a bit awkward, but that is OK because this is usually achieved automatically when *Operator Overloading* is turned on in STEMCstudio. Instead you would simply write:

```typescript
const B = e1 ^ e2;
```

Here is the same thing being done through the mutation API.

```typescript
const B = e1.clone().wedge(e2);
```

## How can this be used to optimize a graphics program?

As an example, EIGHT typically contains the following snippet inside the rendering loop:

```typescript
  // Keep the directional light pointing in the same direction as the camera.
  dirLight.direction.copy(camera.look).sub(camera.eye);
```

The same result could have been done (less efficiently) using operator overloading:

```typescript
  dirLight.direction = camera.look - camera.eye;
```

This operator overloading code is certainly clearer, but it creates a temporary variable from the subtraction which is then copied into the `position` attribute of the `dirLight` object. 

### Useful "Constants"

The following module creates useful constants. However, remember that `Geometric3` is mutable so that there is no guarantee that these values won't be changed if you use the mutation methods carelessly.

```typescript
//
// Basis elements
//
export const zero = EIGHT.Geometric3.zero()
export const one = EIGHT.Geometric3.one()
export const e1 = EIGHT.Geometric3.e1()
export const e2 = EIGHT.Geometric3.e2()
export const e3 = EIGHT.Geometric3.e3()

/**
 * The pseudoscalar for Euclidean 3D Geometric Space.
 */
const I  = e1 ^ e2 ^ e3

//
// Universal functions
//
export const exp = EIGHT.exp
export const log = EIGHT.log
export const cos = EIGHT.cos
export const sin = EIGHT.sin

//
// Constants
//
/**
 * A complete turn, 2 * π.
 */
export const τ = 2 * Math.PI
```