# Database Schema 

## `users`
| **`column_name`**     | **`data_type`** | **`details`**                       |
|-----------------|-----------|-------------------------------|
| id              | integer   | not null, primary key         |
| username        | string    | not null, indexed, uniqueness |
| email           | string    | not null, indexed, uniqueness |
| password_digest | string    | not null                      |
| session_token   | string    | not null, indexed, uniqueness |
| created_at      | datetime  | not null                      |
| updated_at      | datetime  | not null                      |

* `user` has_many `songs`
* `user` has_many user comments (`user_comment_id`)


## `songs`
| **`column_name`** | **`data_type`** | **`details`**               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| description | string    | not null              |
| `artist_id`   | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `song` belongs_to user (`artist_id`)
* `song` has_many song comments (`song_comment_id`)



## `comments`
| **`column_name`**     | **`data_type`** | **`details`**               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| body            | text      | not null              |
| `song_comment_id` | integer   | not null, foreign key |
| `user_comment_id` | integer   | not null, foreign key |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

* `comment` belongs_to song (`song_comment_id`)
* `comment` belongs_to user (`user_comment_id`)

 ## `likes`
| **`column_name`** | **`data_type`** | **`details`**               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| `liker_id`    | integer   | not null, foreign key |
| `song_id`     | integer   | not null, foreign key |

* foreign key `liker_id` points to a `user`
* foreign key `song_id` points to a `song`