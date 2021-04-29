# User-facing routes
## `/index`
### Log in page
This page displays a log in form if the user is not logged in
* `GET /login`
* `POST /login`
## `/user/new`
This page displays a signup form.
### Sign up page
* `GET /user/new`
* `POST /api/user/new`
## `/`
This page will render the post's that the user follows. This will act as our "home" page when a user has successfuly authenticated. Renders the title, tag's, and intitial part of the post body.  
    * `GET /api/post` 
    ## `/post/new`
    This page displays a form where the user can create a new post. 
    * `POST /api/post`
    ## `/post/:id`
On this page the user will be able to view the post and associated comments / tag's /emomji's. If the logged in userId matches the postOwner id the author will be able to do the following:

    * Delete the story
        *  `DELETE /api/post/:id`
    * Delete an associated comment
        *  `DELETE /api/comment/:id`
    * Edit the story
        *  `PATCH /api/post/:id`
    
    General users will be able to do the following: 
    * Create a comment for a story
        *  `POST /api/comment/new`
    * Update their own comment
        *  `PATCH /api/comment/:id/update`
    * Delete their own comment
        *  `DELETE /api/comment/:id/`
    * React with an emoji
        *  `POST /api/post/:id/emojis`
    * Delete their own emoji
        *  `DELETE /api/post/:id/emojis`
    * React with an emoji on a comment
        *  `POST /api/comment/:id/emojis`
    * Delete their own emoji on a comment
        *  `DELETE /api/coment /:id/emojis`

## `/user/:id`

### if the user id matches the logged in user:
On this page the user will be able to view their personal information and subscribe to diffrent tags that will make up their home page. 
* Edit their information
    *  `PATCH /api/user/id`
    
### if the user id != the logged in user
On this page the user will be able to view other users and follow them
* Folllow other user
    *  `POST /api/follow`
