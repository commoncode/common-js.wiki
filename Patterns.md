## POST to logout

POSTing to logout rather than GETing is a relatively new pattern that requires that logout is restricted to POST to avoid inadvertant logouts that may come with optimistic page fetching and also falls in line with consistent GET vs POST semantics.

This technique is relatively easy to implement by using a simple form with the action set to the logout URL and the method set to POST.  The form's submit button can be styles to look like a link, button or drop down menu item relatively easy and works with popular CSS frameworks like Bootstrap.