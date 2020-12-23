Under Construction as of Dec 23, 2020. Expected completion: Jan 1, 2021

# Introduction

Let's say you have an idea for a dynamic and interactive application that you would like to embed in a web page or Learning Management System (LMS). You have the additional requirements that the application appearance should be made somewhat unique to the student by passing random variables from the LMS to the application. In addition, the students response must be communicated back to the LMS for assessment purposes. You may have some questions about how to do this. How do I go about embedding the application? How do I establish bi-directional communication between the LMS and the application? What are the known best practices and is there a recipe or checklist that I can follow?

Fortunately, the tasks to achieve this goal are quite simple, and are described on this page.

# Approach

Our approach will be to provide an overview of the solution. Then we will describe the parts that go into the final solution, in stages, and in the order in which you will probably want to tackle them. This approach will result in something that works at the end of each stage and demonstrates the full end-to-end solution with the simplest possible use case. We'll also cover what is going on behind the scenes for those that want achieve mastery and more confidence in improvising new solutions and debugging problems.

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
    <iframe id='my-app' width="400" height="400" src="https://stemcviewer.com/gists/YOUR-GIST-ID-HERE" frameborder="0"></iframe>
```

### Customization and Explanation of the `iframe` HTML tag.
1. We're creating an HTMLIFrameElement by using the `<iframe>` opening tag. Make sure that you close the tag with `</iframe>`.
2. We'll set a unique identifier (on the web page) for this element by using the `id` attribute. We will need this later to refer to the HTMLIFrameElement instance.
3. Set the `width` and `height` appropriate to your application.
4. Set the `src` attribute to use the STEMCviewer to load your application. This is the almost the same as the STEMCstudio URL, but with the change of the word 'studio' to 'viewer'.
5. Setting the `frameborder` application hides the standard border that is applied to the frame by default.

After you have performed these steps, your application should be running in your Web Page or LMS host page. 


## Sending a message from the application to the Web Page



## Receiving the message in the Web Page
## Sending a message from the Web Page to the application
## Receiving the message in the application

# Solution Details

## The Prepared Application

# Tips and Tricks
