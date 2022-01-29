This Wiki will walk you through the process of creating your own version of Winter Mad Libs. The full video tutorial can be found here.

_**Table of Contents**_

[1. Project Setup & Structure](#project-setup)

[2. Creating the Mad Libs Form]()

[3. Create Form Submit and Story Generation Functionality]()

[4. Making This Tutorial Project Your Own]()


<h2 id="project-setup">Project Setup & Structure</h2>

**1.** This first thing we want to do is create the required files for our project and connect them. This project will only require vanilla HTML, CSS, and JavaScript, so we won't be adding in additional libraries or frameworks. In your desired directory, create the following files:

`MadLibs.html` for the structure

`MadLibs.css` for the styling

`MadLibs.js` for added functionality

**2.** Configure the HTML Document
After the files have been created, open `MadLibs.html`. Create a basic HTML5 page by creating or copying the HTML5 boiler plate code. 

**Hint**: If you're using Visual Studio code, you can type `html:5` to render the boiler plate code for you. Not using Visual Studio Code? You can copy the HTML5 boiler plate code [here](https://www.freecodecamp.org/news/basic-html5-template-boilerplate-code-example/).

After loading in the HTML5 boiler plate, update the `<title>` to reflect the name of the project (or whatever you see fit). Then, connect the other two files that will help us build Mad Libs (`MadLibs.css` and `MadLibs.js`). 

In order to connect `MadLibs.css`, add a `<link>` to the `<head>` in `MadLibs.html` where `rel="stylesheet"` and `href` is equal to the local address of the `MadLibs.css` file.

To connect the `MadLibs.js`, add a `<script>` to the bottom of the `<body>` where the `src` is equal to the local address of the `MadLibs.js` file.

**Hint**: I always like to create some simple logic in my CSS and JavaScript files when I link them to my HTML just to make sure they're connected properly. If you would like to do the same, try this:

In `MadLibs.css`, add a rule to make the `backgroud-color` of the `body` blue. Use: `body { background-color: blue; }`.

In `MadLibs.js`, add an alert statement with a simple message like Hello. Use `alert("Hello!");`.

Open your `MadLibs.html` file in your favorite browser and you should notice that the background color of the document is blue and there should be an alert with the message you entered. If you notice one of these two things didn't happen, you may need to review the location you provided to the `<link>` or the `<script>`. Just make sure to remove these statements after you've validated the connections.

⭐ **Checkpoint**

At this current point, the `MadLibs.html` should look something like this:
 
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="./madlibs.css">
    <title>Mad Libs</title>
</head>
<body>
    <!-- JS Script inclusion -->
    <script src="./madlibs.js"></script>
</body>
</html>
```