---
# Briskbnb Routes

## Frontend Routes
+ `/login` - user login (form)
+ `/signup` - user signup (form)
+ `/frontpage` - homepage / locations index
+ `/homes` - home index
+ `/homes/:homeId` - home show / bookings (form) / reviews
+ `/trips` - trip index

---

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `sessions`
+ `POST /api/session` - create a new session (login / sign up)
+ `DELETE /api/session` - destroy an existing session (logout)

### `reviews`
+ `POST /api/reviews` - creates a review
+ `PATCH /api/reviews` - edits a review
+ `DELETE /api/reviews` - destroys a review

### `locations`
+ `GET /api/locations` - locations index (shown on homepage)

### `homes`
+ `GET /api/homes` - homes index
+ `GET /api/homes/:id` - shows specific home information / bookings form / reviews

### `bookings`
+ `POST /api/bookings` - creates a booking
+ `PATCH /api/bookings` - updates a booking
+ `DELETE /api/bookings` - destroys a booking

### `trips`
+ `GET /api/trips` - trips index