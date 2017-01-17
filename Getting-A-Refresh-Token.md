![SeAT](http://i.imgur.com/aPPOxSK.png)
# Getting A Refresh Token
When using [Eseye](https://github.com/eveseat/eseye), your application is most probably already getting a `refresh_token` for a character and storing it. This token together with your applications Client ID and Secret Key is all that is needed to to use the library.

However, if you don't have this (which can be for many reasons), [Eseye](https://github.com/eveseat/eseye) includes a small helper that will let you easily generate one.

## tokengenerator
If you recently installed 