## Info
Here you can find `rest api` list methods, which implemented/in process.

Please be free in use of them and I hope u don't face with bugs.

[Ask](https://github.com/ReactPoland/react-community/issues) the question if you don't understand anything. 
## Methods
 - ### General
   - [/login](http://google.com) - authorization (write user in session)
   - [/logout](http://google.com) - remove user from session
 - ### Markers
   - [/map/addMarker](http://google.com) - put new market to the db
   - [/map/loadMarkers](http://google.com) - fetch list markers
   - [/map/removeMarker](http://google.com) - delete marker from db
 - ### Articles
   - [/article/addArticle](http://google.com) - insert new article
   - [/article/loadArticles](http://google.com) - fetch articles
   - [/article/removeArticle](http://google.com) - remove article from database
   - [/article/updateArticle](http://google.com) - refresh article
   - [/article/loadComments](http://google.com) - fetch comments for article
 - ### users (temporally, will removed after authorization flow)
   - [/user/addUser](/ReactPoland/react-community/wiki/API-user-add-user) - insert new user
   - [/user/loadUsers](http://google.com) - show user list
   - [/user/removeUser](http://google.com) - remove user from database
 - ### self (methods related with session user)
   - [/self/newComment](/ReactPoland/react-community/wiki/API-self-new-comment) - add new comment for article