
###  Supported Subsonic API endpoints

This is an (almost) up to date list of all endpoints implemented by GoSonic. As noted in the "Notes" column,
some of them have some sort of limitation, usually because it is incomplete or because of a functionality 
not supported by iTunes. Also keep in mind these differences between iTunes+GoSonic and Subsonic:

* iTunes doesn't support rating artists (stars or loved)
* iTunes is a single user app, so ratings and stars are always the same for all users 
* Right now, GoSonic only works with a single iTunes library
* GoSonic tries to mark songs as skipped, if your client properly uses the 
 `submission` param for `scrobble` (DSub does)
* GoSonic does not mark the song as played by calls to `stream`, only when 
 `scrobble` is called with `submission=true`
* It can take up to 1 minute for media annotation and playlists calls to be reflected 
 in other endpoint calls 
* Low priority features: MultiUser, Jukebox, Sharing, Chat, Podcasts, Video, Bookmarks, Internet Radio. 
 That being said, this list is in priority order ;) 


| ENDPOINT               | PROGRESS    |  NOTES |
|------------------------|:-----------:|--------|
| _SYSTEM_              |||
| `ping`                 | 1.14.0      | |
| `getLicense`           | 1.14.0      | Always valid ;) |    
| |||
| _BROWSING_            |||
| `getMusicFolders`      | 1.14.0      | Hardcoded to just one, configured in `app.conf` |
| `getIndexes`           | 1.9.0       | Doesn't support shortcuts |
| `getMusicDirectory`    | 1.4.0       | |
| |||
| _ALBUM/SONGS LISTS_   |||
| `getAlbumList`         | 1.9.0       | |
| `getStarred`           | 1.8.0       | Don't return any artists, as iTunes does not support starred (loved) artists |
| `getNowPlaying`        | 1.14.0      | |
| |||
| _SEARCHING_           |||
| `search2`              | 1.4.0       | |
| |||
| _PLAYLISTS_           |||
| `getPlaylists`         | 1.7.0       | |
| `getPlaylist`          | 1.7.0       | |
| `createPlaylist`       | 1.14.0      | Cannot be used to update playlist |
| `updatePlaylist`       | 1.14.0      | Ignores `comment` and `public` parameter, cannot add or remove songs to a smart playlist |
| `deletePlaylist`       | 1.14.0      | |
| |||
| _MEDIA RETRIEVAL_     |||
| `stream`               | 1.5.0       | Returns wrong content-length when downsampling |
| `download`             | 1.14.0      | |
| `getCoverArt`          | 1.14.0      | Only gets embedded artwork |
| `getAvatar`            | 1.14.0      | Always returns the same image |
| |||
| _MEDIA ANNOTATION_    |||
| `star`                 | 1.14.0      | Doesn't work with artists. No ID3 support |
| `unstar`               | 1.14.0      | Doesn't work with artists. No ID3 support |
| `setRating`            | 1.14.0      | Doesn't work with artists |
| `scrobble`             | 1.14.0      | No Last.FM support yet. On submit, will open iTunes, if it is closed |
| |||
| _USER MANAGEMENT_     |||
| `getUser`              | 1.14.0      | Hardcoded all roles, ignores `username` parameter|
