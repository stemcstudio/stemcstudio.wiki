## Overview

EIGHT integrates Geometric Algebra with 3D graphics abstractions. This allows objects to be configured in space using position (vector) and attitude (rotor) as the kinematic variables. Furthermore, this can be done with a single *multivector* datatype. You may be more familiar with 3D libraries that use separate *vector* and *quaternion* data types.

## Geometric3

EIGHT gives the name `Geometric3` to the multivector class for 3D geometry in Euclidean space. It should be noted that, for performance reasons, the Geometric3 class creates mutable instances. However, Geometric3 posseses two APIs. When used through the *dunder* (double underscore) methods, the Geometric3 instances are not mutated and behave as immutable types.

For example:

```typescript
/**
 *  B = e1 ^ e2 
 */
const B = e1.__wedge__(e2);
```  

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