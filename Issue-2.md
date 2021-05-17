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

The main change in the code was made in the "_process_auth" method (marked between comments) to allow that during this method execution, and when defining the authentication structure to be used, the program can retrieve the authentication data from a JSON file and, if valid, use it when executing the connection.

```
...
def _process_auth(self):
        # TODO: refactor & simplify this method.
        self.args.auth_plugin = None
        default_auth_plugin = plugin_manager.get_auth_plugins()[0]
        auth_type_set = self.args.auth_type is not None
        url = urlsplit(self.args.url)

        if self.args.auth is None and not auth_type_set:
            if url.username is not None:
                # Handle http://username:password@hostname/
                username = url.username
                password = url.password or ''
                self.args.auth = AuthCredentials(
                    key=username,
                    value=password,
                    sep=SEPARATOR_CREDENTIALS,
                    orig=SEPARATOR_CREDENTIALS.join([username, password])
                )

        #New method for SES Class
        if self.args.auth is not None and exists(self.args.auth):
            with open(self.args.auth) as f:
                authdatafile = f.read()
                obj = json.loads(authdatafile)
                self.args.auth = obj['user'] + ":" + obj['pass']
        #New method for SES Class
        
        if self.args.auth is not None or auth_type_set:
            if not self.args.auth_type:
                self.args.auth_type = default_auth_plugin.auth_type
            plugin = plugin_manager.get_auth_plugin(self.args.auth_type)()

            if (not self.args.ignore_netrc
                    and self.args.auth is None
                    and plugin.netrc_parse):
                # Only host needed, so it’s OK URL not finalized.
                netrc_credentials = get_netrc_auth(self.args.url)
                if netrc_credentials:
                    self.args.auth = AuthCredentials(
                        key=netrc_credentials[0],
                        value=netrc_credentials[1],
                        sep=SEPARATOR_CREDENTIALS,
                        orig=SEPARATOR_CREDENTIALS.join(netrc_credentials)
                    )

            if plugin.auth_require and self.args.auth is None:
                self.error('--auth required')

            plugin.raw_auth = self.args.auth
            self.args.auth_plugin = plugin
            already_parsed = isinstance(self.args.auth, AuthCredentials)

            if self.args.auth is None or not plugin.auth_parse:
                self.args.auth = plugin.get_auth()
            else:
                if already_parsed:
                    # from the URL
                    credentials = self.args.auth
                else:
                    credentials = parse_auth(self.args.auth)

                if (not credentials.has_password()
                        and plugin.prompt_password):
                    if self.args.ignore_stdin:
                        # Non-tty stdin read by now
                        self.error(
                            'Unable to prompt for passwords because'
                            ' --ignore-stdin is set.'
                        )
                    credentials.prompt_password(url.netloc)
                self.args.auth = plugin.get_auth(
                    username=credentials.key,
                    password=credentials.value,
                )
        if not self.args.auth and self.args.ignore_netrc:
            # Set a no-op auth to force requests to ignore .netrc
            # <https://github.com/psf/requests/issues/2773#issuecomment-174312831>
            self.args.auth = ExplicitNullAuth()
...
```

This method will verify if the user intends to get the request and response, just the request or just the response, or even just the header or the body of the response. Also, it will return parts of the json depending on what the user wants.

## Submit the Fix
The implementation was submitted as a pull request to the HTTPie project on GitHub. The pull request can be found at https://github.com/httpie/httpie/pull/1064.