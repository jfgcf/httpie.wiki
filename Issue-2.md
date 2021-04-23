# Support for client side certificate/key password!

## The issue

We can find the issue on this link https://github.com/httpie/httpie/issues/946.

It asks if httpie could be able to support certificate/password options as it's current available option (std input to get the password) is not ideal in scripting.

## Requeriments

As a user, I want to be able to use certificate files to do authentication so that I don't have to manually input the password.

## Design of the fix


## Source code files

### Related to user and pass file

- .vscode/settings.json

- README.rst

- extras/httpie-completion.bash

- extras/httpie-completion.fish
 
- httpie/__init__.py
 
- httpie/cli/definition.py
 
- httpie/cli/argparser.py