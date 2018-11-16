We have two sources for our documentation and they are used for two conceptually different things.

## The wiki

First of all, we have this wiki. We use Github's wiki capabilities to document anything that is only relevant for development purposes.

## Github pages

We make use of [Github pages](https://pages.github.com/) in order to showcase Portus and hold all the user documentation. The development of this is tracked in our [site-source](https://github.com/SUSE/Portus/tree/site-source) branch. You can find the end result [here](http://port.us.org/). We use this branch instead of the [gh-pages](https://github.com/SUSE/Portus/tree/gh-pages) branch directly because we make use of some custom Jekyll plugins which are not allowed to run on Github pages. Thus, we maintain all the documentation on `site-source` and then we deploy it into the `gh-pages` later on.