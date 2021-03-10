## Routes that return an HTML page that the user can interact with

## /login

### Login page
This page displays a login form
* GET /login
* POST /login

## /register

### Sign up page
This page displays a signup form
* GET /register
* POST /register

## /

This page displays the ten most recent posts, as well as a navigation bar with login/signup, logout buttons, and a search bar. Each post has an edit and deletes button if it belongs to the currently logged-in user.

* GET /

## /posts/create

This page displays a form with which a logged-in user can craft a new post, as well as a navigation bar with login/signup, logout buttons
and a search bar.

* POST /posts

## /posts/:id

This page displays individual posts with associated comments, as well as a navigation bar with login/signup, logout buttons, and a search bar. If the logged-in user owns the post, this page also displays an edit and delete button. Logged-in users can comment on the post on this page. The logged-in owners of those comments can edit or delete them.

* GET /posts/:id
* POST api/posts/:id/comments
* DELETE /posts/:id
* DELETE api/comments/:id
* PUT api/comments/:id
* PUT /posts/:id

## /search?=<term/post/topic>

This page will display the search results based on what the user searched, which could be a post or a topic.

* GET /search?=anyterm
 * Will show search results showing a list of data including this term in their name, title, body
* GET /search?=post
 * Will show search results showing a list of data including this post -- ?
*GET /search?=topic
 * Will show search results showing a list of data including this topic in their name




