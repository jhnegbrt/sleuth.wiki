```javascript

{
  entities: {
    messages: {
      1: {
        id: 1,
        parentCommentId: 2,
        conent: "this is a message",
        senderId: 1,
        createdAt: "insert date_time"
        channelDmsId: 1
      }
    },
    users: {
      1: {
        id: 1,
        sessionToken: "sessiontokenstring",
        email: "xx@xx.com",
      }
    workspaces: {
      1: {
        id: 1,
        name: "workspacename",
      }
    }
    usersWorkspace: {
      1: {
        usersId: 1,
        workspaceId: 1,
        username: "username"
      }
    }
    channelDms: {
      1: {
        id: 1,
        channel: "true",
        title: "channeltitle",
        latest_activity: "datetime"
      }
    }
    usersChannelDms: {
      1: {
        usersId: 1,
        channelDmsId: 1,
      }
    }
    }
  }
  session: {
    currentUser: 1,
    currentWorkspace: 1
  }
  ui: {
    userModal: true,
  }
  errors: {
    userErrors: [],
    sessionErrors: [],
    workspaceErrors: [],
    channelDmErrors: [],
    messageErrors: []
   }
}

```