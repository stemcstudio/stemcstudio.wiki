# Overview

STEMCstudio supports version 1.3 of the Learning Tools Interoperability (LTI) standard (IMS Global) for the following services:

* Dynamic Registration,
* Deep Linking,
* Assignments and Grades, and
* Names and Role.

**Dynamic Registration** is an automated process for establishing secure communication parameters for the tool (STEMCstudio in this case) and the platform (e.g. Moodle, Canvas, Blackboard, Sakai). Once registration is complete, the tool can be launched securely using the identity of the user logged into the LMS.

**Deep Linking** allows Activities and Resources defined in the tool to be linked to the LMS with minimal manual configuration. The user interface of the tool itself is used to configure the link. In the case of STEMCstudio, this means selecting the project (Gist) and setting the parameters that determine how the workspace appears.

# Application Programming Interface

STEMCstudio provides an Application Programming Interface (API) that allows you to access the following LTI services:

* Assignments and Grades Service, and
* Names and Roles Service.

Interaction with these services from your STEMCstudio application happens through the 'stemcstudio-tunnel' package. This package provides abstractions that represent the Gradebook, the User, and the Cohort defined by the users' registration in a course. For example, following the selection of `stemcstudio-tunnel` as a dependency, the following import makes these services available as objects:

## Importing the stemcstudio-tunnel package

```typescript
import { gradebook, cohort, user } from 'stemcstudio-tunnel'
```

## Return the Gradebook Items (for the current resource link).

```typescript
async function getItems() {
    try {
        const response = await gradebook.getItems()
    } catch (e) {
        console.warn(`${e}`)
    }
}
```

## Create a Gradebook Item (for the current resource link).

```typescript
async function createItem() {
    const itemdef: Omit<Item, 'id'> = {
        scoreMaximum: 100,
        label: 'My New Item'
    }
    try {
        const item = await gradebook.createItem(itemdef)
    } catch (e) {
        console.warn(`${e}`)
    }
}
```
## ## Submit a Score (for a particular Gradebook Item)

```typescript
async function submitScore() {
    try {
        const comment = await user.prompt({ title: 'Submit Score', message: 'Please add a comment.', text: 'This is outstanding work!', label: 'comment', hint: "" })
        if (gradebookItems.length > 0) {
            const score: Score = {
                scoreGiven: Math.random(),
                scoreMaximum: 1,
                activityProgress: 'Completed',
                gradingProgress: 'FullyGraded',
                comment
            }
            try {
                await gradebook.submitScore(gradebookItems[0].id, score)
            } catch (e) {
                console.warn(`${e}`)
            }
        }
    } catch (e) {
        console.warn(e)
    }
}
```

## Return the Results for a specified Gradebook Item.

```typescript
async function getResults() {
    if (gradebookItems.length > 0) {
        const results = await gradebook.getResults(gradebookItems[0].id)
    }
}
```
# Return the Members of the Cohort.

```typescript
async function getMembers() {
    try {
        const response = await cohort.getMembers()
        for (const member of response.members) {
            console.log(`${member.name} ${JSON.stringify(member.roles)}`)
        }
    } catch (e) {
        console.warn(`${e}`)
    }
}
```
# Example Program Startup.

```typescript
import { gradebook, Item, cohort, Score, user } from 'stemcstudio-tunnel'

const gradebookItems: Item[] = []

async function ready() {
    // This is the recommended prolog for an app using the Gradebook...
    // Ensure that the appropriate Gradebook Items are defined at startup.
    gradebookItems.length = 0
    const items = await gradebook.getItems()
    if (items.length === 0) {
        const item = await gradebook.createItem({ scoreMaximum: 5, label: 'Coding' })
        gradebookItems.push(item)
    } else {
        for (const item of items) {
            gradebookItems.push(item)
        }
    }
}

DomReady.ready(ready)
```

API Documentation

https://geometryzen.github.io/stemcstudio-tunnel

To register STEMCstudio with an LTI 1.3 compliant LMS, the tool URL is "https://stemcstudio.com/tool". For example, in Moodle, STEMCstudio is added to the LMS using the "Add LTI Advantage" button in the Manage tools section. The only manual step is to show the tool in the activity chooser and as a preconfigured tool.

Once the STEMCstudio tool is registered (and activated), you may create Activities and Resource Links using the Deep Linking capability.

## How to (dynamically) register STEMCstudio with Moodle

* Login as administrator.
* Select "Site administartion"
* Under the _Plugins_ tab, select Activity modules > External tool > Manage tools
* In the _Add tool_ group, enter `https://stemcstudio.com/tool`.
* Click the _Add LTI Advantage_ button.

A card for the tool will display with the STEMCstudio name and icon.

* Click the cogwheel on the card to edit it.
* From the _Tool configuration usage_, select _Show in activity chooser and as a preconfigured tool_.
* Save changes

The card will be displayed again.

* Click the _Activate_ button.

## How to add an Activity or Resource from STEMCstudio in a course in Moodle.

* Pick a course.
* Ensure editing is turned on.
* Under the desired section, click the _Add an activity or resource_ link.
* Click the STEMCstudio icon.
* Under the _General_ section of the resource, click the _Select content_ button.
* Pick a project from one of those shown using the _Link_ button. If your desired project is not visible, you may Sign in to GitHub and download it to Local Storage. Return to the Home Page to select the project by pressing the _Link_ button.

You will be presented with a page that allows you to configure the appearance of the resource, and preview the results. It is best to think of the configuration in terms of selecting one of four modes followed by fine tuning.

| Mode                   | Graded | Coding |
| :---                   | :---   | :---   |
| Exploration            |  Off   |  Off   |
| Project Based Learning |  Off   |  On    |
| Quiz                   |  On    |  Off   |
| Graded Coding Exercise |  On    |  On    |

A video is planned to demonstrate the process for some common Learning Systems.