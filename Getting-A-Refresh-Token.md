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

## create the application on the developers site
Great. As you can see, we need the Client ID and Secret Key. These can be obtained by creating a new application on the [EVE Online Developers](https://developers.eveonline.com/applications/create) site. When you create the application, make sure you tick **Authenticated API Access** so that you can pick the scopes you want for your application.

You will also need to provide the callback url on the developers site. This url is auto generated for you on the token generator page. So, just copy and page that one in. An example url is: `http://127.0.0.1:9009/index.php?action=eveonlinecallback`

![exampleapp](http://i.imgur.com/vTuGfLe.png)

You now have the Client ID and Secret key you need on the token generator.

## prepare the login button
Fill in the Client ID and Secret Key you have in the application you have just created. Be sure to select the correct scopes you want as well, and finally press the _Generate Login_ button.

![generatelogin](http://i.imgur.com/YAxWCVj.png)