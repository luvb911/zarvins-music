# ZARVIN.MUSIC

The sound of Indian Gen Z. A music discovery and playlist app.

## What is real in this build
- 198 tracks with real titles, artists, durations and languages, parsed from public YouTube listings.
- Playback through the official YouTube embedded player. No audio is hosted, ripped or downloaded.
- Signal score derived from public view counts, upload age and cross-query frequency. It is not Instagram analytics.
- Home, Discover, Viral, Playlists, Library, Search, Profile, Mood DNA, artist pages, shared playlist import.
- Playlist create, rename, cover gradients, add, remove, reorder, share links.
- Local persistence in the browser.

## What is not built yet
- Accounts and server-side sync. Playlists live in this browser only.
- Admin dashboard, social graph, moderation.
- Offline audio, because that requires licensing. The app shell caches, audio does not.
- Spotify, Apple Music and SoundCloud links are saved as references, not played, because their terms do not allow copying their audio.

## Running locally
Open index.html, or serve the folder with any static server.

## Licensing
Playback relies on the official YouTube embed. Any commercial launch needs its own licensing agreements.
