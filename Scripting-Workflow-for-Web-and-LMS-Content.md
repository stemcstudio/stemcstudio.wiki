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

The next step is to add a file to your project that simulates the `JSXQuestion` that is provided by the Moodle formulas plugin. Create a new file in your project, `jsxmoodle.ts` and copy in the following contents:

```typescript
/**
 * MIT License
 * Copyright (c) 2020 JSXGraph
 *
 * Permission is hereby granted, free of charge, to any person obtaining a copy
 * of this software and associated documentation files (the "Software"), to deal
 * in the Software without restriction, including without limitation the rights
 * to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
 * copies of the Software, and to permit persons to whom the Software is
 * furnished to do so, subject to the following conditions:
 *
 * The above copyright notice and this permission notice shall be included in all
 * copies or substantial portions of the Software.
 *
 * THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
 * IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
 * FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
 * AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
 * LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
 * OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
 * SOFTWARE.
 */

/**
 * The element identifier when there is only one board.
 */
export const BOARDID = 'board'
export const BOARDID0 = 'board-0'
export const BOARDID1 = 'board-1'
export const BOARDID2 = 'board-2'

/**
 * https://github.com/jsxgraph/moodleformulas_jsxgraph
 */
export class JSXQuestion {
    /**
     * ID of the board.
     */
    private BOARDID: string
    private board: JXG.Board
    /**
     * Indicator if the question has been solved.
     */
    public isSolved: boolean
    private inputs: NodeListOf<HTMLInputElement>
    /**
     * @param boardId ID of the HTML element containing the JSXGraph board. Has to be set with local const BOARDID.
     * @param jsxGraphCode JavaScript function containing the construction code.
     * @param allowInputEntry Should the original inputs from formulas be displayed and linked to the construction?
     * @param decimalPrecision Number of digits to round to.
     */
    constructor(boardId: string, private readonly jsxGraphCode: (question: JSXQuestion) => void, allowInputEntry = false, private readonly decimalPrecision = 2) {
        this.BOARDID = boardId
        // Get the first ancestor of the board having class ".formulaspart" (should be a div).
        // ATTENTION!!! The class used here depends on formulas and can make the extension useless when updating formulas!
        const board = document.getElementById(this.BOARDID)
        if (board instanceof HTMLElement) {
            const topEl = board.closest('.formulaspart')
            if (topEl) {
                this.inputs = topEl.querySelectorAll('input')
                if (allowInputEntry) {
                    this.inputs.forEach((el) => {
                        el.addEventListener('input', () => {
                            this.update()
                        })
                    })
                    this.inputs.forEach((el) => {
                        el.addEventListener('change', () => {
                            this.update()
                        })
                    })
                } else {
                    this.inputs.forEach(function(el) {
                        el.style.display = 'none'
                    })
                }
            } else {
                console.warn('Could not get closest element to CSS class "formulaspart".')
            }

            if (this.inputs && this.inputs[0]) {
                this.isSolved = this.inputs[0].readOnly
            }

            jsxGraphCode(this)
        } else {
            console.warn(`document.getElementById('${this.BOARDID}') did not return an HTMLElement.`)
        }
    }
    /**
     * Initializes the board, saves it in the attributes of JSXQuestion and returns the board.
     * @param attributes Attributes for function JXG.JSXGraph.initBoard(...).
     * @param attributesIfBoxIsGiven Guarantees backward compatibility with the function JXG.JSXGraph.initBoard(...).
     */
    initBoard(attributes: JXG.BoardAttributes | string = {}, attributesIfBoxIsGiven: JXG.BoardAttributes = {}): JXG.Board {
        if (typeof attributes === 'string' || attributes instanceof String) {
            attributes = attributesIfBoxIsGiven
        }
        const board = JXG.JSXGraph.initBoard(this.BOARDID, attributes)
        this.board = board
        return board
    }
    /**
     * Links the board to the inputs.
     * If a change has been made in the board, the input with the number inputNumber is assigned the value that the function valueFunction returns.
     * @param inputNumber
     * @param valueFunction
     */
    bindInput(inputNumber: number, valueFunction: () => number): void {
        this.board.on('update', () => {
            this.set(inputNumber, valueFunction())
        })
        this.board.update()
    }
    /**
     * Fill input element of index inputNumber of the formulas question with value.
     *
     * @param inputNumber Index of the input element, starting at 0.
     * @param value  Number to be set.
     */
    set(inputNumber: number, value: number) {
        if (!this.isSolved && this.inputs && this.inputs[inputNumber]) {
            const roundedValue = Math.round(value * Math.pow(10, this.decimalPrecision)) / Math.pow(10, this.decimalPrecision)
            this.inputs[inputNumber].value = roundedValue.toString()
        }
    }
    /**
     * Set values for all formulas input fields
     *
     * @param values Array containing the numbers to be set.
     */
    setAllValues(values: number[]) {
        const len = values.length
        for (let inputNumber = 0; inputNumber < len; inputNumber++) {
            this.set(inputNumber, values[inputNumber])
        }
    }
    /**
     * Get the content of input element of index inputNumber of the formulas question.
     *
     * @param inputNumber Index of the input form, starting at 0.
     * @param defaultValue Number that is returned if the value of the input could not be read or is not a number.
     *
     * @returns Entry of the formulas input field.
     */
    get(inputNumber: number, defaultValue = 0): number {
        if (this.inputs && this.inputs[inputNumber]) {
            const n = parseFloat(this.inputs[inputNumber].value)
            if (!isNaN(n)) {
                return Math.round(n * Math.pow(10, this.decimalPrecision)) / Math.pow(10, this.decimalPrecision)
            }
        }
        return defaultValue
    }
    /**
     * Fetch all values from the formulas input fields.
     *
     * @param defaultValues The values used if the fields are empty.
     *
     * @returns Array containing the entries of all associated formulas input fields.
     */
    getAllValues(defaultValues: number | number[]): number[] {
        if (!this.inputs) {
            throw new Error("Inputs must be defined.")
        }

        const len = this.inputs.length

        if (defaultValues === undefined || defaultValues === null) {
            defaultValues = 0
        }

        let defaultValue=0
        if (Array.isArray(defaultValues)) {
            if (defaultValues.length !== len) {
                throw new Error('Length of defaultValues must be equal to this.inputs.')
            }
        } else {
            if (isNaN(defaultValues)) {
                throw new Error('defaultValues must be a number.')
            } else {
                defaultValue = defaultValues
            }
        }

        const values: number[] = []
        for (let inputNumber = 0; inputNumber < len; inputNumber++) {
            values.push(this.get(inputNumber, defaultValue || defaultValues[inputNumber]))
        }
        return values
    }
    /**
     * Reload the construction.
     */
    reload(): void {
        this.jsxGraphCode(this)
    }
    /**
     * Reload the construction.
     */
    update(): void {
        this.jsxGraphCode(this)
    }
}
```

