Under Construction as of Dec 23, 2020. Expected completion: Jan 1, 2021

# Introduction

Let's say you have an idea for a dynamic and interactive application that you would like to embed in a web page or Learning Management System (LMS). You have the additional requirements that the application appearance should be made somewhat unique to the student by passing random variables from the LMS to the application. In addition, the students response must be communicated back to the LMS for assessment purposes. You may have some questions about how to do this. How do I go about embedding the application? How do I establish bi-directional communication between the LMS and the application? What are the known best practices and is there a recipe or checklist that I can follow?

Fortunately, the tasks to achieve this goal are quite simple, and are described on this page.

# Approach

Our approach will be to provide an overview of the solution. Then we will describe the parts that go into the final solution, in stages, and in the order in which you will probably want to tackle them. This approach will result in something that works at the end of each stage and demonstrates the full end-to-end solution with the simplest possible use case. We'll also cover what is going on behind the scenes for those that want achieve mastery and more confidence in improvising new solutions and debugging problems. Finally, we'll provide some tips and tricks for using TypeScript's capabilities to ease message processing, and then suggest a streamlined workflow where you can develop the entire solution in an iterative fashion inside STEMCstudio using a simulation of your hosting web page or LMS. 

# Solution Overview

The application will run in an HTML `iframe` element. This means that it is well isolated from the host web page, and therefore more likely to run correctly and not break the host page. We will communicate with the embedded iframe by posting messages to its content window. In turn, the application can post messages to the window of the hosting page.

# Solution Parts

## Preparing the Minimal Application

Start with the application that you have developed in STEMCstudio. Make sure that your application runs by pressing the "Launch Program" button in the main toolbar. The previous step is essential because it ensures that your program exists in a running form. Now use the "Cloud Menu" to "Upload Project to GitHub".  

## Verifying the Prepared Application

You may verify that your application has been prepared correctly by changing the word 'studio' in the browser URL to 'viewer'. You should see your application running in the STEMCviewer. If it does not work, check that you prepared the application correctly as per the previous solution part.

## Embedding the application and using the STEMCviewer

We are now ready to create the HTML that will embed your application in your web page or LMS. The HTML incantation that you will need looks something like the following, and may be copied as a starting point:

```html
    <iframe id='my-frame' width="400" height="400" src="https://stemcviewer.com/gists/YOUR-GIST-ID-HERE" frameborder="0"></iframe>
```

### Customization and Explanation of the `iframe` HTML tag.
1. We're creating an HTMLIFrameElement by using the `<iframe>` opening tag. Make sure that you close the tag with `</iframe>`.
2. We'll set a unique identifier (on the web page) for this element by using the `id` attribute. We will need this later to refer to the HTMLIFrameElement instance.
3. Set the `width` and `height` appropriate to your application.
4. Set the `src` attribute to use the STEMCviewer to load your application. This is the almost the same as the STEMCstudio URL, but with the change of the word 'studio' to 'viewer'.
5. Setting the `frameborder` application hides the standard border that is applied to the frame by default.

After you have performed these steps, your application should be running in your Web Page or LMS host page. 


## Sending a message from the application to the Web Page

We choose to first send a message from your application to the hosting web page because bi-directional communication cannot happen until your application is completely loaded and therefore ready to receive messages. To simplify the application end of sending and receiving messages, a small library has been created - `stemcstudio-tunnel`. Using the "Project Settings" button, make sure that the `stemcstudio-tunnel` library is selected (choose the highest version number available).

Now open up a TypeScript file in your application where you would like to perform communication and add the following import statement:

```typescript
import { tunnel } from 'stemcstudio-tunnel'
```

You may now send a message to the hosting page to signify that your application is ready to communicate. The exact content of the message that you send is up to you, but the following example is a reasonable starting point:

```typescript
tunnel.postMessage({ type: 'ready' })
```  

