# API-Routes
This web app uses the API routes listed below to update the page dynamically so the user can have a smooth, efficient, and fast interaction with the various features of the app.

## Playlists
    * GET        /api/playlists 
    * POST       /api/username/playlists/:id
    * PATCH      /api/username/playlists/:id
    * DELETE GET /api/username/playlists/:id

## Library: includes music added to ones library 
    * GET     /api/username/library/


## Albums
    * GET /api/albums/:id

## Albums added/deleted by user to their library
    * GET    /api/username/albums/:id
    * DELETE /api/username/albums/:id

## Songs
    * GET /api/songs/:id

## Songs added/deleted by user to their library
    * GET     /api/username/songs/:id
    * DELETE  /api/username/songs/:id

## Artists
    * GET /api/artists/:id