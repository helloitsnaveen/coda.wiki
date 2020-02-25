# Database Schema 

## _`users`_
| **column_name**     | **data_type** | **details**                       |
|-----------------|-----------|-------------------------------|
| id              | integer   | not null, primary key         |
| username        | string    | not null, indexed, uniqueness |
| email           | string    | not null, indexed, uniqueness |
| password_digest | string    | not null                      |
| session_token   | string    | not null, indexed, uniqueness |
| created_at      | datetime  | not null                      |
| updated_at      | datetime  | not null                      |

* user has_many songs
* user has_many user_comments


## _`songs`_
| **column_name** | **data_type** | **details**               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| description | string    | not null              |
| artist_id   | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* song belongs_to user (artist_id)
* song has_many song_comments



## _`comments`_ 
| **column_name**     | **data_type** | **details**               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| body            | text      | not null              |
| song_comment_id | integer   | not null, foreign key |
| user_comment_id | integer   | not null, foreign key |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

* comment belongs_to song (song_comment_id)
* comment belongs_to user (user_comment_id)

 ## _`likes`_
| **column_name** | **data_type** | **details**               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| liker_id    | integer   | not null, foreign key |
| song_id     | integer   | not null, foreign key |

* foreign key __liker_id__ points to a user
* foreign key __song_id__ points to a song