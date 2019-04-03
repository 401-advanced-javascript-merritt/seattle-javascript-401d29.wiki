JSON Web TOken:
* A way to securely transmit info between parties
* Use for auth and for info exchange.
* Structure: 
  * Header,
  * Payload
  * Signature
  * Looks like `xxxx.yyyyy.zzzzz`
* Header:
  * usually 2 parts - Token and signing algo.
* Payload:
  * contains the claims. Statements about an entity & additional data. 3 types of claims, registered, public, private.
  * Registered:  not manditory. ex. issuer, expiration time, audience, ect.
  * Public: can be defined by those using JWT
  * Private: custom claims created to share info.
* Signature: take encoded header, payload, secret, algo & sign that.
* ex. `HMACSHA256(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload),
  secret)`

* When a user logs in, jwt is returned. 
* When the user wants to access a protected route, they send the token.


