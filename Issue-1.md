# Feature request: output full HTTP request and response in a JSON structure #1007

## The issue
Identify the issue, using the issue system of the project (GitHub, Bitbucket, Track, etc.), study it, and describe it very shortly, compiling the most relevant information you found about it.

We can find the issue on this link: https://github.com/httpie/httpie/issues/1007.

Issue 1007 intends for a new feature to be developed. It refers to the way that the HTTP Request and Response are presented after the request is executed through the command line. Currently, the HTTP Request and Response are presented as follows:
* request headers
* request body

* response headers
* response body

With the new feature the user will have the possibility to present that information in a JSON as follows:

{"Request":{
***"headers":{request headers},
***  "body": {request body}
***   },
***"Response":{
***  "headers":{response headers},
***  "body": {response body}

***  }

***

}


## Requeriments
If applicable, describe the application's requirements (web, mobile, desktop) underlying the issue in its context. You can describe it in the form of feature descriptions, user stories, use cases, and if applicable, add screenshots.

As a user, I want to capture the full HTTP request and response in a JSON structure so I can extract the various parts programmatically without parsing the plaintext output.

## Source code files
List the names of the files and code fragments, directly and indirectly, involved with the issue.


## Design of the fix
Do a straightforward UML diagram that helps in illustrating how you plan to fix the issue. You may use one or all UML diagrams (classes, sequence, states, etc.)
