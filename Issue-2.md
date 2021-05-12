# Support for client side certificate/key password #946

## The issue
Identify the issue, using the issue system of the project (GitHub, Bitbucket, Track, etc.), study it, and describe it very shortly, compiling the most relevant information you found about it.

We can find the issue on this link https://github.com/httpie/httpie/issues/946.

It asks if httpie could be able to support certificate/password options as it's current available option (std input to get the password) is not ideal in scripting.

## Requirements
If applicable, describe the application's requirements (web, mobile, desktop) underlying the issue in its context. You can describe it in the form of feature descriptions, user stories, use cases, and if applicable, add screenshots.

As a user, I want to be able to use certificate files to do authentication so that I don't have to manually input the password.

## Source code files
### Related to user and pass file

- README.rst

- extras/httpie-completion.bash

- extras/httpie-completion.fish
 
- httpie/__init__.py
 
- httpie/cli/definition.py
 
- httpie/cli/argparser.py

## Design of the fix
Do a straightforward UML diagram that helps in illustrating how you plan to fix the issue. You may use one or all UML diagrams (classes, sequence, states, etc.)
![Image](https://github.com/jfgcf/httpie/blob/master/httpie/imgs/Auth%20Httpie.png)