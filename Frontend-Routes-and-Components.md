### Components

* `Root`
  * `App`
    * `ServerNavBar`
      * `Server`
    * `ProfileNavBar`
    * `< Main Component >`

### Frontend Routes

`/`
splash page

```auth routes```

* `/register`
  * registration page

* `/login`
  * login page

```protected routes```

* `/app`
  * loading page

* `/channels/@me`
  * home page containing: DMs, friend list, user settings

* `/channels/@me/:directMessageId`
  * DM show page containing: DM, DM nav, server nav, user nav

* `/channels/:serverId/:channelId`
   * channel show page containing: channel nav, server nav, user nav