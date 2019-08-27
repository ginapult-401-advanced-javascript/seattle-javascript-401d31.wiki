![OAuth Process Flow](https://github.com/ginapult-401-advanced-javascript/seattle-javascript-401d31/blob/master/assets/css/oauth2-caseflow.png)

[OAuth2 simplified](https://aaronparecki.com/oauth-2-simplified/)
* Roles:
  * 3rd party app CLIENT - app attempting to get access to user's account - needs permission from user first
  * API RESOURCE SERVER - API server used to access user's info
  * AUTHORIZATION SERVER - interface where the user approves or denies the request - can be same as API server, for larger it's usually separate
  * the USER - resource owner - the person giving access to some portion of their account

* Creating an App
  * first REGISTER new app with the service
  * register a REDIRECT URI - used for redirecting users to webserver, broswer or mobile apps - registered to help prevent attacks
  * upon registering, receive a CLIENT ID and SECRET

* Authorization
  * first step of OAuth 2 is to get authorization from the user
    * auth code - for apps on web server, browser, mobile apps
    * password - to log in with user name and password
    * client credentials - for application access
    * implicit

* Web server apps 
  * Authorization: https://authorization-server.com/auth?response_type=code&client_id=CLIENT_ID&redirect_uri=REDIRECT_URI&scope=photos&state=1234zyx
  * User says "allow" service redirects back to user with an auth code: https://example-app.com/cb?code=AUTH_CODE_HERE&state=1234zyx
  * Token exchange: 
POST https://api.authorization-server.com/token
  grant_type=authorization_code&
  code=AUTH_CODE_HERE&
  redirect_uri=REDIRECT_URI&
  client_id=CLIENT_ID&
  client_secret=CLIENT_SECRET
    * server replies with an access token: {
  "access_token":"RsT5OjbzRn430zqMLgV3Ia",
  "expires_in":3600; or an error
}
 * Single-Page apps - same as above except last step the auth code is exchanged for an access token without using the client secret

* Mobile apps - like single-page apps above - no client secret

[Build a Node API with OAuth](https://developer.okta.com/blog/2018/08/21/build-secure-rest-api-with-node)
