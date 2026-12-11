# UML Class Diagram

Diagram last updated: 2026-12-10

Page last updated: 2026-12-10

![AuxShare UML class diagram and related diagrams](diagrams/class-diagram.png)

Source file: [diagrams/class-diagram.vsdx](diagrams/class-diagram.vsdx),
exported from Lucidchart in Visio format. The original is in
[Lucidchart](https://lucid.app/lucidchart/528bbb7c-6a65-4f56-8128-7bf6bd559765).

The export is our whole Lucidchart page, so the PNG holds more than the class
diagram. The class diagram is the block titled "AuxShare UML class diagram"
near the top middle. The "Database Diagram" sits to its right. The rest of
the page has our TE4 architecture and Observer diagrams, the UI storyboard,
and the TE6 sequence diagrams that also appear in the main README.

## What the diagram shows

The class diagram has nine classes. `User` is in the middle, and every other
class hangs off it. All of them except `ListeningStats` are marked
`<<Persistent>>`.

- `User` has an id, username, email, password hash and creation date, with
  methods to update the profile, change the username or password, create a
  playlist and get the account age.
- A user has many `BlockedUsers` entries (blocker and blocked user, with
  methods to get, add to and remove from the block list).
- A user has many `Friendship` entries. Each one has a requester, a
  recipient, a status of pending, accepted or denied, and a creation date.
- A user has many `ListeningHistory` entries, each holding a list of songs
  with timestamps and a listening time. Each history has one
  `ListeningStats`, which returns top artists, top songs, favorite genre, and
  history and listening time by week, month or year.
- A user has one `MusicPlayer` (volume, duration, current time, lyrics,
  current song, play state, play/pause and volume methods). The player plays
  many `Song`s.
- A user creates many `Playlist`s. A playlist has a name, description and
  list of songs, with methods to add and remove songs, and contains many
  `Song`s.
- A user has one `TasteProfile` with a current mood.
- `Song` has a title, artist, album, genre and external link, with methods to
  view metadata and open the song on another platform.

The database diagram next to it has 11 tables: User, Tracks, Playlists,
Playlist_Tracks, Friend, Blocked, Listening_Hist, Collections,
Collection_Tracks, Saved_Collections and User_Track_Preferences.

## How it maps to the code

The code has no classes. It is JavaScript modules, React function components
and Supabase tables, so the class diagram works as a domain model. This is
where each class ended up:

| Class | Where it lives in the code |
| --- | --- |
| `User` | A Supabase Auth account plus a row in the `users` table (`user_id`, `user_name`). Sign up and sign in are in `SignUp.jsx` and `SignIn.jsx` |
| `BlockedUsers` | The `blocked` table. `fetchBlocked` in `lib/socials.js` reads it, the `block_user` RPC adds to it, and `Socials.jsx` deletes from it |
| `Friendship` | The `friend` table, with statuses `pending` and `accepted`. Requests are inserted from `Socials.jsx`. The RPCs `accept_friend_request`, `deny_friend_request` and `remove_friend` handle the rest |
| `ListeningHistory` | The `listening_hist` table, one row per play. `MiniPlayer.jsx` writes it through `recordHistory`. `GET /api/listening-history/tracks` reads it |
| `ListeningStats` | No direct match. The closest thing is `collectionsService.js`, which scores top tracks, artists and genres to build collections |
| `MusicPlayer` | `MiniPlayer.jsx` (the audio element and controls) plus the queue state in `App.jsx` |
| `Playlist` | The `playlists` table (`playlist_name`, `is_public`), used by `Playlists.jsx` and `PlaylistDetail.jsx` |
| `Song` | The `tracks` table |
| `TasteProfile` | Nothing |

## Where the diagram and the code differ

The diagram is the design we started from, and the code moved away from it in
a few places.

`User` methods for editing the profile, username or password were never
built. The Account and Settings buttons in the profile menu don't do anything
yet. Passwords are stored by Supabase Auth, and our code never reads a
password hash.

Playlists only have a name and a public flag. There is no description and no
way to put songs in a playlist, so `addSong` and `removeSong` don't exist and
nothing uses a playlist-to-track table.

The player went a different direction. `MiniPlayer` has play and pause,
seeking, skip forward and back, next and previous, shuffle and repeat. There
is no volume control. The Now Playing panel has a Lyrics section, but it only
shows placeholder text.

`ListeningStats` was never built as its own thing. There is no week, month or
year breakdown and no listening time. Scoring of top tracks, artists and
genres only happens inside `collectionsService.js`, and only to build
collections.

`TasteProfile` doesn't exist. We had a placeholder Taste Profile screen, and
we removed it in PR #17.

`Song` maps to `tracks`, which has more columns than the diagram shows:
`source`, `owner_id`, `audio_path`, `recording_mbid` and `release_mbid`. A
track is either a user upload or a cached MusicBrainz result, and those
columns tell them apart. The backend selects `external_url`, but the frontend
never shows it, so there is no "open on another platform" link.

Some features aren't in the diagram at all: uploading songs and the
`user_tracks` table, sharing a track with a friend (`shared_tracks`),
messaging (`messages`), and catalog search through MusicBrainz.

The database diagram is closer to the code. Friend, Blocked and
Listening_Hist match the columns the code reads and writes, and Playlists
matches the columns the code uses. Playlist_Tracks, Collections,
Collection_Tracks, Saved_Collections and User_Track_Preferences are not used
anywhere in the code. Collections are computed on each request and never
saved. The code also uses three tables the database diagram doesn't have:
`user_tracks`, `shared_tracks` and `messages`.

## Other diagrams on the same page

The TE4 high-level architecture diagram shows React calling Express, which
calls the database through a repository layer (`MusicRepo`, `SocialRepo`,
`ExternalServiceRepo`, `UserRepo`). In the code, most reads and writes go
from React straight to Supabase, Express only serves four read endpoints, and
there is no repository layer. `NavKeeper`, `LiveListening`, the streaming
endpoints and the lyrics API on that diagram don't exist.
[architecture.md](architecture.md) describes what is there.

The TE4 Observer diagram has `MusicPlayer` notifying `QueuePanel`,
`LyricsPanel`, `PlayerBar` and `ListeningHistoryLogger`. We didn't build it
that way. Playback state lives in `App.jsx` and goes to the player components
as props, and `MiniPlayer` records plays itself.
