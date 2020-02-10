
This page will contain a list of guides on how to add/edit the content in the EnkiApp.


## Table of Contents
- [How to add a new link](#Adding-a-link)

# Adding a link

There are 2 ways you can add a link to an insight. 

### Finding the insight via Github

First, go to our [curriculum](https://github.com/enkidevs/curriculum) page.

To select the insight you want to add a link to, either navigate by clicking the appropriate folder (highlighted in green) or by clicking the "Find file" button.

![curriculum-page](https://img.enkipro.com/a6b9d7ce3dceeef609d79cd8bcd7ae7a.png)

After selecting an insight, press the pencil-shaped button at the top right of the insight to open the editor.

![edit-this-file](https://img.enkipro.com/e3fdae9aeaba80c847afbc69198fc1ff.gif)

### Finding the insight through the EnkiApp

Open the EnkiApp, press the middle `SKILL MAP` button, select the `Topic`, then select the `Course`, next select the `Workout`, then choose the `Insight`, scroll to the bottom and press the pencil-shaped button. 

This will open the insight page in your default browser ready to be edited.

![edit-insight-enkiapp](https://img.enkipro.com/5ee377adbe75eb5b1fac3004870f4280.gif)

Now, depending on the insight, some might already have a `links` section, while others don't.

The `links` section looks like this:
```
links:
  - '[short-name](full-url){resource-type}'
```
[Resource-types](https://github.com/enkidevs/curriculum/wiki/Insight-Documentation#links)

If an insight doesn't have a `links` section, you can create one like the one above.

The `links` section is always located in the top part of the insight between the first and 2nd  `---`. ([Metadata](https://github.com/enkidevs/curriculum/wiki/Insight-Documentation#yaml-based-metadata))

![links-section](https://img.enkipro.com/3d6e1b508e0270682bd5604dabb53ca6.png)

**Note:** Even though the `links` section is located above the `## Content` section, the links are shown under the `Learn more` section at the end of every insight.

Same insight from above, in the EnkiApp:

![End-of-insight](https://img.enkipro.com/c8d565d997153286be34a92aaf55e8a0.jpeg)

To add a new link, put your mouse at the end of a link, hit enter, and add:
```yaml
 - '[](){}'
```

Example link:
```yaml
  - '[stackoverflow.com](https://stackoverflow.com/questions/11227809/why-is-processing-a-sorted-array-faster-than-processing-an-unsorted-array){website}'
```

After you add a new link, scroll down to the bottom of the page, add a commit message (ex. Add new link), additional description for the change and select "Commit changes`.

Example commit message:
![commit-message](https://img.enkipro.com/c0dcaaa06c76f9275026a7d0bc5f5d04.png)

After selecting "Commit changes", you will be transferred to a new window:

![pr](https://img.enkipro.com/ebba8b38c2311d2b4783f22294b79eda.png)

The green highlighted area is the name of the PR and should be simple, whereas the area underneath is for any additional information regarding the changes you've made.

After you are done, press the "Create pull request" button to propose the new changes.

**Note:** You can always edit the PR in case you made a mistake or want to add/remove something.

To edit the pr, go to our [curriculum](https://github.com/enkidevs/curriculum) page and select "pull requests".

Since we just created our PR, it will be at the top of the list:

![find-pr](https://img.enkipro.com/4f60fd6c8472edc5408225535d82470a.png)