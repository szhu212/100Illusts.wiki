# HTML
* GET / StaticPagesController#root
# API Endpoints

***
## users
* GET /api/users/:id - returns the user information of displayed posts and for the User Search feature
* POST /api/users - sign up

## session
* POST /api/session - log in
* DELETE /api/session - log out

## posts 
* GET /api/posts - returns relevant posts (filtered by data/params)
* GET /api/posts/:id - returns post
* POST /api/posts - creates a post
* PATCH /api/posts/:id - edit a post
* DELETE /api/posts/:id - remove a post

## likes
* POST /api/posts/:post_id/likes - like a post
* DELETE /api/posts/:post_id/likes - unlike a post

## follows
* POST /api/users/:user_id/follows - follow an user
* DELETE /api/users/:user_id/follows - unfollow an user

## comments (Optional)

## Tags (Bonus)
* POST /api/tags - create a tag
* PATCH /api/tags/:id - edit a tag
* DELETE /api/tags/:id - delete a tag

## Taggings (Bonus)
* POST /api/posts/:post_id/taggings - add a tag to a post
* DELETE /api/posts/:post_id/taggings/:taggings_id - remove a tag from a post

