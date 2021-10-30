## HTML

* `GET /` `StaticPagesController#Root`

## API Endpoints

### `users`

* `GET /api/users/:id` - returns the user's information
* `POST /api/users` - sign up and create new user

### `session`

* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `friends`

* `GET /api/friends/:id` - returns user's friends
* `POST /api/friends` - adds friend
* `DELETE /api/friends/:id` - delete friend

### `direct_messages`

* `GET /api/direct_messages/:id` - returns direct message conversation
* `POST /api/direct_messages` - creates a new direct message conversation
* `PATCH /api/direct_messages/:id` - edits direct message conversation
* `DELETE /api/direct_messages/:id` - delete direct message conversation

### `servers`

* `GET /api/servers/:id` - returns server
* `POST /api/servers` - creates a new server
* `PATCH /api/servers/:id` - edits server information
* `DELETE /api/servers/:id` - delete server

### `channels`

* `GET /api/servers/:id/channels` - returns all channels within a server
* `GET /api/channels/:id` - returns channel
* `POST /api/channels` - creates a new channel
* `PATCH /api/channels/:id` - edits channel information
* `DELETE /api/channels/:id` - delete channel

### `messages`

* `GET /api/direct_messages/:id/messages` - returns all messages within a direct message conversation
* `GET /api/channels/:id/messages` - returns all messages within a channel
* `GET /api/messages/:id` - returns specific message
* `POST /api/messages` - creates a new message
* `PATCH /api/messages/:id` - edits message
* `DELETE /api/messages/:id` - delete message