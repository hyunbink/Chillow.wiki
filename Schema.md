# Postgres Database Schema

## Users

| Column Name       | Data Type | Details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `email, unique: true`
* index on `session_token, unique: true`
* has many `favorites`
* has many `listings`

## Listings

| Column Name     | Data Type | Details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `type`          | string    | not null, indexed              |
| `address`       | string    | not null, indexed, unique      |
| `city`          | string    | not null, indexed              |
| `zip_code`      | integer   | not null, indexed              |
| `state`         | string    | not null, indexed              |
| `latitude`      | float     | not null, indexed              |
| `longitude`     | float     | not null, indexed              |
| `sqft`          | integer   | not null, indexed              |
| `beds`          | integer   | not null, indexed              |
| `baths`         | integer   | not null, indexed              |
| `rent-price`    | integer   | not null, indexed              |
| `sale-price`    | integer   | not null, indexed              |
| `date_available`| date      | not null, indexed              |
| `lease_length`  | integer   | not null, indexed              |
| `sale`          | boolean   | not null                       |
| `rent`          | boolean   | not null                       |
| `owner_id`      | integer   | not null, indexed, foreign_key |
| `created_at`    | datetime  | not null                       |
| `updated_at`.   | datetime  | not null                       |

* index on `owner_id`, `type`, `state`, `sqft`, `bed`, `baths`, `price`, `date_available`, `city`, `zip_code`, `lease_length`
* index on `[latitude, longitude], unique: true` 
* `sale, default: false
* `owner_id` belongs_to `user`

## Favorites

| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_ids`   | integer   | indexed, foreign_key           |
| `listing_id` | integer   | indexed, foreign_key           |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index on `user_ids` and `listing_id`
* index on `[:home_id, :user_id], unique: true`
* `user_id` belongs_to `user`
* `listing_id` belongs_to `listing`
