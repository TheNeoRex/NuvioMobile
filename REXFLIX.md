# RexFlix Android — native development fork

Modified from https://github.com/NuvioMedia/NuvioMobile, `cmp-rewrite`, upstream commit `6ae0851`.
Changes prepared 14 December 2026. This is an independent modified GPLv3 fork, not an official Nuvio release.
Keep LICENSE, upstream copyright, native library notices and corresponding source with every distribution. No warranty.

## Status
Source prepared; no APK has been compiled or device-tested in this workspace.
The environment lacks Android SDK tools and Java cannot download the Gradle distribution (`Network is unreachable`).
Do not describe this source bundle as an installable app.

## Changes
- Separate application IDs: `com.rexflix.app` (release), `com.rexflix.app.debug` (debug).
- RexFlix launcher label, crimson default, supplied wordmark, Android vector mark and splash assets.
- Original Nuvio package namespaces and launcher class names retained for compatibility.
- Native QuickJS plugins, ExoPlayer/MPV playback, seeking and external player integrations retained from upstream.
- Upstream in-app updater disabled so it cannot install official Nuvio builds over this fork.
- Upstream verified nuvio.tv app-link ownership removed. Native nuvio:// compatibility links retained; Android may ask which app handles them if both are installed.
- One-tap requested provider repository setup on the Plugins screen; individual errors remain visible.

## Build
Use Android Studio or the included `RexFlix Android APK` GitHub Actions workflow on your own repository.
Java 17 and the Android SDK versions declared by gradle/libs.versions.toml are required. The Gradle wrapper and native downloads require internet.

    ./gradlew :androidApp:assembleFullDebug -Pnuvio.android.distribution=full -Pnuvio.ios.distribution=appstore

Output: androidApp/build/outputs/apk/full/debug/androidApp-full-debug.apk
This is a development/debug-signed APK, not a signed Play Store release.
Keep a stable signing key for subsequent public releases; never commit signing passwords or private keystores.

## Service configuration
Start with guest/local use. Configure your own metadata/API and optional account services through supported app settings or build-time configuration.
Missing service credentials can make discovery or sync unavailable. Do not copy upstream production credentials.
The native implementation is not a guarantee that every provider or stream works, or that every server allows seeking.
Third-party plugins and content rights remain the responsibility of their respective operators and users.

## Cloud build
Enable GitHub integration, select/create a repository for this fork, push the source, then run `.github/workflows/rexflix-android.yml`.
The workflow produces an APK artifact only when compilation succeeds, and includes the exact source snapshot for that build.
Optional metadata credentials can be supplied as the repository secret TMDB_API_KEY. No build has been run on GitHub yet.

Upstream automation is retained in upstream-workflows/ as reference, and is not active on this fork.
