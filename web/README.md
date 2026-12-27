# Spotube Web — 0.3 (experimental)
Browser-native companion to the original AGPL-3.0 project, maintained in the saiklon fork.

Serve the web directory with a static HTTP server. No build dependencies.

- Online metadata search using selectable iTunes Search API or MusicBrainz providers, with automatic fallback mode. Queries are sent to the selected catalog. Album art from Apple is displayed only when Apple Music is the selected listening service.
- Select Apple Music, YouTube Music or Spotify for external official service links. No embedded catalog playback, preview audio, stream extraction or protected music downloads.
- Local authorized files are played by HTML audio, never uploaded. Local files, queue and local favorites last for the current browser session.
- Online favorites and playlist metadata persist on the device; locally imported playlist entries are session-only. Playlists organize tracks and external service links, not continuous online playback.
- Browser support and network availability vary. A catalog connection failure is explicitly reported.

The upstream Kotlin/Rust plugin and audio engines are not ported. Spotube's original code and copyright notices remain unchanged; this web module is AGPL-3.0.
