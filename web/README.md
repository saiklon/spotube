# Spotube Web — 0.1 (experimental)

Independent browser prototype in the saiklon fork of Spotube. Upstream: https://github.com/team-spotube/spotube.

## Run locally

Open `index.html` in a modern browser, or serve this directory with `python3 -m http.server 8080` and open http://localhost:8080. No build steps, external CDN, account, API key, or external music service needed.

Import audio files you own or are authorized to play. The browser uses its native HTML audio decoder and local object URLs. No audio is uploaded or retrieved from the internet. This does not port the original Kotlin/Rust playback engine, its plugin ecosystem, or any streaming service integration.

Implemented: local import, playback, seek, volume, search, session favorites, queue, shuffle and repeat. Files and preferences are session-only. Actual format support depends on the browser. No cloud synchronization, metadata tags, persisted library, or offline installation yet.

The original project's copyright notices and AGPL-3.0 license remain in the fork. This experimental web module is distributed under AGPL-3.0 as well.

## Manual smoke test

1. Open index.html; confirm an empty library and disabled playback controls.
2. Import two authorized local audio files; confirm both appear.
3. Play and pause, seek after duration loads, and change volume.
4. Search by filename, add a favorite, view Favorites and Queue.
5. Play the next/previous file; toggle repeat and shuffle.
6. Reload: files are intentionally cleared and no upload occurs.
7. Test on a mobile browser and with keyboard navigation.
