
Frontend Routes
Our components are organized as follows:

* Root
    * App
       * NavBar
       * (main component goes here)
       *  Footer
The following routes, defined in App, will render components between NavBar and Footer.

* /
  *  Splash
* /login
  *  LoginForm
* /signup
  *  SignupForm
* /discover
  *  PictureIndex
  *  PictureIndexItem
* /users/:userId
   *  ProfileComponent
   *  PostIndex
   *  PostIndexItem
* /pictures/new
   *  PictureForm
*  /pictures/:picturesId
   *  PictureShow
* /pictures/:picturesId/edit
   *  PictureForm