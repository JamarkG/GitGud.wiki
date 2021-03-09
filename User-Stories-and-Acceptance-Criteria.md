## List of user stories for each feature and their respective acceptance criteria

## Users 

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
   * When I'm on the sign-up page:
       * I would like to be able to enter my first name, last name, email, and preferred password on a clearly laid out form.
       * I would like the website to log me in upon successful completion of the sign-up form.
           * So that I can seamlessly access the site's functionality
   * When I enter invalid data on the sign-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
   * When I'm on the /login page
       * I would like to be able to enter my email and password on a clearly laid out form.
       * I would like the website to log me in upon successful completion of the log-in form.
           * So that I can seamlessly access the site's functionality
   * When I enter invalid data on the log-in form:
       * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
          * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the /signup and /login pages to allow me to visit the 
  the site as a guest without signing up or logging in.
    * When I'm on either the /signup or /login pages:
       * I can click on a Demo User button to log me in and allow me access as a normal user.
           * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged-in user, I want to log out via an easy-to-find log-out button on the navigation bar.
   * While on any page of the site:
      * I can log out of my account and be redirected to a page displaying recent questions/posts.
          * So that I can easily log out to keep my information secure.


## Posts

### Create a post

* As a logged-in user, I want to be able to post a new question.
   * When I'm on the /new-post page:
      * I can write and submit a new post.
         * So that I can get my question answered
* As a logged-in user, I want to be able to tag my questions with topics related to my question
   * When I'm on the /new-post page:
      * I can search for and add topics to my post
          * So that people who follow the tagged topics can see my post

### Viewing Posts
* As a logged out user, I want to be able to view a selection of the most recent posts
   * When I'm on the / page:
      * I can view the ten most recently posted questions
         * So that I can read other peoples questions

* As a logged in user, I want to be able to view a selection of the most recent posts
   * When I'm on the / page:
      * I can view the ten most recently posted questions relating to topics I follow
         * So that I can read other peoples questions

* As a logged in or logged out user, I want to be able to view a specific post and its associated comments
   * When I'm on the /posts/:id page:
       * I can view the content of the post, as well as the associated comments
           * So that I can read other peoples thoughts and responses

* As a logged in or logged out user, I want to able to click a specific topic and view posts related to that topic
    * When I'm on the / page and I click on a topic:
        * I can view posts related to that topic
           * So that I can learn more about topics that I'm interested in 
    * When I'm on the /posts/:id page and I click on a topic tagged in the post:
        * I can view posts related to that topic
           * So that I can learn more about topics that I'm interested in 
    * When I'm on the search results page after searching for a topic and I click on a topic:
        * I can view posts related to that topic
           * So that I can learn more about topics that I'm interested in 

### Commenting on Posts

* As a logged-in user, I want to be able to comment on any post
   * When I'm on the /posts/:id page:
      * I can write a comment to that specific post
         * So that I can answer the question

### Updating Posts

* As a logged-in user, I want to be able to edit my posts by clicking an Edit button associated with the post anywhere that the post appears.
   * When I'm on the / and /posts/:id pages:
      * I can click "Edit" to make permanent changes to the question I have posted.
         * So that I can make changes to my post.

### Deleting Posts

* As a logged-in user, I want to be able to delete my posts by clicking a Delete button associated with the post anywhere that post appears.
   * When I'm on the / and /posts/:id pages:
      * I can click "Delete" to permanently remove the question I have posted.
         * So that when I don't want my question answered anymore, I can easily remove it.
