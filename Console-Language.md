# Console Language

## Introduction
This language is the main one used to interact wit the IDE.  it is the most low level language as it interacts directly with all of the JavaScript user interface and console functions.  It can be used to make the interpreter display how you want it and make certain elements hide.  It is not necessarily classed as a programming language, it does not have any of the basic constructs in normal programming languages  (eg variables, loops) it is instead designed for simple interaction with the JavaScript functions powering it.

## Writing In Console
Console can only be run from the text box beneath the console output its self.  Every console command begins with a colon, `:`.  This is to distinguish it from other languages that might be run from the command box.  Each command is made up of one or more tokens, thy can be split up using either spaces ` ` or semi colons `;`.  

## Console Tokens
* `help`: Running this prints the current help to the console.  The help is currently not very good (needs improving).
* `spec`: Running this redirects you to the specification document.
* `code`: Running this redirects you to the root of this GitHub repository.
* `foot`: This is for all commands to do with the footer, it requires an argument to tell it what to do:
  * `hide`/`show`/`visibility`: These make the footer change its visibility.
  * `expand`/`collapse`: These make the footer expand to show the links or hide them.
* `menu`: This is for all commands related to the drop-down menus in the header, it needs an argument to tell it what to do:
  * `settings`: This opens the settings menu.
  * `about`: This opens the about menu.
  * `close`: This closes both menus.
* `debug`: This is the option for changing the debug modes (printing to the screen what is happening in the interpreter function currently). It requires an argument to tell it what to do:
  * `on`: This turns the debug options on.
  * `off`: This turns the debug options off.