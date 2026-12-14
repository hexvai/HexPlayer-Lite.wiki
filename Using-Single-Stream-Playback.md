# Using Single Stream Playback

Single Stream Playback plays **one stream link** directly — no
playlist needed. Use it to test a link or watch a one-off stream.

## Play a stream link

1. Click the **Media** icon and choose **Play Stream**.
2. Paste the stream **link** (HLS `.m3u8`, DASH `.mpd`, `.ts`, MP4…).
3. Click **Play**. The player detects the format automatically.

## Advanced options (only if your stream needs them)

Some providers protect streams with headers or DRM. In the same
dialog you can set:

- **User-Agent** — if the provider only allows a specific player
- **Referer** and **Origin** — if the stream checks where it is
  embedded
- **Cookie** — if the stream needs a session cookie
- **DRM** — ClearKey or Widevine license details for protected DASH

Leave these empty for normal public streams.

## Local files

In the same Media menu you can open a **local video file** instead —
or simply drag-and-drop the file onto the window.

## Troubleshooting

- **Black screen / buffering:** the link may be expired, geo-blocked,
  or need headers (above). Try the same link in a playlist to see
  provider errors more clearly.
- **Audio but no video (or the reverse):** the stream may use a codec
  WebView2 cannot decode. Raw `.ts` streams with AC-3-only audio are
  a known limit in the current version.
