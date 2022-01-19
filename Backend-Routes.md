### ```HTML```

* ```GET``` ```StaticPagesController#root``` backend root page

### ```API```

```users```
* ```GET``` ```api/users/:id``` returns user's information
* ```POST``` ```api/users``` signs up user and returns user's information as current user
* ```PATCH``` ```api/users/:id``` updates user's information
* ```DELETE``` ```api/users/:id``` deletes user

```session```
* ```POST``` ```api/session``` logs in user and return current user's information
* ```DELETE``` ```api/session``` logs out user

```servers```
* ```GET``` ```api/servers``` returns all servers' names and information
* ```GET``` ```api/servers/:id``` returns all details about selected server
* ```POST``` ```api/servers``` creates new server
* ```PATCH``` ```api/servers/:id``` updates selected server
* ```DELETE``` ```api/servers/:id``` deletes server and associated memberships, channels, and messages

```channels```
* ```GET``` ```api/channels/:id``` returns a channel and its information
* ```POST``` ```api/channels``` creates a new channel
* ```PATCH``` ```api/channels/:id``` edits a channel's information
* ```DELETE``` ```api/channels/:id``` deletes a channel and all its messages

```memberships```
* ```POST``` ```api/memberships``` adds a member to a server
* ```DELETE``` ```api/memberships/:id``` removes a member from a server

```messages```
* ```POST``` ```api/messages``` sends a new message in either a direct message or a channel
* ```PATCH``` ```api/messages/:id``` updates selected message
* ```DELETE``` ```api/messages/:id``` deletes selected message

```direct_messages```
* ```POST``` ```api/direct_messages``` creates a direct message
* ```PATCH``` ```api/direct_messages/:id``` updates a selected direct message
* ```DELETE``` ```api/direct_messages/:id``` deletes a selected direct message