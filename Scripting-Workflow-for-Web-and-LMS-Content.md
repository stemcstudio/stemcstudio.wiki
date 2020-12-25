Under Construction as of Dec 23, 2020. Expected completion: Jan 1, 2021

# Introduction

Many Learning Management System (LMS) plugins are designed so that you write scripting code directly into the hosting web page. Even though STEMCstudio has been designed to support ES6 modules (import and export statements across multiple files and libraries), it can be used to author code that is intended to be run in a `<script>` tag, as long as the author is aware of a few constraints. Despite this apparent limitation, STEMCstudio has features that can dramatically ease the process of developing dynamic web page and LMS content. 

By contrast, a more general approach is the so-called "Embedding Workflow" where an application runs inside an iframe. This will not be discussed here.

In this page, we will look at the particular example of authoring a question that runs in the JSXGraph formulas plugin in Moodle. The considerations should apply to other plugins. We first provide an overview of the solution and then look at details and considerations.

# Solution Overview

The essential idea is that we simulate the LMS in STEMCstudio. The bulk of our code must exist in a single file because modules will not be available in the hosting environment. For example, if our application HTML file that simulates the LMS is `index.html`, then the important source file is going to be `index.ts`. However, we cannot simply copy the contents of that file into the host page `<script>` tag, because  in addition to containing TypeScript annotations, the source code may contain import and export statements, variables that require substitution, and characters that require HTML escaping. STEMCstudio has a special, configurable feature that allows the TypeScript code, transpiled to JavaScript, to be modified into a form suitable for use in a script tag. You will find the command for viewing the transpiled and modified source code under the "Workspace Settings" menu on the main navigation bar, and the "Show Generated Code" / "Show Source Code" menu item. This generated code contains the additional modifications that make it suitable to be copied - verbatim - into the JSXGraph `<jsxgraph>` tag.    

# Source Code

We will be simulating the JSXGraph Moodle formulas plugin environment. Accordingly, our `index.html` will look similar to the following listing:

```html
<!DOCTYPE html>
<html lang='en'>

<head>
    <base href='/'>
    <link rel='stylesheet' href="style.css" />
</head>

<body>
    <div class='formulaspart'>
        <input type='text'><br/>
        <!-- add as many input fields as required to correspond to your question input fields -->
        <p></p>
        <div id='board' class='jxgbox' style='width:500px; height:500px'></div>
    </div>
</body>

</html>
```

 