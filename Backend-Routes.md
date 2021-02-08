# HTML
* `GET /` `StaticPagesController#root`

# API ENDPOINTS (BACKEND)
### `users`
* `GET /api/users` `UsersController#index`
* `POST /api/users` `UsersController#create`
* `PATCH /api/users` `UsersController#update`

### `servers`
* `GET /api/servers` `ServersController#index`
* `POST /api/servers` `ServersController#create`
* `GET /api/servers/:server_id` `ServersController#show`
* `DELETE /api/servers/:server_id` `ServersController#destroy`
* `PATCH /api/servers/:server_id` `ServersController#update`
* `PUT /api/servers/:server_id` `ServersController#update`

### `channels`
* `POST /api/channels` `ChannelsController#create`
* `DELETE /api/channels` `ChannelsController#destroy`
* `PATCH /api/channels/:channel_id` `ChannelsController#update`
* `PUT /api/channels/:channel_id` `ChannelsController#update`

### `groups`
* `GET /api/groups` `GroupsController#index`
* `GET /api/groups/:group_id` `GroupsController#show`
* `POST /api/groups` `GroupsController#create`
* `DELETE /api/groups/:group_id` `GroupsController#destroy`

### `messages`
* `POST /api/messages` `MessagesController#create`
* `DELETE /api/messages` `MessagesController#destroy`
* `PATCH /api/messages` `MessagesController#update`
* `PUT /api/messages` `MessagesController#update`

### `session`
* `POST /api/session` `SessionsController#create`
* `DELETE /api/session` `SessionsController#destroy`