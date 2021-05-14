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
The image below represents the flow of the system, from the request that is being sent by the user until the response that the user will get. When the user sends the request with all the flags, one of the flags may be "output-format" that can be =json or =raw. If output-format=raw, then all the system will function as originally would. On the other hand, if output-format=json, then the preparation of the output message will be different, as the system will need to write it as a JSON instead of a list of information.
In the image the actions are being represented in two colors, the green one represents the original flow and activities, and the pinky one represents the new actions that are going to be implemented.

![](https://github.com/jfgcf/httpie/blob/master/httpie/imgs/diagramCES.png)

Even though it is not represented in the diagram, our fix is also able to use all of the output options which was a requirement. 

Some Examples:

`“http --output-format=json -h example.org”`, only the headers are displayed.

`“http --output-format=json -quiet example.org”`, nothing is printed but the command is executed.

A list of all the other options can be found here: https://httpie.io/docs#output-options
