## Overview

The data that is sent to the WebGL graphics pipeline must be processed by a compatible `WebGLProgram`. In the davinci-eight library, the data will often be encapsulated in a `Geometry` object and the program in a `Material` object. Because these two concepts must be compatible, or matched pairs, it makes sense to put them together in a container. In davinci-eight, this container for `Geometry` and `Material` is called a `Mesh`.

## Mesh

A `Mesh` knows how to coordinate the WebGL API calls required to render its `Geometry` data through the `Material` which represents the customizable parts of the WebGL pipeline. A `Mesh` also adds basic properties for position and attitude and sets standard `uniform` parameters on the `WebGLProgram`.

A `Mesh` may be constructed as a concrete instance or it may be used as a base class.

## RigidBody

A `RigidBody` extends the `Mesh` by providing placeholders for kinematic variables such as momentum and properties such as mass and charge.

A `RigidBody` may be constructed as a concrete instance or it may be used as a base class.
