Coindirect uses HAWK for its authentication scheme. More on HAWK below:

### About HAWK Authentication

> Hawk is an HTTP authentication scheme providing mechanisms for making authenticated HTTP requests with partial cryptographic verification of the request and response, covering the HTTP method, request URI, host, and optionally the request payload.  

> Similar to the HTTP Digest access authentication schemes, Hawk uses a set of client credentials which include an identifier (e.g. username) and key (e.g. password). Likewise, just as with the Digest scheme, the key is never included in authenticated requests. Instead, it is used to calculate a request MAC value which is included in its place.

* [More on HAWK here](https://hapi.dev/family/hawk)
* [HAWK Usage Example](https://hapi.dev/family/hawk#usage-example)

### Generating API Keys

API keys can be generated from either:
* [Coindirect.com](https://www.coindirect.com/profile/apikeys)
* [Merchants.Coindirect.com](https://merchants.coindirect.com/api-keys)

#### Examples from Coindirect.com

![API Key Screen A](https://github.com/coindirect/docs/blob/master/src/images/coindirect-apikey-screen-a.png)
![API Key Screen B](https://github.com/coindirect/docs/blob/master/src/images/coindirect-apikey-screen-b.png)

#### Making Authenticated call via Postman

![Postman HAWK Authentication](https://github.com/coindirect/docs/blob/master/src/images/coindirect-postman-api-wallets.png)