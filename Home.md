Welcome to the udacity-oauth2 wiki!

# Google login notes

## Login.html

Placed within `<head>` tags

`<script src="https://apis.google.com/js/client:platform.js?onload=start" async defer></script>`

Creates anonymous function that inserts script into the dom of login.html page.

```python
# note - placed inside the <span> tag for google signin button.

<span class="g-signin"
data-scope="openid"
    # specifies what google resources we want to access.
    # 'openid' - user's name, profile pic, email address.
data-clientid="202542788499-64qmr7agdj74vu8ck4qvqapupoto4jp9.apps.googleusercontent.com"
    # generated when registrating web app
data-redirecturi="postmessage"
    # sets a postmessage, enables one time use code flow.
data-accesstype="offline"
    # means server can make request to google API server even if user not logged in
data-cookiepolicy="single_host_origin"
    # determines scope of URIs that can access cookie.
    # 'single_host_origin' if page has single host and no sub-domains.
data-callback="signInCallback"
    # specifies callback function
    # if user clicks and gives authorization to use profile,
    # this callback method is called, given one time use code and access token.
data-approvalprompt="force"
    # user has to login each time they visit the login page. doesn't check if already logged in.
    # good for debugging, bad for users so want to disable later.
>
```


Callback function
```html
        <div id="result"></div>
                <script>
            function signInCallback(authResult):
            // If includes 'code' parameter, indicates successful.
            // Authorization w/ google API was successful, one time use code is present.
            if (authResult['code']) {
                // hides button
                $('#signinButton').attr('style', 'display: none');
                // Send the one-tiem-use code to the server.
                // If the server responds, write a 'login successful' message
                // to the web page, and then redirect back to the main
                // restaurants page.
                $.ajax({
                    type: 'POST',
                    url:'/gconnect?state={{STATE}}', // Pass state token as argument, verify against forgery attack.
                    processData: false, // don't want jQuery to process results into string.
                    contentType: 'application/octet-stream; charset=utf-8', // sending arbitrary binary string of data.
                    data: authResult['code'], // sending the one-time-user code.
                    success: function(result) {
                        if (result) {
                            // pass info upon success, 4 second wait.
                            $('#result').html('Login Successful! <br>' + result + '<br>Redirecting...')
                            setTimeout(function(){
                                window.location.href='/restaurant';
                            }, 4000);
                        } else if (authResult['error']) {
                            console.log('There was an error: ' + authResult['error']);
                        } else {
                            $('#result').html('Failed to make a server call.  Check your configuration and console.');
                        }
                    }
                })
            }
        </script>
```

## project.py


```python
# creates flow object from client secrets json file
# (which has client id, client secret, other oath2 parameters.)
from oauth2client.client import flow_from_clientsecrets

# if run into error trying to exchange auth code for access token
# this will catch.
from oauth2client.client import FlowExchangeError
import httplib2
import json

# converts return value from a function
# to a response object we can send to client.
from flask import make_response
import requests
```