```js

{
  entities: {
    videos: {
      1: {
        id: 1,
        title: "Rick Astley - Never Gonna Give You Up",
        uploaderId: 25,
      },
      2: {
        id: 2,
        title: "Ghostbusters Stay Puft Man",
        uploaderId: 11,
      },
      3: {
        id: 3,
        body: "history of the entire world, i guess",
        uploaderId: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "GooTuber",      
      },
      25: {
        id: 25,
        username: "RickRoller",
        imgUrl: "https://i.ytimg.com/vi/oHg5SJYRHA0/hqdefault.jpg"
      }
    },
    comments: {
      1: {
        id: 1,
        user_id: 25,
        video_id: 2,
        comment_txt: "This isn't funny"
      },
      2: {
        id: 2,
        user_id: 11,
        video_id: 2,
        comment_txt: "Dr. Raymond Stantz: I couldn't help it. It just popped in there. Dr. Peter Venkman: [angrily] What? WHAT "just popped in there?" Dr. Raymond Stantz: I... I... I tried to think... Dr. Egon Spengler: LOOK!"
      },

    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    videoForm: ["Please fill out all fields", "Video title taken! Please create a new title"],
  },
  session: { currentUserId: 11 }
}

```