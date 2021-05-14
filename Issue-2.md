# Support for client side certificate/key password #946

## The issue
We can find the issue on this link https://github.com/httpie/httpie/issues/946.

It asks if httpie could be able to support certificate/password options as it's current available option (std input to get the password) is not ideal in scripting.

## Requirements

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
As a first implementation, the file containing the user and password data is in plain text (JSON). Future implementations may use encrypted files for extra security.

In the image below we see an example of the change influencing the GET method, where besides the original flow (where the user manually enters the User ID and Password) we have a flow where the authentication data is read from a JSON file and the user does not need to manually fill in the authentication data.

![Image](https://github.com/jfgcf/httpie/blob/master/httpie/imgs/Auth%20Httpie.png)