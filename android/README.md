# EVAN Android

This is a separate Android WebView wrapper for the EVAN GitHub Pages site.

## Build from a phone using GitHub Actions

1. Open the repository on GitHub.
2. Switch to branch `evan-android-webview`.
3. Open the Actions tab and choose **Build EVAN Android**.
4. Tap **Run workflow** if a run is not already active.
5. Open the completed run and download the `EVAN-Android-build` artifact.

The artifact currently contains:
- A debug APK (signed with Android's debug key; suitable for testing and direct installation).
- A release AAB build (not yet signed for Google Play).

## Offline behavior

The website service worker caches the homepage shell and same-origin pages/resources after they are visited online. Pages that have never been opened while online may not be available offline. Login, remote APIs, and other network-backed features still require internet access.

## Package

Application ID: `com.evan.science`
