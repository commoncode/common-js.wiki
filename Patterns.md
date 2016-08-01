TODO: SPA patterns, particularly those that orchestrate well with Django

## Input sanitation

TODO: talk about validation, sanitation.  Especially wrt usernames & trimming whitespace.

## In-situ editing

**Pattern**: Save on enter or blur; Undo on escape

When editing text in place either with a text input or by using contenteditable, using enter for save and escape for undo is a pattern that users will be familiar with.  Additionally, saving (and alternatively undoing) can be triggered on blur.

## POST to logout

**Pattern**: Restrict logout URLs to POST only

**Reasoning**: This is a relatively new pattern used to avoid inadvertant logouts that may come with optimistic page fetching and also falls in line with consistent GET vs POST semantics

This technique is relatively easy to implement by using a simple form appropriate action & method set: `<form action="/logout/url" method="POST">`.  The form's submit button can be styled to look like a link, button or drop down menu item relatively easy and works with popular CSS frameworks like Bootstrap.

NOTE: A page request via form submission may be the safest way to logout and clear all user data rather than relying on selectively clearing application state stores after an XHR logout.