#  Users
| column name     | data type | details                   |
|-----------------|:---------:|---------------------------|
| `id`              |  integer  | not null, primary key     |
| `username `       |   string  | not null, indexed, unique |
| `email  `         |   string  | not null, indexed, unique |
| `password_digest` |   string  | not null                  |
| `session_token `  |   string  | not null, indexed, unique |
| `created_at `     | datetime  | not null                  |
| `updated_at`     | datetime  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

# Posts
| column name           | data type | details                 |
|-----------------------|:---------:|-------------------------|
| `id`                    |  integer  | not null, primary key   |
| `title     `            |   string  | not null                |
|` author_id `            |   string  | not null, foreign key    |
| `num_views  `           |  integer  | not null                |
| `equipment_or_material` |   string  |                         |
| `editor's choice   `    |  boolean  | not null, default false |
| `created_at   `         |  datetime | not null                |
| `updated_at`            |  datetime | not null                |

* `author_id` references users
* index on `author_id`

# Follows
| column name | data type | details          |
|-------------|:---------:|------------------|
| `id`        |  integer  | not null, primary key   |
| `follower_id` |  integer  | not null, unique, foreign key|
| `followed_user_id` |  integer  | not null, unique, foreign key |
| `created_at`  |  datetime | not null         |
| `updated_at ` |  datetime | not null         |

* `follower_id` references users
* `followed_user_id` references users

# Likes
| column name | data type | details          |
|-------------|:---------:|------------------|
| `id`        |  integer  | not null, primary key   |
| `liker_id `   |  integer  | not null, unique, foreign key |
| `post_id `    |  integer  | not null, unique, foreign key |
|` created_at ` |  datetime | not null         |
| `updated_at`  |  datetime | not null         |

* `liker_id `references users
* `post_id ` references posts

# Comments
| column name | data type | details          |
|-------------|:---------:|------------------|
| `id`        |  integer  | not null, primary key   |
| `body   `     |   string  | not null         |
| `post_id`     |  integer  | not null, unique, foreign key |
| `author_id`     |  integer  | not null, unique, foreign key |
| `created_at`  |  datetime | not null         |
| `updated_at`  |  datetime | not null         |

* `post_id ` references posts
* `author_id ` references users

# Tags
| column name | data type | details            |
|-------------|:---------:|--------------------|
| `id`        |  integer  | not null, primary key   |
| `body`        |   string  | not null, limit 20 |
| `created_at`  |  datetime | not null           |
| `updated_at`  |  datetime | not null           |

# Taggings
| column name | data type | details            |
|-------------|:---------:|--------------------|
| `id`        |  integer  | not null, primary key   |
| `tag_id `     |  integer  | not null, limit 20, foreign key |
| `post_id `    |  integer  | not null, limit 20, foreign key |
| `created_at`  |  datetime | not null           |
| `updated_at`  |  datetime | not null           |

* `tag_id ` references tags
* `post_id ` references posts