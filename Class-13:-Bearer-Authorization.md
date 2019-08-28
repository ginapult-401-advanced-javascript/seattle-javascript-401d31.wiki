[intro to jwt](https://jwt.io/introduction/)
* output: three base64-url strings separated by dots easily passed in HTML and HTTP environments; e.g. ![example of JWT team](https://cdn.auth0.com/content/jwt/encoded-jwt3.png)
![JWT encoded decoded](https://cdn.auth0.com/blog/legacy-app-auth/legacy-app-auth-5.png)
* open standard that defines a compact and self-contained way for securely transmitting info between parties as a JSON object
* can be verified and trusted because it's digitally signed
* can be signed using a secret or a public/private key pair
* signed tokens verify the integrity of claims contained within
* encrypted tokens hide those claims from other parties
* Used for: authorization, information exchange
* JSON web token structure: header.payload.signature
  * header - two parts: type of token JWT and signing algorithm used: { "alg": "HS256", "typ": "JWT"}
  * payload - contains the claims - example: { "sub": "1234567890", "name": "John Doe", "admin": true } - three types: 
    * registered - predefined - examples: iss(issuer), exp(exp time), sub(subject), aud(audience)
    * public - can be defined at will by those using JWTs but should be defined in the JWT registry or be defined as URI with collision resistant namespace
    * private - custom claims created to share info between parties that agreen on using them - neither registered or public
  * signature - take the encoded header and payload, a secret, the algorithm specified and sign that; e.g. HMACHSHA245(base64UrlEncode(header) + "." + base64UrlEncode(payload), secred)
    * signature used to verify the message wasn't changed along the way, and with tokens signed with private key, it can authenticate the sender of the JWT

[are jwts secure?](https://stackoverflow.com/questions/27301557/if-you-can-decode-jwt-how-are-they-secure)
* jwt can be signed, encrypted or both
* if token signed but not ecrypted, everyone reads the contents, but w/o private key can't change it