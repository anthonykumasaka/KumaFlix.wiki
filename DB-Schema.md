## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`email  `      | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`created_at`   | datetime    | not null
`updated_at`   | datetime    | not null
- user has many profiles
## `movies`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`title  `      | string    | not null, indexed, unique
`description  `      | text    | not null
`year` | integer    | not null
`genre`   | string    | not null
`created_at`   | datetime    | not null
`updated_at`   | datetime    | not null

## `profiles`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`Username `             | string   | not null
`user_id  `      | integer    | not null, foreign key, indexed
`created_at`   | datetime    | not null
`updated_at`   | datetime    | not null

- profiles belongs to users
- profiles have one lists

## `lists`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`movie_id `             | integer   | not null, foreign key, indexed
`profile_id  `      | integer    | not null, foreign key, indexed
`created_at`   | datetime    | not null
`updated_at`   | datetime    | not null
- profile_id references profiles
- lists belong to Movies and Profiles
- index on [movie_id, list_id], unique
- joins table