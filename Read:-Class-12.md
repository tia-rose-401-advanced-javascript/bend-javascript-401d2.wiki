Class 12 read
* Client = the application that is attempting to get access to the user’s account
* Resource Server = the API server used to get access to the user’s info
* Authorization Server = presents the interface where the user approved or denies the request.
* Resource Owner = the person who is giving access to some portion of their account
* Must register app with OAuth
   * URIs must begin with https
* After registering, you are provided two items:
   * Client id = public info
   * Client secret = must be kept confidential
* OAuth 2 – to get authorization for the user
* Grant types:
    1. Authorization code = apps running on a web browser, browser-based and mobile apps
    2. Password = logging in with username and password
    3. Client credentials = for application access
* Web Server Apps = the most common type of application encountered with OAuth servers
* Single-Page Apps/Browser-Based apps = entire source code is available to the browser and cannot maintain confidentiality of their client secret. No secret is used, instead the authorization code is exchanged for an access token
* Mobile Apps = also cannot maintain confidentiality of a client secret
