# Spotube Web — 0.2 (experimental)
Browser-native companion to the original AGPL-3.0 project, maintained in the saiklon fork.

Run by opening index.html or serving the web directory with a static HTTP server. No build dependencies.

- Online metadata search using iTunes Search API (songs, albums, artists), with MusicBrainz metadata fallback. The selected query is sent to these catalog providers. Album art from Apple is displayed only next to links opening the corresponding store entry. External catalog playback is delegated to the official service. No preview audio, stream extraction or protected music downloads.
- Local authorized files are played by HTML audio, never uploaded. Local files, queue and local favorites last for the current browser session. Online favorites persist on the device.
- Browser support and network availability vary. If catalogs are unreachable, the UI shows an honest error and link to the official search.

The upstream Kotlin/Rust plugin and audio engines are not ported. Spotube's original code and copyright notices remain unchanged; this web module is AGPL-3.0.

Test plan: search by artist, song and album; check real results or explicit connection failure; open service links; save/remove favorites; import local audio; play/pause, seek, queue; confirm responsive layout.
