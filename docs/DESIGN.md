# Design Decisions

## Why did you reference Songs in the Playlist instead of embedding them?
Songs are referenced using ObjectIds instead of being embedded to avoid data duplication and to maintain a single source of truth. Since the same song can appear in multiple playlists, referencing allows updates to a song’s data to be reflected everywhere without modifying multiple documents.

## Why did you reference the Artist in the Song model?
The Artist is referenced in the Song model to efficiently represent the relationship between songs and their creators. This approach avoids repeating artist data for every song and allows easy querying and population of artist information when needed.
