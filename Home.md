Welcome to the udacity-oauth2 wiki!

# Google login notes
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