# Station manifest

`stations.json` is the live station and show list the app downloads. Publishing a
change here updates every installed copy on its next refresh, with no app release.

## Publishing

1. Edit `stations.json` (or regenerate it from `Catalog.kt` after changing the bundled list).
2. Host the file at a public HTTPS URL that serves it as JSON. Raw GitHub URLs work.
3. Set `MANIFEST_URL` in `app/src/main/java/com/radioripper/app/data/CatalogRepository.kt`
   to that URL and rebuild the app once. After that, the manifest alone controls the list.

## Format

```json
{
  "version": 1,
  "updated": "YYYY-MM-DD",
  "stations": [
    { "id": "unique-id", "name": "Shown name", "genre": "RAP", "streamUrl": "https://...",
      "bitrateKbps": 128, "codec": "mp3" }
  ],
  "shows": [
    { "id": "unique-id", "name": "Show name", "feedUrl": "https://.../podcast.rss" }
  ]
}
```

- `genre` must be one of: `RAP`, `METALCORE`, `DEATHCORE`, `HARDCORE`, `EASYCORE`, `NU_METAL`, `INDIE`.
  Unknown values fall back to `RAP`.
- `codec` is `mp3` (ripped as-is) or `aac` (transcoded to MP3 on rip).
- `bitrateKbps` drives the time-shift math. Set it to the real bitrate.

## How the app uses it

- On launch the app uses its cached copy if it is less than 6 hours old. Otherwise it
  fetches this file, health-checks every stream, and caches the working ones.
- Streams that fail the check are hidden. The manual refresh button always re-checks.
- If the manifest is unreachable, the app keeps its last good cache, then the bundled list.
- A manifest with no stations is ignored and the previous list is kept.
