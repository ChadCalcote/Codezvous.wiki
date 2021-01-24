# Schema for PostgresQL using SQLAlchemy ORM

## `Users`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, unique          |
| `email`           | string    | not null, unique          |
| `hashed_password` | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- unique constraint on `username`
- unique constraint on `email`
- SQLAlchemy `Groups` `relationship` via `Users_Groups` table
- SQLAlchemy `Events` `relationship` via `RSVPs` table
  
## `Groups`

| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `group_name`         | string    | not null, unique               |
| `description`        | text      | not null                       |
| `location`           | string    | not null                       |
| `leader_id`          | integer   | not null, foreign key          |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

- `leader_id` references `Users` table as a `foreign key`
- unique constraint on `group_name`
- SQLAlchemy `Users` `relationship` via `Users_Groups` table
  
## `Events`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `event_name`      | string    | not null, unique                |
| `description`     | text      | not null                       |
| `location`        | string    | not null                       |
| `group_id`        | integer   | not null, foreign key          |
| `start_time`      | datetime  | not null                       |
| `end_time`        | datetime  | not null                       |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `group_id` references `Groups` table as a `foreign key`
- unique constraint on `event_name`
- SQLAlchemy `Groups` `relationship`
- SQLAlchemy `Users` `relationship` via `RSVPs` table

> unique index on `[chirpId, userId]` will only not allow a chirp to be liked by
the same user more than once.

> We don't need a separate index for `chirpId` or `userId` because the index
on `[chirpId, userId]` adds it for us.
