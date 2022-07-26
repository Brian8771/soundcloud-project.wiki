Welcome to the soundcloud-project wiki!
* DB Schema: https://dbdiagram.io/d/62a9fe639921fe2a96125a57
* Live Site: https://soundcloudclone1.herokuapp.com/

## SoundCloud Store Shape:
```js
store = {
    session: {},
    songDetail: {
        songId: {
                songData,
                user: {userData of author},
                album: {
                    albumData,
                    user: {userData of author}
                }
                comments: {
                    commentId: {
                            commentData,
                            user: {userData of author}
                    },
                    optionalOrderedList: []
                }
        }
    },
    allAlbums: {
        albumId: {
            albumData,
            user: {userData of author}
        },
        optionalOrderedList: []
    }
}
```
