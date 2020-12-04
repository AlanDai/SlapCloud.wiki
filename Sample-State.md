```js
{
  entities: {
    slaps: {
      1: {
        id: 1,
        uploaderId: 3,
        name: "Feather",
        description: "the good stuff",
        slapUrl: http:audio_file_url.com/302
      }
    },
    users: {
      3: {
        id: 3,
        username: "alanslapper",
        email: "alanslaps@slapmail.com",
        bio: "uploading songs i like and maybe (probably not) made",
        location: "San Francisco, USA",
        displayName: "Slaplan",
        imgUrl: http:image_url.com/302
      }
    },
    albums: {
      2: {
        id: 2,
        authorId: 3,
        title: "Modal Soul",
        description: "the late Nujabes' masterwork",
        songIds: [1],
        createdAt: "2019-03-19T07:22Z",
        updatedAt: "2020-11-10T01:53Z"
      }
    },
    playlists: {
      1: {
        id: 1,
        authorId: 3,
        title: "lofi playlist #1",
        songIds: [1],
        createdAt: "2019-03-19T07:22Z",
        updatedAt: "2020-11-10T01:53Z"
      }
    },
    comments: {
      1: {
        id: 1,
        commenterId: 3,
        songId: 1
        parentId: NULL,
        body: "this part makes me very happy",
        createdAt: "2019-03-19T07:22Z",
        updatedAt: "2020-11-10T01:53Z"
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Slap title can't be blank."],
  },
  session: { currentUserId: 3 }
}
```