# Feature request: output full HTTP request and response in a JSON structure #1007

## The issue
We can find the issue on this link: https://github.com/httpie/httpie/issues/1007.

Issue 1007 intends for a new feature to be developed. It refers to the way that the HTTP Request and Response are presented after the request is executed through the command line. Currently, the HTTP Request and Response are presented as follows:
* request headers
* request body

* response headers
* response body

With the new feature the user will have the possibility to present that information in a JSON as follows:

```
{"Request":{
    "headers":{request headers},
    "body": {request body}
    },
  "Response":{
    "headers":{response headers},
    "body": {response body}
    }
}
```

## Requirements
As a user, I want to capture the full HTTP request and response in a JSON structure so I can extract the various parts programmatically without parsing the plaintext output.

The implementation should keep the possibility of presenting only the response by default, presented request and response when flag --verbose is used, and present individually the header or the body of the response.

## Source code files
* output/streams.py
* output/writer.py
* cli/constants.py
* cli/definition.py
* core.py
* models.py
* extras/httpie-completion.bash

## Design of the fix
Do a straightforward UML diagram that helps in illustrating how you plan to fix the issue. You may use one or all UML diagrams (classes, sequence, states, etc.)

In the image below we see an example of the change influencing the GET method, where besides the original flow (where the user manually enters the User ID and Password) we have a flow where the authentication data is read from a JSON file and the user does not need to manually fill in the authentication data.

![](https://github.com/jfgcf/httpie/blob/master/httpie/imgs/diagramCES.png)
