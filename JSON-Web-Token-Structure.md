In simplest terms, JSON Web Tokens consists of three parts, which are separated by a `.`.
* Header
* Payload
* Signature

So, it would follow this pattern: 
`xxxxxx.yyyyyyy.zzzzzzz`

### Header
The header typically consists of two parts - the type of token (which is JWT), and the signing algorithm being used ([HMAC](https://en.wikipedia.org/wiki/HMAC), [SHA256](https://www.movable-type.co.uk/scripts/sha256.html), or [RSA](https://en.wikipedia.org/wiki/RSA_(cryptosystem)) for example).

It would look something like this: 
```
{
    "alg": "HS256",
    "typ": "JWT"
}
```
This JSON is then [Base64URL](https://base64.guru/standards/base64url) encoded to form the first part of the JWT.

### Payload
The second part of the JSON Web Token is the payload. The payload contains claims which are statements about an entity (typically the user), as well as some additional data. The JWT specification defines seven Registered Claim Names which are the [standard fields](https://en.wikipedia.org/wiki/JSON_Web_Token#Standard_fields) commonly used included in tokens.

For example: 
``` 
{
    "loggedInAs": "admin",
    "iat": 1569819817
}
```
The payload is also Base64Url encoded and becomes the second part of the JSON Web Token. 

### Signature
The signature is used to securely validate the token. This is calculated when the Base64URL encoded header and payload are concatenated with a period separator, then the resulting string is run through a cryptographic algorithm that gets specified in the header. 

For example, if HMAC SHA256 algorithm is being used, it could be created the following way:
```
    HMACKSHA256(
        base64UrlEncode(header) + "." +
        base64UrlEncode(payload),
        secret)
```

### Putting All The Pieces Together
Using all the examples above, if we put it all together, we'd get the following JWT:

`eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJsb2dnZWRJbkFzIjoiYWRtaW4iLCJpYXQiOjE1Njk4MTk4MTd9.TZTVe85S1a9zxaLxWi1n2S_sSNBS-s81HtK59mrzWos`

To further understand these concepts, [JWT has a tool](https://jwt.io/) where you can play with these inputs (for instance, trying out some of the other Registered Claim Names linked above) and see the resulting token. This is an interesting tool to verify and generate JWTs.