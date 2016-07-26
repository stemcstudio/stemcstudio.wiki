# Operator Overloading

### How it Works

Operator Overloading is typically performed by running JavaScript code through a transformation step that injects special code in place of normal operators. 

Operator Overloading is not implemented in standard JavaScript. The reason for this is that JavaScript performance would suffer because JavaScript does not provide type information for the runtime system to optimize code.

Experiments by a number of implementers show the surprising result that such a bolt-on Operator Overloading implementation only affects overall performance by around 5%. This makes it very acceptable in an education or research environment.

STEMCstudio implements operator overloading in this way, but also makes it possible to turn Operator Overloading on or off using a project-level switch.

STEMCstudio recognizes a wide range of operators for overloading, and by using a standard approach makes it possible for users to implement their own mathematical objects with operator overloading. In addition, STEMCstudio adjusts the precedence of operators to conform with the notation standards of Geometric Algebra so that parenthesis may be dropped for clarity.

## Code transformation for Operator Overloading

In STEMCstudio, a special transformation step takes place after the TypeScript code has been transpiled to JavaScript. This step replaces operators by function calls that inspect their arguments for special dunder (double underscore) methods on objects.

Suppose that we have the following code:

```
a + b
```
If the appropriate argument is an object and if the method is present, then the method is called. The method may veto the call (effectively saying that it cannot perform the action) by returning `undefined` (or `void 0`).

## Binary Operators