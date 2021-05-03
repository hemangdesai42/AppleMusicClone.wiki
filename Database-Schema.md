Table Users {
  id int [pk, increment] // auto-increment
  name varchar [not null]
  username varchar [unique, not null]
  email email [unique, not null]
  password STRING [not null]
  created_at timestamp [not null]
  updated_at timestamp [not null]
}

Table Artists {
  id int [pk, increment]
  name varchar [not null]
  bio text 
}

Table Songs {
  id int [pk, increment]
  name varchar [not null]
  artistId int [ref: > Artists.id]
  albumId int [ref: > Albums.id]
  length time [not null]
}

Table Albums {
  id int [pk, increment]
  name varchar [not null]
  artistId int [ref: > Artists.id]
  albumName string [not null]
  releaseDate timestamp [not null]
}

Table Playlists {
  id int [pk, increment]
  name varchar [not null]
  userId int [ref: > Users.id]
}

Table PlaylistSongs {
  id int [pk, increment]
  playlistId int [ref: > Playlists.id]
  songId int [ref: > Songs.id]
}