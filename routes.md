# Routes

## HTML

`GET /StaticPagesController#root`

## API Endpoints

### `users`

* `GET /api/users` - returns the user information for the User Search feature
* `POST /api/users` - sign up
* `PATCH /api/users/:id` - edit user's profile

### `session`

* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `events`

* `GET /api/events` - returns relevant events (filtered by data/params)
* `GET /api/events/:id` - returns event
* `POST /api/events` - creates an event
* `PATCH /api/events/:id` - edit an event
* `DELETE /api/events/:id` - remove an event

### `tickets`

* `POST /api/tickets` - create a ticket
* `PATCH /api/tickets/:id` - edit a ticket
* `DELETE /api/tickets/:id` - remove a ticket

### `orders`

* `POST /api/orders` - create a ticket
* `PATCH /api/orders/:id` - edit a ticket
* `DELETE /api/orders/:id` - remove a ticket

### `categories`

* `GET /api/categories/:name` - returns all categories

## Frontend Routes

* `/` - search form + event list, landing page
* `/login`
* `/signup`
* `/dashboard` - user's dashboard, show all saved & organized items, only for logged in user
* `/events/new` - create a new event
* `/events/:eventId` - show an event
* `/events/:eventId/edit` - update an event
* `/search/` - show search results
