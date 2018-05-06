# Schema Information

## users
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
username        | string    | not null, indexed, unique
password_digest | string    | not null
session_token   | string    | not null, indexed, unique

## reviews
column name | data type | details
------------|-----------|-----------------------
id          | integer   | not null, primary key
body        | string    | not null, default: ""
rating      | integer   | not null
user_id     | integer   | not null, foreign key (references users), indexed
home_id     | integer   | not null, foreign key (references homes), indexed


## locations
column name | data type | details
------------|-----------|-----------------------
id | integer | not null, primary key
lat| float | not null
lng| float | not null
picture_url | string

## homes
column name | data type | details
------------|-----------|-----------------------
id | integer | not null, primary key
lat| float | not null
lng| float | not null
picture_url | string
location_id | integer | not null, foreign key (references locations), indexed
user_id | integer | not null, foreign key (references locations), indexed

## bookings
column name | data type | details
------------|-----------|-----------------------
id | integer | not null, primary key
home_id | integer | not null, foreign key (references locations), indexed
user_id | integer | not null, foreign key (references locations), indexed