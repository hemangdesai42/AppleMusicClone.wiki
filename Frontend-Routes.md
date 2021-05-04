## ```/login```
* This page displays the log-in form.

   * ```GET /login```
   * ```POST /login```

***

## ```/signup```
* This page displays the sign-up form.

   * ```GET /signup```
   * ```POST /signup```

***

## ```/demo```
* This route will enable demo user privileges

   * ```GET /demouser```
`
***

## ```/home/username```
* This page would display the user's home page where popular songs, albums, artists, and playlists in one section of the 
  page will be displayed and a sidebar to the left.

***

## ```/album/:id```
* This page displays the album with the specific id.

   * ```GET /album/:id```

***

## ```/song/:id```
* This page displays the song with the specific id if an album does not exist.

   * ```GET /song/:id```

***

## ```/playlist/:id```
* This page displays a playlist with the specific id as well as routes to create, edit, and delete one's own playlist on 
  the sidebar.

   * ```GET    /playlist/:id```
   * ```POST   /playlist/:id```
   * ```PUT    /playlist/:id```
   * ```DELETE /playlist/:id```