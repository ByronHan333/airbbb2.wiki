# PostgreSQL Database Schema

## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

  - index on `email, unique: true`
  - index on `session_token, unique: true`

## `bookings`

| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `guest_id`     | bigint    | not null, indexed, foreign key |
| `listing_id`   | bigint    | not null, indexed, foreign key |
| `checkin_date` | datetime  | not null                       |
| `checkout_date`| datetime  | not null                       |
| `num_guests`   | integer   | not null                       |
| `total_cost`   | float     | not null                       |   
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

  - `guest_id` references `Users`
  - `listing_id` references `Listings`
  - index on `guest_id`
  - index on `listing_id`

## `listings`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `description` | string    | not null                       |
| `host_id`     | bigint    | not null, indexed, foreign key |
| `address`     | string    | not null                       |
| `latitute`    | float     | not null                       |
| `longitude`   | float     | not null                       |
| `price`       | integer   | not null                       |
| `num_beds`    | integer   | not null                       |
| `has_wifi`    | boolean   | not null                       |
| `has_ac`      | boolean   | not null                       |
| `created_at`  | datetime  | not_null                       |
| `updated_at`  | datetime  | not null                       |

  - `host_id` references `Users`
  - index on `host_id`
  - `listing` has a `rating`

## `reviews`

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `body`          | text      | not null                       |
| `rating`        | float     | not null                       |
| `guest_id`      | bigint    | not null, indexed, foreign key |
| `listing_id`    | bigint    | not null, indexed, foreign key |
| `cleanliness`   | integer   | not null                       |
| `communication` | integer   | not null                       |
| `check_in`      | integer   | not null                       |
| `accuracy`      | integer   | not null                       |
| `location`      | integer   | not null                       |
| `value`         | integer   | not null                       |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

  - `guest_id` references `Users`
  - `listing_id` references `Listings`
  - index on `guest_id`
  - index on `listing_id`
  - rating is an average out of 5 stars of `cleanliness, communication, check_in, accuracy, location` and `value`