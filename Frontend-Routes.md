# User-facing routes
## `/index`
### Log in page
This page displays a log in form if the user is not logged in
* `GET /users/login`
* `POST /users/login`
## `/user/new`
This page displays a signup form.
### Sign up page
* `GET /users/new`
* `POST /api/users/new`
## `/`
This page will render the post's that the user follows. This will act as our "home" page when a user has successfully authenticated. Renders the title, tag's, and initial part of the post body.
* `GET /api/posts` 
## `/post/new`
This page displays a form where the user can create a new post. 
* `POST /api/posts`
## `/post/:id`
On this page the user will be able to view the post and associated comments / tags /emojis. If the logged in userId matches the postOwner id the author will be able to do the following:

* Delete the story
    *  `DELETE /api/posts/:id`
* Delete an associated comment
    *  `DELETE /api/comments/:id`
* Edit the story
    *  `PATCH /api/posts/:id`

General users will be able to do the following: 
* Create a comment for a story
    *  `POST /api/comments/new`
* Update their own comment
    *  `PATCH /api/comments/:id/update`
* Delete their own comment
    *  `DELETE /api/comments/:id/`
* React with an emoji
    *  `POST /api/posts/:id/emojis`
* Delete their own emoji
    *  `DELETE /api/posts/:id/emojis`
* React with an emoji on a comment
    *  `POST /api/comments/:id/emojis`
* Delete their own emoji on a comment
    *  `DELETE /api/comments/:id/emojis`

## `/user/:id`

### if the user id matches the logged in user:
On this page the user will be able to view their personal information and subscribe to different tags that will make up their home page. 
* Edit their information
    *  `PATCH /api/users/:id`
    
### if the user id != the logged in user
On this page the user will be able to view other users and follow them
* Folllow other user
    *  `POST /api/follows`
