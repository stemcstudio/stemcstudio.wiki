# package.json

## General Purpose

It is common to see a `package.json` file in many projects. This file serves as a kind of manifest describing the project. In some projects it is an essential technical artifact because it contains information that is necessary for the project to be used correctly. The `package.json` file is normally used in conjunction with the Node Package Manager (NPM).

## Example
```
{
  "description": "Units of Measure",
  "dependencies": {
    "DomReady": "1.0.0",
    "davinci-units": "1.0.0"
  },
  "operatorOverloading": true,
  "name": "units-of measure scratchpad",
  "version": "0.1.0",
  "author": "David Geo Holmes",
  "keywords": [
    "S.I. Units",
    "UNITS",
    "Dimensions",
    "G1",
    "G2",
    "G3"
  ]
}
```

## Use in STEMCstudio

The `package.json` file is a convenient place to put much of the metadata about a STEMCstudio project in a standard way. In future, the file itself may become an important document for the sharing of packages developed in STEMCstudio. The primary purpose in STEMCstudio is to keep track of the project dependencies so that they are loaded at runtime (for example, from a CDN). The secondary purpose is to persist properties that govern how you application behaves (operator overloading being one example). The tertiary purpose is to store metadata describing the project that is useful for searching.

STEMCstudio has two dialogs that affect the contents of the `package.json` file. The `Labels and Tags` dialog affects properties that are instrumental in publishing and searching. The `Settings` dialog affects properties that determine how your project will run. It is recommended that you use the dialog in preference to manually editing the `package.json` file in order to avoid typos.

## Labels and Tags Dialog

This dialog is found on the workspace page and affects the **description**, **author**, and **keywords** properties in the `package.json` file. These properties are used in constructing the search index when your project is published.

## Settings Dialog

This dialog is found on the workspace page and affects the **name**, **dependencies**, and **operatorOverloading** properties.

## Typing and Semantics

The following example defines the data types of the most commonly used properties in the `package.json` file.

```
{
  /**
   * The package name should be lower-case-and-hyphen-separated
   */
  name: string,
  /**
   * The version should be a semantic version number: major.minor.patch
   */
  version: string,
  /**
   * A short description of the project, suitable as a title.
   */
  description?: string,
  /**
   * A mapping from package-name to semantic version. 
   */
  dependencies: {[name: string]: string},
  operatorOverloading?: boolean,
  author?: string,
  keywords?: string[]
}
```
