```js
{
  entities: {
    slaps: {
      1: {
        id: 1,
        uploader_id: 3,
        path_url: "https://soundhosting.com/mp4/330329ds32dggc",
        name: "Feather",
        description: "the good stuff",
        num_listens: 20194,
        num_likes: 702,
        num_shares: 46
      }
    },
    users: {
      3: {
        id: 3,
        username: "alanslapper",
        email: "alanslaps@slapmail.com",
        bio: "uploading songs i like and maybe (probably not) made",
        location: "San Francisco, USA",
        display_name: "Slaplan"
      }
    },
    albums: {
      2: {
        id: 2,
        author_id: 3,
        title: "Modal Soul",
        description: "the late Nujabes' masterwork",
        song_ids: [1],
        num_likes: 1039
        num_shares: 258
      }
    },
    playlists: {
      1: {
        id: 1,
        author_id: 3,
        title: "lofi playlist #1",
        song_ids: [1],
        num_likes: 398
        num_shares: 51
      }
    },
    comments: {
      1: {
        id: 1,
        commenter_id: 3,
        song_id: 1
        parent_id: NULL,
        body: "this part makes me very happy"
      }
    }
  },
}
```