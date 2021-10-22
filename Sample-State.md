```js
{
  entities: {
    users: {
      1: {
          id: 1,
          username: "sandwich",
          tag: 0001
      },
      2: {
          id: 2,
          username: "sunshinenim",
          tag: 9001
      },
      3: {
          id: 3,
          username: "gorilla",
          tag: 1997
      }
    },
    servers: {
      1: {
          id: 1,
          name: "One Brain One Cohort",
          ownerId: 1,
          (memebershipId?)
      },
      2: {
          id: 2,
          name: "True Study Buddies Come to FL",
          ownerId: 2,
          (membershipId?)
      }
    },
    channels: {
      1: {
          id: 1,
          name: "general",
          serverId: 1
      },
      2: {
          id: 2,
          name: "sandwich-shots",
          serverId: 2
      }
    },
    direct_messages: {
      1: {
          id: 1,
          name: "AAAA"
      },
      2: {
          id: 2,
          name: "sandwich"
      }
    },
    messages: {
      1: {
          id: 1,
          body: "a rice ball is a sandwich",
          userId: 1,
          messageType: "dm",
          messageId: 1,
          createdAt: "2021-10-22T07:45:19Z",
          updatedAt: "2021-10-22T07:45:19Z"
      },
      2: {
          id: 2,
          body: "yall can feel free to come over to my place",
          userId: 3,
          messageType: "channel",
          messageId: 1,
          createdAt: "2021-10-22T07:45:19Z",
          updatedAt: "2021-10-22T07:45:19Z"
      }
    }
  },
  ui: {
       loading: false,
       modal: false,
  },
  session: {
            currentUserId: 2
  },
  errors: {
           signUp: ["Username or password cannot be blank."],
           signUp: ["Password is too short, must be at least 8 characters."],
           login: ["Incorrect password or username."],
           server: ["Server name cannot be blank."]
  }
}
```