Run your application so that the executable form has been prepared and upload it to GitHub to patch the existing Gist.
We will test this ready message in the following step.

## Receiving the message in the Web Page

Now add the following `<script>` tag after your <iframe> tag and give it the content shown.

```html
<iframe id='my-frame' ...></iframe>
<script id='my-script'>
window.addEventListener('message', function (event) {
    console.log(`Host receiving ${JSON.stringify(event.data)}`)
    if (event.data.type === 'ready') {
       // We can now send messages to the application.
    }
});
</script>
```

If you run your hosting web page now, you should see a message in the browser console:

```text
Host receiving {"type":"ready","frame":"..."}
```
Aside from the `frame` property, this is precisely the message that you sent from your application. 

## Sending a message from the Web Page to the application

Sending a message to the application requires that we first access the HTMLIFrameElement instance, get its content window, and then post a message to that content window. Modify the JavaScript in the host page `<script>` tag that you just added to perform these tasks:

```html
<iframe id='my-frame' ...></iframe>
<script id='my-script'>
const frame = document.getElementById('my-frame') // corresponds to id on iframe tag.
const app = frame.contentWindow
window.addEventListener('message', function (event) {
    console.log(`Host receiving ${JSON.stringify(event.data)}`)
    if (event.data.type === 'ready') {
       // We can now send messages to the application.
       app.postMessage({type: 'someType'}, '*') // must supply '*' for the target.
    }
})
</script>
```

## Receiving the message in the application

To set up a listener for messages from the host page, we use the `stemcstudio-tunnel` library again and subscribe to the messages from the tunnel. Add the following code to your application TypeScript file:

```TypeScript
tunnel.subscribe(function(event) {
   console.log(`Program receiving ${JSON.stringify(event.data)}`)
})
```

Once again, run your program in STEMCstudio and then upload it to GitHub. If you now refresh the host web page containing your embedded application, you should see both messages being logged in each directions. Congratulations! You have set up bi-directional communication between your STEMCstudio application and the hosting web page.

# Solution Details

## The Executable (Prepared) Application

In one of the earliest steps, we suggested that you first Launch your application in STEMCstudio and then Upload it to GitHub. Why? What does this do?

Behind the scenes, STEMCstudio creates and executable version of your source code. For example, suppose that your application HTML file is called `index.html`. When you Launch your application, STEMCstudio adds a new file to the project, `generated.index.html`. You can see this file by checking the "Show Generated Programs" option in "Project Settings". It is this generated file that is loaded by the STEMCviewer; the STEMCviewer does not have to compile the source code into an executable program, and it does not have to support editing. This makes the loading of the running program much faster.

# Tips and Tricks

## Message Structure

When sending and receiving messages, it is desirable to have STEMCstudio assist the author with ensuring that the message structure is correct. One way to do this is to define the message structure using a TypeScript `interface`, and then use the type as a parameter in the `Tunnel.postMessage` and `Tunnel.subscribe` methods. You can then use type-guard functions when receiving messages to check their structure.

### Example of Sending a message from the application using a type-safe approach.

First we write an interface that describes the structure of the data.

```typescript
interface MouseData {
    type: 'mousedown'
    row: number
    column: number
}
```
Then we use the interface to constrain the postMessage method call, requiring us to supply the correct message structure.

```typescript
 tunnel.postMessage<MouseData>({ type: 'mousedown', row, column })
```

### Example of receiving a message from the host web page using a type-safe approach.

We could define the following interfaces and type-guard function for the data that we expect to receive in the application. In this example, the user is able to click buttons in the web page. A message is sent to the application indicating which button was clicked.

```typescript
 interface Typed {
    type: string
}

function isTyped(data: unknown): data is Typed {
    if (typeof data === 'object' && data !== null) {
        return typeof data['type'] === 'string'
    } else {
        return false
    }
}

interface Click extends Typed {
    type: 'click'
    id: 'start' | 'stop' | 'step' | 'clear' | 'reset'
}

function isClick(data: unknown): data is Click {
    if (isTyped(data)) {
        return data.type === 'click'
    } else {
        return false
    }
}
```
These could be used as follows:

