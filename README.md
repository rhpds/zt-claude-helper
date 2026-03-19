# Claude Lab Assistant
This is the result of some work I did teaching Claude Code how to create a zerotouch lab. 

## How to use this? 
Well, this should be easy.  in my case I used vscodium with the official claude code for vscode plugin. You can authenticate to claude following the published docs on how to access claude as a red hatter.  Once you have the CLI setup, VSCodium more or less just works (tm)

Clone this repo and then open the top folder in vscodium.  Claude should read the CLAUDE.md by default, and you can ask it to do something.  For example

`make a lab that is deisgned to walk the user through some introductory level podman skills, and then have them deploy a web application in a pod.  Please include solve, and validation scripts for each step` 

Claude should churn for a bit, and then make a new top-level folder, based on the zt-rhe-tmm-template lab.  And then it will go to work creating the steps, the setup scripts, the validation and solve scripts, everything you need.  The result should be a runnable lab! 

Note that these labs will need review once created.  AI generated content is what it is, and should not be rubber-stamped.