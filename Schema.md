## `users`
| column name  | data type | details |
| ------------- | ------------- | -------------|
| id  | integer  | not null, primary key
| email | string  | not null, indexed, unique
| first_name | string  | not null
| last_name | string  | not null
| password_digest | string  | not null
| session_token | string  | not null, indexed, unique
| created_at | datetime  | not null
| updated_at | datetime  | not null
* has_many listings
* has_many bookings
* has_many reviews

# `listings`
| column name  | data type | details |
| ------------- | ------------- | -------------|
| id  | integer  | not null, primary key
| title  | string  | not null
| description  | string  | not null
| street_address  | string  | not null
| city  | string  | not null
| price  | float  | not null
| latitude  | float  | not null
| longitude  | float  | not null
| num_beds  | float  | not null
| num_baths  | float  | not null
| property_type  | string  | not null
| host_id  | integer  | not null, indexed, foreign key
| created_at  | datetime  | not null
| updated_at  | datetime  | not null

* belongs_to user
* has_many reviews


# `bookings`
| column name  | data type | details |
| ------------- | ------------- | -------------|
| id  | integer  | not null, primary key
| start_date  | datetime  | not null
| end_date  | datetime  | not null
| num_guests  | integer  | not null
| guest_id  | integer  | not null, indexed, foreign key
| listing_id  | integer  | not null, index, foreign key
| price  | float  | not null
| created_at  | datetime  | not null
| updated_at  | datetime  | not null

* belongs_to a user
* belongs_to a listing 

# `reviews`
| column name  | data type | details |
| ------------- | ------------- | -------------|
| id  | integer  | not null, primary key
| body  | textarea  | not null
| reviewer_id  | integer  | not null, indexed, foreign key
| listing_id  | integer  | not null, indexed, foreign key
| avg rating  | float  | not null
| cleanliness  | float  | not null
| accuracy  | float  | not null
| communication  | float  | not null
| location  | float  | not null
| comment  | string  | not null
| created_at  | datetime  | not null
| updated_at  | datetime  | not null

* belongs_to a user 
* belongs_to a listing

