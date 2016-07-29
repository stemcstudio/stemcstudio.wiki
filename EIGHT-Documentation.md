## Overview

EIGHT is the name of a JavaScript library that is distributed with STEMCstudio that provides functionality for 3D graphics using WebGL. The name EIGHT derives from the use of Geometric Algebra in the library.

## How is EIGHT different from other 3D WebGL Graphics Libraries?

1. EIGHT was developed for use in an educational and research environment where the focus would be on exploring mathematics and geometry. In contrast most open source graphics libraries try to hide the complexities of the mathematics.
2. EIGHT does not try to produce visual effects that would be distracting or red-herrings in and educational or research setting. 
3. EIGHT uses Geometric Algebra for computations rather than traditional *vector algebra*, *quaternions*, and *Euler rotations*.
4. EIGHT exposes GLSL shader programming and data manipulation in a way that is manageable rather than trying to hide it. Using the WebGL pipeline has tremendous potential for education and research projects because it is close to the underlying geometric mathematics. 
5. EIGHT has a layered API because a design goal was to minimize the number of libraries needed for different educational purposes. EIGHT can be used to quickly create high-level Physics simulations. It can also be used to explore the Mathematics behind Geometry.

## Layered API
 
EIGHT provides a layered Application Programming Interface (API) for convenience and flexibility. The High-Level functionality is appropriate for simulating Physics. The Low-Level functionality is appropriate for geometric explorations and high performance computer graphics.

## API Documentation

As with other libraries, you will find a link to the library documentation in the `Settings` dialog on the STEMCstudio workspace page.
