tahoorwatch 5.0 - Media3 ExoPlayer (the player Stremio uses on Android) + built-in streaming proxy

PLAYER
- PlayerActivity uses AndroidX Media3 ExoPlayer, the same engine as Stremio's Android app.
  Plays MKV, MP4, HEVC, HLS, DASH, embedded + addon subtitles, multi audio tracks.
  Codecs the phone has no hardware decoder for (e.g. TrueHD/DTS on some devices) pick another audio track or source.
- Controls: play/pause, +/-10s (also double-tap left/right), seek bar, audio track, subtitles,
  speed, aspect ratio (fit/zoom/stretch), screen lock, source/quality switcher, previous/next episode, resume.
- If a source fails it automatically tries the next one.

PROXY (LocalProxy.java)
- Every stream is played through a tiny proxy on 127.0.0.1 inside the app. It:
  * sends the addon's proxyHeaders (Referer / Origin / User-Agent...) on every request, also HLS segments,
  * follows redirects across http/https and hosts (pengu.uk /play links redirect),
  * passes Range requests through, so seeking works on 10 GB+ files,
  * rewrites HLS (.m3u8) playlists so segments/keys/sub-playlists use the same headers,
  * converts addon subtitles (srt/vtt/gzip, any encoding) to WebVTT.

ADDONS (pre-installed on first start, refreshed from their manifest every launch)
- PlavioHD   (all sources enabled)
- PenguPlay  (with your auth token)
- CNCVerse
You can still add/remove addons in Settings (gear icon).

BUILD
- Build with GitHub Actions, "gradle :app:assembleDebug",
  or the included GitHub Actions workflow (.github/workflows/build.yml). Needs internet once to download Media3.

GITHUB BUILD
- Upload all files to a GitHub repo (keep .github/workflows/build.yml). Open the Actions tab, run "Build APK",
  then download the artifact "tahoorwatch-apk" (it contains app-debug.apk). Gradle downloads Media3 automatically.
