### User's will be able to interact with Emoji's without having to refresh the page. This will be handled using asynchronous javascript. 

### Emoji Routes

* React with an emoji
    *  `POST /api/posts/:id/emojis`
* Delete their own emoji
    *  `DELETE /api/posts/:id/emojis`
* React with an emoji on a comment
    *  `POST /api/comments/:id/emojis`
* Delete their own emoji on a comment
    *  `DELETE /api/coments/:id/emojis`