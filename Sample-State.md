```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'martin',
        playlistIds: [1, 5, 11, 16]
      },
      3: {
        id: 3,
        username: 'musiclover',
        playlistIds: [2, 3, 7]
      }
    },
    artists: {
      5: {
        id: 5,
        name: 'Sufjan Stevens',
        bio: 'Michigan-born, Brooklyn-based singer/songwriter',
        img_url: 'www.xyz.com',
        albumIds: [15, 28, 104],
        songIds: [64, 65, 66, 67, 68, 69, 70, 211, 212, 213, 214]
      },
      52: {
        id: 52,
        name: 'Salt-n-Pepa',
        bio: 'Female hip-hop supergroup',
        img_url: 'www.abc.com',
        albumIds: [18, 149],
        songIds: [102, 103, 104, 105, 298, 299, 300, 301]
      }
    },
    albums: {
      15: {
        id: 15,
        title: 'Greeting From Michigan: The Great Lakes State',
        artist_id: 5,
        genre: 'Alternative',
        year: 2003,
        songIds: [64, 65, 66, 67, 68, 69, 70],
        img_url: 'www.albumcover.com'
      },
      18: {
        id: 18,
        title: 'Very Necessary',
        artist_id: 52,
        genre: 'Hip Hop',
        year: 1993,
        songIds: [102, 103, 104, 105],
        img_url: 'www.gettyimages.com'
      }
    },
    songs: {
      66: {
        id: 66,
        title: 'The Upper Peninsula',
        artist_id: 5,
        album_id: 15,
        duration: '3:23',
        song_url: 'www.songrepository.com/133'
      },
      103: {
        id: 103,
        title: 'Whatta Man',
        artist_id: 52,
        album_id: 18,
        duration: '5:08',
        song_url: 'www.songrepository.com/242'
      }
    },
    playlists: {
      1: {
        id: 1,
        title: 'Chill Music',
        description: 'Music for studying',
        user_id: 1,
        songIds: [3, 53, 55, 104, 293, 321]
      },
      83: {
        id: 83,
        title: 'Party Playlist',
        description: 'Go-to playlist for turnin up',
        user_id: 23,
        songIds: [28, 32, 148, 236]
      }
    }
  },
  session: {
    currentUserId: 1
  },
  ui: {
    loading: true/false,
    currentSong: 103,
    shuffleOn: true/false,
    repeatOn: true/false
  },
  errors: {
    userErrors: ['Password must be 6 characters'],
    sessionErrors: ['Incorrect username and/or password'],
    playlistErrors: ['Title cannot be blank']
  }
}
```
[Home](https://github.com/martmark/sparkify/wiki)