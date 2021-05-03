# Users Table
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key |
| name            | varchar       | not null      |
| username        | varchar       | not null, unique       |
| email           | email         | not null, unique      |
| password        | varchar       | not null       |
| bio             | string        | not null      |
| created_at      | timestamp     | not null       |
| updated_at      | string        | not null      |


# Artists Table
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key |
| name            | varchar       | not null      |
| bio        | text       |        |

# Songs Table
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key |
| name            | varchar       | not null      |
| artistId        | integer       | foreign key, not null, unique       |
| albumId         | integer         | foreign key, not null, unique      |
| length          | time       | not null       |

        * artistId references Artists table
        * albumId references Albums table
 

# Albums Table
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key |
| name            | varchar       | not null      |
| artistId        | integer       | foreign key, not null, unique       |
| albumName       | varchar         | not null  |
| releaseDate     | time       | not null       |

        * artistId references Artists table


# Playlists Table
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key |
| name            | varchar       | not null      |
| userId          | integer       | foreign key, not null       |

        * userId references Users table

# PlaylistSongs Table
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key |
| playlistId      | integer       | foreign key, not null      |
| songId          | integer       | foreign key, not null       |

        * playlistId references Playlists table
        * songId references Songs table