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

# Pictures
| column name           | data type | details                 |
|-----------------------|:---------:|-------------------------|
| `id`                    |  integer  | not null, primary key   |
| `title     `            |   string  | not null                |
| `description     `      |   string  | not null                |
|` author_id `            |   integer  | not null, foreign key, indexed, unique    |
| `equipment_or_material` |   string  |                         |
| `editors_choice   `    |  boolean  | not null, default false |
| `created_at   `         |  datetime | not null                |
| `updated_at`            |  datetime | not null                |

* `author_id` references users
* index on `author_id`

# Likes
| column name | data type | details          |
|-------------|:---------:|------------------|
| `id`        |  integer  | not null, primary key   |
| `liker_id `   |  integer  | not null, unique, foreign key |
| `picture_id `    |  integer  | not null, unique, foreign key |
|` created_at ` |  datetime | not null         |
| `updated_at`  |  datetime | not null         |

* `liker_id `references users
* `picture_id ` references pictures

# Comments
| column name | data type | details          |
|-------------|:---------:|------------------|
| `id`        |  integer  | not null, primary key   |
| `body   `     |   string  | not null         |
| `picture_id`     |  integer  | not null, unique, foreign key |
| `author_id`     |  integer  | not null, unique, foreign key |
| `created_at`  |  datetime | not null         |
| `updated_at`  |  datetime | not null         |

* `picture_id ` references pictures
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
| `picture_id `    |  integer  | not null, limit 20, foreign key |
| `created_at`  |  datetime | not null           |
| `updated_at`  |  datetime | not null           |

* `tag_id ` references tags
* `picture_id ` references pictures