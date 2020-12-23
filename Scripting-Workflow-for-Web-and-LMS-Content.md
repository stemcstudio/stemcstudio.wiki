Under Construction as of Dec 23, 2020. Expected completion: Jan 1, 2021

# Introduction

Many Learning Management System (LMS) plugins are designed so that you write scripting code directly into the hosting web page. While STEMCstudio has been designed to support ES6 modules (import and export statements across multiple files and libraries), it can be used to author code that is intended to be run in a `<script>` tag, as long as the author is aware of the constraints that must be applied to make the system work. Moreover, STEMCstudio has features that can dramatically simplify this workflow, and reduce errors that could be caused by manual transcription. 

A more general approach is the so-called "Embedding Workflow", also described in this Wiki.

In this page, we will look at the example of authoring a question that runs in the JSXGraph formulas plugin in Moodle. The considerations should apply to other plugins. We first provide an overview of the solution and then look at details and considerations.

# Solution Overview

The essential idea is that we simulate the hosting web page or LMS in STEMCstudio, developing with all the benefits of TypeScript. The bulk of our code must exist in a single file because modules will not be available in the hosting environment. For example, if our application HTML file that simulates the LMS is `index.html`, the important source file is going to be `index.ts`. However, we cannot simply copy the contents of that file into the host page <script> tag; in addition to containing TypeScript annotations the source code may contain import and export statements, variables that require substitution, and characters that require HTML escaping. STEMCstudio has a special, configurable feature that allows the TypeScript code, transpiled to JavaScript, to be massaged into a form suitable for use in a script. Under the "Workspace Settings" menu on the main navigation bar is a toggle for "Show Generated Code" / "Show Source Code". This generated code contains the additional tweaks that make it suitable to be copied verbatim into the JSXGraph `<jsxgraph>` tag.    

# Source Code

 