```typescript
 tunnel.subscribe(function(event: MessageEvent<Typed>) {
        console.log(`Program receiving ${JSON.stringify(event.data)}`)
        if (isClick(event.data)) {
            switch (event.data.id) {
                case 'step': {
                    setRunning(false)
                    model.step()
                    break
                }
                case 'start': {
                    setRunning(true)
                    break
                }
                case 'stop': {
                    setRunning(false)
                    break
                }
                case 'clear': {
                    setRunning(false)
                    model.clear()
                    break
                }
                case 'reset': {
                    setRunning(false)
                    model.reset()
                    break
                }
                default: {
                    // Do nothing
                }
            }
        } else {
            console.warn(`Program receiving event.data=${JSON.stringify(event.data)} from event.origin=${event.origin}`)
        }
    })
```

# An Iterative Workflow entirely in STEMCstudio

Finally, you may set up a workflow within a single STEMCstudio project that allows you to develop the entire solution in an environment that simulates your web page, and only copy your iframe and script code at the end. To do this, add another HTML file to your STEMCstudio project e.g. `webpage.html`, and give it content that simulates your real host page. For example, the following code simulates the situation of an application embedded in a Moodle formulas question:

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <link rel="stylesheet" href="webpage.css">
</head>

<body>
    <input type='button' id='start' value='Start' />
    <input type='button' id='stop' value='Stop' />
    <input type='button' id='step' value='Step' />
    <input type='button' id='clear' value='Clear' />
    <input type='button' id='reset' value='Reset' />
    <iframe id='foobar' width="400" height="400" src="https://stemcviewer.com/gists/YOUR-GIST-HERE" frameborder="0"></iframe>
    <script id='my-script'>
        const btnStart = document.getElementById('start')
        const btnStop = document.getElementById('stop')
        const btnStep = document.getElementById('step')
        const btnClear = document.getElementById('clear')
        const btnReset = document.getElementById('reset')
        const frame = document.getElementById('foobar')
        const script = document.getElementById('my-script')
        const app = frame.contentWindow
        
        window.addEventListener('message', function (event) {
            console.log(`Moodle receiving ${JSON.stringify(event.data)}`)
            if (event.data.type === 'ready') {
                 app.postMessage({type: 'randomVar', name: 'a', value: 42}, '*')
                 app.postMessage({type: 'randomVar', name: 'b', value: Math.PI}, '*')
                 
                 // We have to wait until now to "safely" get the formulas div element.  
                 const formulas = script.nextElementSibling
                 const inputs = formulas.querySelectorAll('input')
                 inputs.forEach((input, key) => {
                     input.addEventListener('input', () => {
                        app.postMessage({type:'input', index: key, value: input.value}, '*')
                    })
                })
                inputs.forEach((input, key) => {
                    input.addEventListener('change', () => {
                        app.postMessage({type:'change', index: key, value: input.value}, '*')
                  })
               })
            }
        });
        
        btnStart.addEventListener('click', function(){
            app.postMessage({type: 'click', id:'start'}, '*');
        })
        
        btnStop.addEventListener('click', function(){
            app.postMessage({type: 'click', id:'stop'}, '*');
        })
        
        btnStep.addEventListener('click', function(){
            app.postMessage({type: 'click', id:'step'}, '*');
        })

        btnClear.addEventListener('click', function(){
            app.postMessage({type: 'click', id:'clear'}, '*');
        })

        btnReset.addEventListener('click', function(){
            app.postMessage({type: 'click', id:'reset'}, '*');
        })
    </script>
    <div class='formulaspart'>
        <label>Input 0:</label>
        <input id='' type='text'><br/>
        <label>Input 1:</label>
        <input type='text'><br/>
    </div>
</body>

</html>
```

