# JavaScript

This document is written to help developers use the JavaScript functions powering the CPyth online IDE.  The code is split up into objects that control different aspects of CPyth.  some of these would have there own pages.  The rest is documented here.

# Onload
* Runs once at on page load, creates the `main` object and then initializes the IDE.

# Main
* Creates the instances of the `ui`, `console` and `interpreter` objects
* Contains the main objects.

# Init
* All of the initialization functions.
* Adds all event listeners.
* Creates the codemirror instance.
* Runs the intro animations.
* Starts the main loop.
* Adds the Welcome message to the console.
* Redirects the page if the url does not contain a `?` due to console input box form restrictions (redirect but this makes sure that you are already there so you do not loose work)