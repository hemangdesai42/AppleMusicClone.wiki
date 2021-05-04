# Users Table
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key |
| name            | varchar       | not null      |
| username        | varchar       | not null, unique       |
| email           | email         | not null, unique      |
| password        | varchar       | not null       |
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
| songItself      | string       | not null, unique      |
| userId          | integer       | foreign key, nullable       |
| artistId        | integer       | foreign key, not null, unique       |
| albumId         | integer         | foreign key, nullable |
| length          | time       | not null       |
| releaseDate     | time       | not null       |

        * artistId references Artists table
        * albumId references Albums table
        * userId references Users table

# Albums Table
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key |
| name            | varchar       | not null      |
| userId          | integer       | foreign key, nullable       |
| artistId        | integer       | foreign key, nullable       |
| releaseDate     | time       | not null       |
| order           | integer       | nullable |

        * artistId references Artists table
        * userId references Users table

# Playlists Table
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key |
| name            | varchar       | not null      |
| userId          | integer       | foreign key, not null       |
| order           | integer       | nullable |

        * userId references Users table

# PlaylistSongs Table
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key |
| playlistId      | integer       | foreign key, not null      |
| songId          | integer       | foreign key, not null       |
| order           | integer       | nullable |

        * playlistId references Playlists table
        * songId references Songs table