The file above is functionally equivalent to the JSXQuestion class that is provided by the plugin.

We are now ready to introduce the central file in the project, `index.ts`.

```typescript
import { BOARDID, JSXQuestion } from './jsxmoodle'
import { _t_ } from './variables'

const t = _t_

// JavaScript code to create the construction.
const jsxCode = function(question: JSXQuestion) {

    // Import the initial values from formulas inputs
    const [t1, t2 /* As many values as you have input fields */] = question.getAllValues(t)

    // Initialize the construction
    const board = question.initBoard({
        axis: true,
        boundingbox: [-5, 5, 5, -5],
        showCopyright: true,
        showNavigation: true
    })

    // Your code here that creates geometric elements and adds them to the board.
    // It will use the variables t1, t2, ...

    board.update()

    // Whenever the construction is altered the values of the points are sent to formulas.
    question.bindInput(0, () => { return /* some number */ })
    question.bindInput(1, () => { return /* some number */ })
}

// Execute the JavaScript code.
new JSXQuestion(BOARDID, jsxCode, true)
```
 
If you inspect the `JSXQuestion` implementation you will see that the `jsxCode` function is simply the handler for an event-driven loop. When the inputs change, the function is called and the `JXG.Board` and its contents are re-constructed. You may wish to optimize your question by building the board and contents the first time the `jsxCode` is called, and thereafter only make updates.

