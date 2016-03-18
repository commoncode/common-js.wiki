## Global error catching & reporting

In one of our projects we found that globally catching exceptions & promise rejections and reporting to Sentry to be a suitable setup.  Catching unhandled promise rejections is achievable with Bluebird (something not yet a part of the ES-2015 standard).  Configuring fetch to throw detailed errors was also helpful with the reporting side by adding as much detail as possible to both the message and an `extra` property.

```js
// force bluebird for our promise implementation (babel will use this and not native)
require('babel-runtime/core-js/promise').default = require('bluebird');

// force bluebird for any libraries, like fetch
window.Promise = require('bluebird');

// force fetch polyfill in order to use bluebird, chrome's fetch also doesn't show post data in devtools
// window.fetch = require(...) doesn't seem to work?
self.fetch = null;
require('isomorphic-fetch');

if (process.env.PRODUCTION_MODE) {
    // configure Raven
    Raven.config('https://<access-token>@app.getsentry.com/<app-id>').install();

    // wire up our global exception handlers
    window.addEventListener('unhandledrejection', (e) => {
        e.preventDefault();
        Raven.captureException(e.detail.reason, {

            // store your extra information in .extra
            extra: e.detail.reason.extra,
        });
    });

    window.addEventListener('error', (e) => {
        e.preventDefault();
        Raven.captureException(e.error, {
            extra: e.error.extra,
        });
    });
}
```