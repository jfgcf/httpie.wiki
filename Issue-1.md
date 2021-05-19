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

### Demonstration on solution:

Default Request:

![default_request](https://github.com/jfgcf/httpie/blob/master/httpie/imgs/default_request.PNG)

Default Request Header Only:

![Default_Header](https://github.com/jfgcf/httpie/blob/master/httpie/imgs/default_request_header.PNG)

Json Request: 

![Json_Request](https://github.com/jfgcf/httpie/blob/master/httpie/imgs/json_request.PNG)

Json Request Header Only: 

![Json_Header](https://github.com/jfgcf/httpie/blob/master/httpie/imgs/json_request_header.PNG)



## Requirements
As a user, I want to capture the full HTTP request and response in a JSON structure so I can extract the various parts programmatically without parsing the plaintext output.

The implementation should keep the possibility of presenting only the response by default, present the request and response when flag --verbose is used, and present individually the header or the body of the response, as it would be in case of the default format.

## Source code files

The files that will be necessary to edit in order to implement this issue are the following:
These files are related to the command line parameters:
* cli/definition.py
* cli/constants.py
* extras/httpie-completion.bash

These files are related to the creation of output message in JSON format:
* output/streams.py
* output/writer.py
* core.py
* models.py

## Design the fix and implementation

To implement this functionality is necessary to, first, understand the code that is already written and perceive where each functionality is being implemented.
At first, it is necessary to find where all flags are being defined and define the new ones as well as establish the default values for the new parameters.

Then, we will need to understand where the verification regarding the parameters/flags received by the system is being done and check if "--output-format=json" is one of the parameters received.

In case the parameter "--output-format=json" is received, it is necessary to configure the output message so that it will be presented in a JSON format when it is printed out in the console.

The image below represents the flow of the system, from the request that is being sent by the user until the response that the user will get. When the user sends the request with all the flags, one of the flags may be "output-format" that can be =json or =raw. If output-format=raw, then all the system will function as originally would. On the other hand, if output-format=json, then the preparation of the output message will be different, as the system will need to write it as a JSON instead of a list of information.
In the image the actions are being represented in two colors, the green one represents the original flow and activities, and the pinky one represents the new actions that are going to be implemented.

![](https://github.com/jfgcf/httpie/blob/master/httpie/imgs/diagramCES.png)

Even though it is not represented in the diagram, our fix is also able to use all of the output options which was a requirement. 

Some Examples:

`“http --output-format=json -h example.org”`, only the headers are displayed.

`“http --output-format=json -quiet example.org”`, nothing is printed but the command is executed.

A list of all the other options can be found here: https://httpie.io/docs#output-options



New models were needed to represent the request and response as the way they are displayed is different.
For example, in the raw format, each header from the response will be separated with "\n" but in the JSON format the headers are separated with ","

The following method is the one used to return the output message in JSON format to the stream writer method that will write the message in the console.
 
```
def __iter__(self) -> Iterable[bytes]:
        """Return an iterator over `self.msg`."""
        yield b'{\n\t'
        if self.with_headers_req:
            yield b'"Request": '
            yield b'{\n\t\t'
            yield b'"headers": '
            yield b'{'
            yield self.get_headers_req()
            yield b'}'
        if self.with_body_req:
            yield b',\n\t\t'
            yield b'"body": '
            try:
                for chunk in self.iter_body_req():
                    yield chunk
                    if self.on_body_chunk_downloaded:
                        self.on_body_chunk_downloaded(chunk)
            except DataSuppressedError as e:
                yield e.message
        if self.with_headers_req:
            yield b'\n\t'
            yield b'},\n\t'
        yield b'"Response": '
        yield b'{\n\t\t'
        if self.with_headers_res:
            yield b'"headers": '
            yield b'{'
            yield self.get_headers_res()
            yield b'},\n\t\t'
        if self.with_body_res:
            yield b'"body": '
            try:
                for chunk in self.iter_body_res():
                    yield chunk
                    if self.on_body_chunk_downloaded:
                        self.on_body_chunk_downloaded(chunk)
            except DataSuppressedError as e:
                yield e.message
            
        yield b'\n\t'
        yield b'}\n'
        yield b'}'
```

This method will verify if the user intends to get the request and response, just the request or just the response, or even just the header or the body of the response. Also, it will return parts of the json depending on what the user wants.

## Submit the Fix
The implementation was submitted as a pull request to the HTTPie project on GitHub. The pull request can be found at https://github.com/httpie/httpie/pull/1064.