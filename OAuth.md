OAuth 2:
* must redirect URL's to be protected
* Needs a client id and a secret
* Get auth from the user - display an interface for them to log in.
* Different grant types: Auth code, password, client credentials, implicit
* Web server apps: use client secret
  * Sends a log in link to the user
  * User needs to allow, creates an access token
* Single page apps: 
  * Similar process, but can not use client secret.
  * Auth is used without client secret.
  * Same with mobile apps

Set up app then to add OAuth 2:
* Server A hosts REST API, server B wants to access API.
* B sends a key to A and asks for a temp token.
* B consumes rest API, and sends token
* A asks for auth to verify tokens
* A verifies Bs request.
