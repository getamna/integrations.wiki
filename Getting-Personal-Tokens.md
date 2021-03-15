To test various OAuth flows, you can get personal tokens from various providers. Here are a few ways.

#### Microsoft

1. Login to [Microsoft Graph Explorer](https://developer.microsoft.com/en-us/graph/graph-explorer)

2. Make a request and click on the Access Token Tab

![Access Token Tab](https://user-images.githubusercontent.com/5509813/111215622-5491c400-85a1-11eb-8a92-371439d58f0a.png)

3. To edit and create scopes for your token, look at the **Modify Permissions** tab

#### Google

1. Visit the [Google OAuth Playground](https://developers.google.com/oauthplayground/)

2. Make sure to exchange your authorize token and get an access token.

You can pass these tokens into the authorizer options of the Integrations Library
