Welcome to the soundcloud-project wiki!
* Clone: SoundCloud
* Project: SoundCloud Clone
* Features: Songs Full CRUD, Music Player, Comments
* ScoreCard: https://docs.google.com/spreadsheets/d/1wY6tCe-TKUfc4DDcvz3eRDehmXIbnVDqCipE1VzN4PQ/edit?usp=sharing
* Github: https://github.com/Brian8771/soundcloud-project
* DB Schema: https://dbdiagram.io/d/62a9fe639921fe2a96125a57
* Live Site: https://soundcloudclone1.herokuapp.com/ (Haven't deployed front end into it yet. Will update once I deploy)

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
