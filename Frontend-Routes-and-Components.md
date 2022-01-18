### Components

* `Root`
  * `App`
    * `ServerNavBar`
      * `Server`
    * `ProfileNavBar`
    * `< Main Component >`

### Frontend Routes

`/`
* splash page

`/register`
* registration page

`/login`
* login page

`/app`
* loading page

`/channels/@me`
* home page containing:
  * DMs
  * friend list

`/channels/@me/:directMessageId`
* DM show page

`/channels/:serverId/:channelId`
* channel show page
  * params contain server ID and channel ID