![SeAT](http://i.imgur.com/aPPOxSK.png)
# Getting A Refresh Token
When using [Eseye](https://github.com/eveseat/eseye) your existing application that makes use of EVE SSO, it is most probably already getting a `refresh_token` for a character and storing it. This token together with your applications Client ID and Secret Key is all that is needed to to use the library (and appropriate scopes).

However, if you don't have this (which may be for many reasons), [Eseye](https://github.com/eveseat/eseye) includes a small helper that will let you easily generate one.

## tokengenerator
After you have [installed Eseye](Installation), a bash script that will setup a small web server exists in `vendor/bin/token/generator`.