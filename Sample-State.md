```js
{
  entities: {
    slaps: {
      1: {
        id: 1,
        uploader_id: 3,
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
        display_name: "Slaplan",
        imgUrl: http:image_url.com/302
      }
    },
    albums: {
      2: {
        id: 2,
        author_id: 3,
        title: "Modal Soul",
        description: "the late Nujabes' masterwork",
        song_ids: [1],
        created_at: "2019-03-19T07:22Z",
        updated_at: "2020-11-10T01:53Z"
      }
    },
    playlists: {
      1: {
        id: 1,
        author_id: 3,
        title: "lofi playlist #1",
        song_ids: [1],
        created_at: "2019-03-19T07:22Z",
        updated_at: "2020-11-10T01:53Z"
      }
    },
    comments: {
      1: {
        id: 1,
        commenter_id: 3,
        song_id: 1
        parent_id: NULL,
        body: "this part makes me very happy",
        created_at: "2019-03-19T07:22Z",
        updated_at: "2020-11-10T01:53Z"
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