![SeAT](http://i.imgur.com/aPPOxSK.png)
# Getting A Refresh Token
When using [Eseye](https://github.com/eveseat/eseye) your existing application that makes use of EVE SSO, it is most probably already getting a `refresh_token` for a character and storing it. This token together with your applications Client ID and Secret Key is all that is needed to to use the library (and appropriate scopes).

However, if you don't have this (which may be for many reasons), [Eseye](https://github.com/eveseat/eseye) includes a small helper that will let you easily generate one.

## tokengenerator
After you have [installed Eseye](Installation), a [bash script](https://github.com/eveseat/eseye/blob/master/bin/tokengenerator) that will setup a small web server exists in `vendor/bin/tokengenerator`. This script will serve a simple [index.php](https://github.com/eveseat/eseye/blob/master/bin/index.php) file geared towards helping you get a refresh token for your character.

To run the helper, `cd` to your projects root directory and run `vendor/bin/tokengenerator`:

![tokengenerator](http://i.imgur.com/aPtcp3Z.png)

Next, browse to the url mentioned in the output (http://127.0.0.1:9009 in my examples case):

![landing](http://i.imgur.com/MuTFbCw.png)

