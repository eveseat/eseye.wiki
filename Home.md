![SeAT](http://i.imgur.com/aPPOxSK.png)
# welcome to the eseye wiki!
This wiki hopes to document the usages of this library and anything else you might need.

# introduction
In case you missed it, CCP recently announced and are building a [new API for EVE Online called ESI](https://community.eveonline.com/news/dev-blogs/introducing-esi/). Primarily, this API will be based on the increasingly popular [Open API Specification](https://www.openapis.org/). Effectively, it will be a REST based API, serializing using json. If you are not sold yet, well then I don't know.

## authentication
One of the key things that is different in ESI when compared to the old XML based API is how authentication is handled. Previously, you would go and generate an API key pair for use in third party tools. These tools would then use this key pair to make API requests as needed.

In the ESI world, this is slightly different and handled using an implicit OAuth 2.0 specification. This means, you as a developer have to go and register your application with CCP to gain a Client ID and Secret Key. This information is then used to prompt users to login to their EVE Online accounts using SSO. Once logged in, it is possible to request a refresh token (based on the scopes the user accepted) which is finally used to make calls to the new ESI API.