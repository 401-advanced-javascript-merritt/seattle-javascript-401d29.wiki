Authentication:

* Don't use plain text password, need to encrypt.
* 1-way hash is better but still not great.
* 'salting' the password is better but still not ideal,
* -salting: an extra value added to the password.
* Even better but still not ideal is combining the hash, the salt per user and the password. 
* Good solutions:
	* Bcrypt - slow, executes internal encryption functions in a loop. 
	
* Basic access authentication 
	* theres a header field called: Authorization: Basic <credentials>
	* simplest technique for access controls
	* unauth requests should return 401
	* url encoding- add username and password to the url.
	
* JSON Web Token:
	* Useful for auth, info exchange(apis)
	* Consists of: header, payload, signature
	* header:
		* type of the token, signing algo
	* payload:
		* claims - statements about an entitiy(user).
		* 3 types of claims: registered, public, private
		* registered: not manditory but recd. 
		* public: defined by JWT
		* private: custom created to share info
		* ex. `{ "sub": "1234567890", "name": "John Doe", "admin": true }`
	* signature:
		* take header, payload, secret, and algo, then sign it.
* When a user logs in, a json token will be returned. when the user wants to access a protected route, user agent should send the token. 