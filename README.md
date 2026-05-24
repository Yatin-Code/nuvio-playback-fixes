# Nuvio Playback and UHDMovies Streaming Fixes

This repository contains the updated files that resolve playback issues and streaming failures in NuvioMobile, specifically for UHDMovies and high-bitrate 4K content.

## What was changed

### 1. UHDMovies Provider Fixes
* **File:** `All-in-One-Nuvio/providers/uhdmovies.js`
* **Changes:** Updated the active domain to `uhdmovies.rodeo` to follow the redirect from the old `pink` domain. This restores search functionality and link extraction.

### 2. Preflight size checks
* **File:** `NuvioMobile/src/services/pluginService.ts`
* **Changes:** Adjusted `preflightSizeCheck` so it doesn't block stream endpoints. If the URL looks like a direct stream or returns a video content type, it bypasses the size check and passes it to the player instead of throwing an error.

### 3. Buffering and Playback Tweaks
* **File:** `NuvioMobile/src/components/player/android/components/VideoSurface.tsx`
* **Changes:** Adjusted the buffering values for ExoPlayer. Increased `maxBufferMs` to 50 seconds and adjusted memory heap allocation to allow smoother playback of large video files.
* **File:** `NuvioMobile/android/app/src/main/java/com/nuvio/app/mpv/MPVView.kt`
* **Changes:** Added VLC-inspired playback configurations to MPV. Added reconnect logic for network streams, enabled multi-core thread decoding, configured frame dropping, and added a seekable flag so range-based HTTP stream requests function properly.
