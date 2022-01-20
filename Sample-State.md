```js
{
	entities: {
		users: {
			5: {
				id: 5, // currentUser
				handle: 'NewUser#0001',
				email: 'NewEmail@bmail.com',
				avatar: 'website.com/default_egg.png',
				status: 'away'
			},
			22: { // user in shared channel
				id: 22,
				handle: 'FriendOfNewUser#9999',
				avatar: 'website.com/default_egg_green.png',
				status: 'online'
			},
			27: { // user in dm
				id: 27,
				handle: 'NotUrFrieND#2909',
				avatar: 'website.com/default_egg_rainbow.png',
				status: 'busy'
			}
		},
		friendships: {
			1488: { // friendship of currentUser
				id: 1488,
				userId: 5,
				friendId: 27
			}
		},
		servers: { // servers currentUser is in
			22: {
				id: 22,
				ownerId: 5,
				serverName: 'NewUserBestUser',
				image: 'website.com/default_egg.png',
				public: false
			}, 
			38: {
				id: 38,
				ownerId: 39,
				serverName: 'We love AA',
				image: 'website.com/aaopen.png',
				public: true
			}
		},
        channels: {
	        909: {
		        id: 909,
	        }, 
	        128: {
		        id: 128,
	        }, 
	        217 {
		        id: 217,
	        }
        },
        memberships: {
        },
        messages: {
        },
        dms: {
        }
	},
    ui: {
		modal: 
	},
    session: { // logged in user stored here
		currentUserId: 5
	},
	errors: { // errors stored here
		sessionErrors: ['Invalid credentials'] // session errors stored in this array
	}
}
```