# Animated SVG Isometric Workflow

![AI workflow screenshot](ai%20workflow%20screenshot.png)

I'm a big fan of Matt Maher (https://www.youtube.com/@MetalSole).

In several of his videos he uses a style of diagram called an isometric diagram - he adds animation to show progress through a workflow.

I didnt know they were called isometric diagrams, I just knew they were diagrams that looked like they were viewed from above, but at an angle.

I've been thinking about a better way to show currently running agent workflows visually instead of scrolling text.

So I asked Claude, 
"Lately I have seen diagrams that show the layout of a floor from above and an angle with people and objects relating to each other - what would it take to do something like this"

It told me these were isometric diagrams and asked what I wanted to do with it.

I responded "Here's what I'm thinking - to show an AI workflow - with items handed off to other office sections - kind of a visualizer"

It gave me a single html file [AI Workflow Office](AI%20Workflow%20Office.html) that uses SVG to draw the diagram, and even animates a document image through the workflow.

The code is easily modifiable to add new steps and paths to the workflow.

I hope to create a Github Copilot Canvas that incorporates something like this.