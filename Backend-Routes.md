## HTML
* `GET /` `StatiPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns the user information for current user or selected user
* `POST /api/users` -sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - sign up

### `messages`
* `GET /api/messages` - returns relevant messages (filtered by `data`/`params`)
* `POST /api/messages` - sends a new message
* `PATCH /api/messages` - edits a message
* `DELETE /api/messages` - deletes a message

### `workspaces`
* `GET /api/workspaces` - returns a specific users workspaces (filtered by `data`/`params`)
* `POST /api/workspaces` - creates a workspace
* `PATCH /api/workspace` - modifies a workspace
* `DELETE /api/workspace` - deletes a workspace

### `channel_dms`
* `GET /api/channel_dms` - returns a specific user's workspace's threads (filtered by `data`/`params`)
* `POST /api/channel_dms` - creates a thread
* `DELETE /api/channel_dms` - deletes a thread