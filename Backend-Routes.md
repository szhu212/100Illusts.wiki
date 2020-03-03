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

## pictures 
* GET /api/pictures - returns relevant pictures (filtered by data/params)
* GET /api/pictures/:id - returns pictures
* POST /api/pictures - creates a pictures
* PATCH /api/pictures/:id - edit a pictures
* DELETE /api/pictures/:id - remove a pictures

## likes
* POST /api/pictures/:pictures_id/likes - like a pictures
* DELETE /api/pictures/:pictures_id/likes - unlike a pictures

## follows
* POST /api/users/:user_id/follows - follow an user
* DELETE /api/users/:user_id/follows - unfollow an user

## comments (Optional)

## Tags (Bonus)
* POST /api/tags - create a tag
* PATCH /api/tags/:id - edit a tag
* DELETE /api/tags/:id - delete a tag

## Taggings (Bonus)
* POST /api/posts/:picture_id/taggings - add a tag to a post
* DELETE /api/posts/:picture_id/taggings/:taggings_id - remove a tag from a post

