## What I Learned from This Project - Scrimba's Project

In this project, I built a simple Lead Tracker App using JavaScript, localStorage, and Chrome Tabs API.

Here are the main concepts I practiced and learned:

Arrays and Local Storage

Used an array (myLeads) to store user input and URLs.

Learned how to use JSON.stringify() to save arrays in localStorage and JSON.parse() to retrieve them.

DOM Manipulation

Grabbed HTML elements with getElementById.

Updated the DOM dynamically with innerHTML.

Rendered array data into clickable links using template strings.

Event Listeners

click → add new leads from an input field.

dblclick → clear all leads from both the DOM and localStorage.

click on a tab button → capture the current Chrome tab URL.

Functions

Created a render() function to display the list of leads.

Used loops to generate multiple list items dynamically.

Chrome Tabs API

Practiced capturing the active tab’s URL (tabs[0].url) and saving it into the leads array.

✅ This project helped me connect JavaScript basics (arrays, loops, functions, events) with practical web features like localStorage and the Chrome Extensions API.


## How to Load and Use

Load the extension into Chrome (unpacked)

Open Chrome and go to chrome://extensions/.

Toggle Developer mode (top-right).

Click Load unpacked.

Select your project folder (lead-tracker/).

The extension should appear in the list and its icon will show in the toolbar.

 Test the extension

Click the extension icon to open the popup.

Enter a URL in the input and click Save — it should appear in the list.

Click Save Tab while on any tab — the current tab URL should be saved.

Double-click Delete All to clear saved leads.

Links in the list open in a new tab (target="_blank").
