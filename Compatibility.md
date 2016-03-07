
###  Supported Subsonic API version:

| ENDPOINT               | PROGRESS    |  NOTES |
|------------------------|:-----------:|--------|
| _SYSTEM_              |||
| `ping`                 | 100%       | |
| `getLicense`           | 100%       | Always valid ;) |    
| |||
| _BROWSING_            |||
| `getMusicFolders`      | 100%       | Hardcoded to just one, configured in `app.conf` |
| `getIndexes`           | 75%        | Missing Shortcuts |
| `getMusicDirectory`    | 100%       | |
| |||
| _ALBUM/SONGS LISTS_   |||
| `getAlbumList`         | v1.2.0     | Missing `random` type |
| |||
| _MEDIA RETRIEVAL_     |||
| `stream`               | v1.2.0 50% | Random errors when downsampling |
| `download`             | 100%       | |
| `getCoverArt`          | 75%        | Missing `size` parameter |
| |||
| _USER MANAGEMENT_     |||
| `getUser`              | 10%        | Hardcoded all roles, ignores `username` parameter|

