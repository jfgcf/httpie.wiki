# Support for client side certificate/key password #946

## The issue
We can find the issue on this link https://github.com/httpie/httpie/issues/946.

The problem lies in the fact that when the connection depends on a user and password to be made, HTTPie displays a prompt for the user to enter the password (there is an option to enter the user in advance) to proceed with the connection.

However, to use HTTPie in scripting environments (to use this tool in an automated way), it is necessary to be able to enter the user and password in advance, thus avoiding the intervention of a user during execution.

The issue does not make it clear which password file types should be supported (and questions about this were not answered by the project team), so we adopted the strategy of providing in this first development the possibility to inform the user and password in a JSON plain text file.

## Requirements

Allow the User and Password definition process to be parameterized (informed automatically at runtime) to facilitate the execution of the program by automated processes.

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

## Fix Source Code

The following method is the one used to return the output message in json format to the stream writer method that will write the message in the console.

```
code
```

This method will verify if the user intends to get the request and response, just the request or just the response, or even just the header or the body of the response. Also, it will return parts of the json depending on what the user wants.

## Submit the Fix
The implementation was submitted as a pull request to the HTTPie project on GitHub. The pull request can be found at https://github.com/httpie/httpie/pull/1064.