# Schema Information

## users
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
fname           | string    | not null
lname           | string    | not null
password_digest | string    | not null
session_token   | string    | not null, indexed, unique
e_mail          | string    | not null, indexed, unique

## reviews
column name | data type | details
------------|-----------|-----------------------
id          | integer   | not null, primary key
body        | string    | not null, default: ""
rating      | integer   | not null
user_id     | integer   | not null, foreign key (references users), indexed
home_id     | integer   | not null, foreign key (references homes), indexed
created_on  | datetime | not null
updated_on  | datetime | not null



## locations
column name | data type | details
------------|-----------|-----------------------
id | integer | not null, primary key
lat| float | not null
lng| float | not null

## homes
column name | data type | details
------------|-----------|-----------------------
id | integer | not null, primary key
lat| float | not null
lng| float | not null
location_id | integer | not null, foreign key (references locations), indexed
user_id | integer | not null, foreign key (references users), indexed

## bookings
column name | data type | details
------------|-----------|-----------------------
id | integer | not null, primary key
home_id | integer | not null, foreign key (references homes), indexed
user_id | integer | not null, foreign key (references users), indexed
start_date | datetime | not null
end_date | datetime | not null
created_on | datetime | not null
updated_on | datetime | not null

## trips
column name | data type | details
------------|-----------|-----------------------
id | integer | not null, primary key
booking_id | integer | not null, foreign key (references homes & users, through bookings), indexed