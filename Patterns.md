## POST to logout

**Pattern**: Restrict logout URLs to POST only

**Reasoning**: This is a relatively new pattern used to avoid inadvertant logouts that may come with optimistic page fetching and also falls in line with consistent GET vs POST semantics

This technique is relatively easy to implement by using a simple form appropriate action & method set: `<form action="/logout/url" method="POST">`.  The form's submit button can be styled to look like a link, button or drop down menu item relatively easy and works with popular CSS frameworks like Bootstrap.