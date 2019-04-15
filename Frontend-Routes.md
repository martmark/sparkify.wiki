## Overview
+ `Root`
  - `App`
  - `NavBar`
  - `SideBar`
  - **Main component will go here**
  - `Footer`

## Routes
_The following routes, defined in App, will render as the main component._
#### User Auth
+ `/`
  - `Splash`
+ `/login`
  - `SessionForm`
+ `/signup`
  - `SessionForm`
#### Home (browse)
+ `/browse`
  - `BrowseNav`
+ `/browse/playlists`
  - `PlaylistIndex`
  - `PlaylistIndexItem`
+ `/browse/artists`
  - `ArtistIndex`
  - `ArtistIndexItem`
+ `/browse/albums`
  - `AlbumIndex`
  - `AlbumIndexItem`
#### Search
+ `/search`
  - `SearchBar`
+ `/search/:query`
  - `SearchIndex`
#### Library (collection)
+ `/collection`
  - `CollectionNav`
+ `/collection/playlists`
  - `PlaylistIndex`
  - `PlaylistIndexItem`
+ `/collection/artists`
  - `ArtistIndex`
  - `ArtistIndexItem`
+ `/collection/albums`
  - `AlbumIndex`
  - `AlbumIndexItem`
#### Playlists
+ `/playlists/:playlistId`
  - `PlaylistShow`
    * `SongIndex`
    * `SongIndexItem`
+ `/playlists/new`
  - `PlaylistForm`
+ `/playlists/:playlistId/edit`
  - `PlaylistForm`
#### Artists
+ `/artists/:artistId`
  - `ArtistShow`
    * `AlbumIndex`
    * `AlbumIndexItem`
    * `SongIndex`
    * `SongIndexItem`
+ `/artists/:artistId/about`
  - `ArtistBio`
#### Albums
+ `/albums/:albumId`
  - `AlbumShow`
    * `SongIndex`
    * `SongIndexItem`




[Home](https://github.com/martmark/sparkify/wiki)