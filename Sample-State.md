## Top Level State Shape
```js
{
	entities: {
		users: {
                    1: {
                        id: 1,
                        username: "sampleUser"
                    }
                },
		servers: {
                    1: {
                        id: 1,
                        name: "sampleServer",
                        owner: 1
                    }
                },
		groups: {
                    1: {
                        id: 1,
                        name: "sampleGroup",
                        owner: 1
                    }
                },
                channels: {
                    1: {
                        id: 1,
                        name: "sampleChannel",
                        server: 1,
                        topic: "sampleChannel's topic"
                    }
                },
		messages: {
                    1: {
                        id: 1
                        content: "Hello World!",
                        owner: 1
                    }
                },
		userServers: {
                    1: {
                        id: 1
                        serverId: 1,
                        userId: 1
                    }
                },
		userGroups: {
                    1: {
                        id: 1
                        groupId: 1,
                        userId: 1
                    }
                },

	},
	session: {
		currentUser: 1
	},
	ui: {
		modalOpen: true / false
	},
	errors: {
		userErrors: ["Cannot have a blank username"],
		sessionErrors: ["Cannot send an empty messages"]
	}
}
```