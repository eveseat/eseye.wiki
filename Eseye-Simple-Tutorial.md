![SeAT](http://i.imgur.com/aPPOxSK.png)
# Eseye Simple Tutorial
This page will walk through a simple example of using [Eseye](https://github.com/eveseat/eseye). It is assumed that you have [composer](https://getcomposer.org/) installed and ready to use as this is the recommended way of getting [Eseye](https://github.com/eveseat/eseye).

## installation
Installation of [Eseye](https://github.com/eveseat/eseye) should be really simple. If this is a completely new project, or an existing one, it should be as easy as running `composer require eveseat/eseye`. This will either create or update your existing `composer.json` to include the library, and then proceed to install the dependencies for you.

![composer](http://i.imgur.com/dFGy3TZ.png)

When the installation is complete (in the case of a fresh install), the current directory will have the following files:

`composer.json`, `composer.lock`, `vendor/`

![directory](http://i.imgur.com/nhPAHqv.png)

Thats it! :)

## getting a refresh token
Before we get to actually writing code, we need to get a refresh token to use in the library. Do that by following this guide: [Getting-A-Refresh-Token]