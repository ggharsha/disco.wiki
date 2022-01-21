```js
{
    entities: {
		users: {
			5: { // currentUser
				id: 5, 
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
        	channels: { // channels of the servers currentUser is in
	        	909: {
		        	id: 909,
		        	serverId: 38,
		        	channelName: 'Alvin Fanclub'
	        	}, 
	        	128: {
		        	id: 128,
		        	serverId: 38,
		        	channelName: 'general'
	        	}, 
	        	217 {
		        	id: 217,
		        	serverId: 22,
		        	channelName: 'general'
	        	}
        	},
        	messages: { // messages in servers currentUser is in
	        	4323: {
		   		id: 4323,
		       		senderId: 677,
		  		repliedId: null,
		        	channelId: 217,
		        	body: "what's up"
	        	}, 
	        	5000: {
		        	id: 5000,
		        	senderId: 42,
		        	repliedId: 4323,
		        	channelId: 217,
		        	body: "nm"
	        	}
        	},
        	dms: { // DMs of currentUser
	        	2939: {
		        	id: 2939,
		        	senderId: 22,
		        	repliedId: null,
		        	body: 'can you help with the hw?'
	        	},
	        	4000: {
		        	id: 4000,
		        	senderId: 5,
		        	repliedId: 2939,
		        	body: 'no lol'
			}
		}
	},
    ui: {
		modal: '...'
	},
    session: { // logged in user stored here
		currentUserId: 5
	},
    errors: { // errors stored here
	sessionErrors: ['Invalid credentials'] // session errors stored in this array
	}
}
```