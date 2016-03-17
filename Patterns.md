TODO: SPA patterns, particularly those that orchestrate well with Django

## Global error catching & reporting

In one of our projects we found that globally catching exceptions & promise rejections and reporting to Sentry to be a suitable setup.  Catching unhandled promise rejections is achievable with Bluebird (something not yet a part of the ES-2015 standard).  Configuring fetch to throw detailed errors was also helpful with the reporting side by adding as much detail as possible to both the message and an `extra` property.

```js
// force bluebird for our promise implementation (babel will use this and not native)
require('babel-runtime/core-js/promise').default = require('bluebird');

// force bluebird for any libraries, like fetch
window.Promise = require('bluebird');

// force fetch polyfill in order to use bluebird, chrome's fetch also does show post data in devtools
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


## Input sanitation

TODO: talk about validation, sanitation.  Especially wrt usernames & trimming whitespace.

## In-situ editing

**Pattern**: Save on enter or blur; Undo on escape

When editing text in place either with a text input or by using contenteditable, using enter for save and escape for undo is a pattern that users will be familiar with.  Additionally, saving (and alternatively undoing) can be triggered on blur.

## POST to logout

**Pattern**: Restrict logout URLs to POST only

**Reasoning**: This is a relatively new pattern used to avoid inadvertant logouts that may come with optimistic page fetching and also falls in line with consistent GET vs POST semantics

This technique is relatively easy to implement by using a simple form appropriate action & method set: `<form action="/logout/url" method="POST">`.  The form's submit button can be styled to look like a link, button or drop down menu item relatively easy and works with popular CSS frameworks like Bootstrap.