# Support for client side certificate/key password #946

## The issue

We can find the issue on this link https://github.com/httpie/httpie/issues/946.

It asks if httpie could be able to support certificate/password options as it's current available option (std input to get the password) is not ideal in scripting.

## Requeriments

As a user, I want to be able to use certificate files to do authentication so that I don't have to manually input the password.

## Design of the fix


## Source code files


### Related to user and pass file

- README.rst

- extras/httpie-completion.bash

- extras/httpie-completion.fish
 
- httpie/__init__.py
 
- httpie/cli/definition.py
 
- httpie/cli/argparser.py




issue. 
Identify the issue, using the issue system of the project (GitHub, Bitbucket, Track, etc.), study it, and describe it very shortly, compiling the most relevant information you found about it.

requirements. 
If applicable, describe the application's requirements (web, mobile, desktop) underlying the issue in its context. You can describe it in the form of feature descriptions, user stories, use cases, and if applicable, add screenshots.

source code files. 
List the names of the files and code fragments, directly and indirectly, involved with the issue.

design of the fix. 
Do a straightforward UML diagram that helps in illustrating how you plan to fix the issue. You may use one or all UML diagrams (classes, sequence, states, etc.)

fix source code. 
Describe the code you wrote to fix the issue, packaging as a patch-file.

submit the fix. 
Submit the fix to the project as a pull-request, or a patch, depending on how it is supposed to submit fixes in your project.