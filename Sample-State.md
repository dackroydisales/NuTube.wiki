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