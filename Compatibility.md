
###  Supported Subsonic API version:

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
| `getAlbumList`         | 1.4.0       | |
| |||
| _SEARCHING_           |||
| `search2`              | 1.10.0      | |
| |||
| _PLAYLISTS_           |||
| `getPlaylists`         | 1.7.0       | |
| `getPlaylist`          | 1.7.0       | |
| |||
| _MEDIA RETRIEVAL_     |||
| `stream`               | 1.5.0       | Returns wrong content-length when downsampling |
| `download`             | 1.14.0      | |
| `getCoverArt`          | 1.14.0      | Only gets embedded artwork |
| |||
| _USER MANAGEMENT_     |||
| `getUser`              | 1.14.0      | Hardcoded all roles, ignores `username` parameter|
