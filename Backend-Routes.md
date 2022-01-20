### ```HTML```

* ```GET``` ```StaticPagesController#root``` backend root page

### ```API```

```users```
* ```GET``` ```api/users/:user_id``` returns user's information
* ```POST``` ```api/users``` signs up user and returns user's information as current user
* ```PATCH``` ```api/users/:user_id``` updates user's information
* ```DELETE``` ```api/users/:user_id``` deletes user

```session```
* ```POST``` ```api/session``` logs in user and return current user's information
* ```DELETE``` ```api/session``` logs out user

```servers```
* ```GET``` ```api/servers``` returns all servers' names and information
* ```GET``` ```api/servers/:server_id``` returns all details about selected server
* ```POST``` ```api/servers``` creates new server
* ```PATCH``` ```api/servers/:server_id``` updates selected server
* ```DELETE``` ```api/servers/:server_id``` deletes server and associated memberships, channels, and messages

```channels```
* ```GET``` ```api/channels/:channel_id``` returns a channel and its information
* ```POST``` ```api/channels``` creates a new channel
* ```PATCH``` ```api/channels/:channel_id``` edits a channel's information
* ```DELETE``` ```api/channels/:channel_id``` deletes a channel and all its messages

```memberships```
* ```POST``` ```api/memberships``` adds a member to a server
* ```DELETE``` ```api/memberships/:membership_id``` removes a member from a server

```messages```
* ```POST``` ```api/messages``` sends a new message in either a direct message or a channel
* ```PATCH``` ```api/messages/:message_id``` updates selected message
* ```DELETE``` ```api/messages/:message_id``` deletes selected message