From the inputs you will also see that we are importing a module called `./variables`. Here is what that file looks like:

```typescript
// Global (random and not random) variables defined in Formulas question
export const _t_ = 4
export const _x_ = 1 // {1, 2, 3} 
```

We have now provided examples for all the major files. So how does it work?

If you select the `index.ts` file in the File Explorer, and then select the "Show Generated Code" menu item from the "Workspace Settings" menu, you will see something like the following:

```javascript
// ----------------------------------------------------------------------------
// BEGIN GENERATED CONTENT
// STEMCstudio - Educational Live TypeScript Coding in a GitHub Gist
//               https://stemcstudio.com/gists/fbdec284a836668a825da5ce661e1058
// description:  JSXGraph Moodle Question Formulas (Beginner)
// keywords:     JSXGraph, Moodle, Formulas
// generated:    2020-12-25T01:33:27.927Z
// source:       index.ts
// match:        ["_","_"]  e.g. _identifier_
// escape:       ["{","}"]  e.g. {identifier}
// owner:        stemcstudio
// gist:         https://gist.github.com/stemcstudio/fbdec284a836668a825da5ce661e1058
// created:      2020-11-25T20:31:44Z
// updated:      2020-11-26T00:11:00Z
// ----------------------------------------------------------------------------
const t = ({t});
// JavaScript code to create the construction.
const jsxCode = function (question) {
    // Import the initial y-coordinates of the four points from formulas
    const [t1, t2, t3, t4] = question.getAllValues(t);
    // Initialize the construction
    const board = question.initBoard({
        axis: true,
        boundingbox: [-5, 5, 5, -5],
        showCopyright: true,
        showNavigation: true
    });

    // Your custom code here...

    board.update();
    // Whenever the construction is altered the values of the points are sent to formulas.
    question.bindInput(0, () => { return /* some number here */; });
    question.bindInput(1, () => { return /* some number here */; });
};
// Execute the JavaScript code.
new JSXQuestion(BOARDID, jsxCode, true);
// ----------------------------------------------------------------------------
// END GENERATED CONTENT
// ----------------------------------------------------------------------------
```

This code may be copied, without modification, into the content of the `<jsxgraph>` tag for your Moodle formulas question. `Ctrl-A` selects the entire file and `Ctrl-C` copies the contents to the clipboard.

Notice several differences between the generated code and the source code:

1. The generated code is JavaScript. All of the type annotations in the original TypeScript source code have been removed by the transpile process.
2. The `import` statement for the module `./jsxmoodle` has been removed. The `BOARDID` and `JSXQuestion` will be global variables provided by the JSXGraph formulas plugin.
3. The `import` statement for the module `./variables` has been removed, and the variables with the leading and trailing underscore pattern have been escaped using curly braces and parentheses. The escaped variables will be instantiated by the Moodle formulas plugin. The parenthesis have been added to prevent subtraction of negative variable values being interpreted as the decrement operator.
4. A leading and trailing comment has been provided to both delimit your code and also to enable your future self to know the original STEMCstudio project that was used to develop the question.

Finally, if you "Show Generated Code" for the `variables.ts` file you will see:

```text
// Global (random and not random) variables defined in Formulas question
t = 4;
x = {1, 2, 3};
```

This code is suitable to be copied into the random and global variables sections of the formulas question.

For a complete working example, see the "JSXGraph Moodle Formulas" example.