# HTML
* `GET /` `StaticPagesController#root`

# API ENDPOINTS (BACKEND)
### `users`
* `POST /api/users` `UsersController#create` - Create a new user
* `PATCH /api/users` `UsersController#update` - Update a user's username/password

### `servers`
* `GET /api/users/:user_id/servers` `ServersController#index` - Get a user's server list
* `POST /api/servers` `ServersController#create` - Create a new server
* `GET /api/servers/:id` `ServersController#show` - Get a server's channels
* `DELETE /api/servers/:id` `ServersController#destroy` - Delete a server
* `PATCH /api/servers/:id` `ServersController#update`- Update a server's name
* `PUT /api/servers/:id` `ServersController#update`

### `channels`
* `POST /api/channels` `ChannelsController#create` - Create a new channel
* `DELETE /api/channels` `ChannelsController#destroy` - Delete a channel
* `PATCH /api/channels/:channel_id` `ChannelsController#update` - Update a channel's name/topic
* `PUT /api/channels/:channel_id` `ChannelsController#update`

### `groups`
* `GET /api/users/:user_id/groups` `GroupsController#index` - Get all of a user's groups
* `GET /api/groups/:group_id` `GroupsController#show` - Get a group's information
* `POST /api/groups` `GroupsController#create` - Create a new group
* `DELETE /api/groups/:group_id` `GroupsController#destroy` - Delete a group

### `messages`
* `POST /api/messages` `MessagesController#create` - create a message
* `DELETE /api/messages` `MessagesController#destroy`- delete a message
* `PATCH /api/messages` `MessagesController#update`- edit a message
* `PUT /api/messages` `MessagesController#update`

### `session`
* `POST /api/session` `SessionsController#create` - login
* `DELETE /api/session` `SessionsController#destroy` - logout

### `user_servers`
* `POST /api/user_servers` `UserServersController#create` - Join a server
* `DELETE /api/user_servers/:id` `UserServersController#destroy` - Leave a server

### `user_groups`
* `POST /api/user_groups` `UserGroupsController#create` - Join a group
* `DELETE /api/user_groups/:id` `UserGroupsController#destroy` - Leave a group