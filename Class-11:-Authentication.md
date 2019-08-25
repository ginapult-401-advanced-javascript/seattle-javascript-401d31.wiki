[securing passwords](https://en.wikipedia.org/wiki/Bcrypt)
* bcrypt is a password hashing function created in 1999
* implementations of bcrypt for C, C++, C#, Go, Java, JS, et al
* designers used Blowfish cipher and crypt for the hashtagging unction used by UNIX password system and create bcrypt
* in code you see "salt" and "hash" and output that includes something like "$2b$10$"
* can be used with Node.js

[basic auth](https://en.wikipedia.org/wiki/Basic_access_authentication)* 
* basic access authentication - method for a broswer (aka HTTP user agent) to provide a username and password
* the simplest technique for enforcing access controls because it does not require cookies, session identifiers or login pages
* it uses standard fields in the HTTP header, removing the need for handshakes
* usually used in conjunction with HTTPS
* browser has to cache credentials so as not to keep prompting user to enter username and password
* no method to "log out" 
Protocol
* server side - unauthed requests receive a 401 - unauth status
* client side - username:password - string encoded into octet sequence - encoded using a variant of base64 - auth method and a space ('basic') prepended to the encoded string
* URL encoding - prepending username:password@ to hostname in URL

[intro to jwt](https://jwt.io/introduction/)
* jwt - JSON web tokens
* open standard - defines compact and self-contained way for securely transmitting information between parties as a JSON object
* can be trusted because digitally signed using a secret or public/private key pair
* signed tokens - verify the integrity of the claims contained within, while ecrypted tokens hide those claims from other parties - signature certifies that only the party holding the private key is the one that signed it
* when to use - authorization (most common) - single sign on; information exchange
* structure - header, payload, signature (xxx.yyy.zzz)
  * header - two parts - type of token (jwt) and signing algorithm
  * payload - claims - statements about the user typically and additional data - three types: registered, public, private
  * signature - take encoded header, payload and algorithm and sign it
  * output is three Base64-URL strings separated by dots

[OWASP auth cheatsheet](https://github.com/OWASP/CheatSheetSeries)
* This repository contains all the cheat sheets of the project and represent the V2 of the OWASP Cheat Sheet Series project.
***
Bookmarks
* [bcrypt docs](https://www.npmjs.com/package/bcrypt)
* [jsonwebtoken docs](https://www.npmjs.com/package/jsonwebtoken)