<div align="center">

  <img src="https://nuvio.tv/assets/nuvio-app-logo-wordmark.webp" alt="Nuvio" width="320" />

  <p>
    A free, open-source media app for your phone, your desktop, and the TV you already own.
    <br />
    Bring your own sources. Nuvio turns them into a library with artwork, ratings, subtitles, and your place saved on every screen.
  </p>

  [Website](https://nuvio.tv) · [GitHub releases](https://github.com/NuvioMedia/NuvioMobile/releases/latest) · [Support Nuvio](https://nuvio.tv/support)

</div>

## Watch Party fork

Download the [full Android APK](https://github.com/bijraj/NuvioMobile/actions/workflows/watch-party-android.yml) or the [iPhone and iPad IPA](https://github.com/bijraj/NuvioMobile/actions/workflows/watch-party-ios.yml). The Android test app uses a separate debug ID and a temporary signing key. Future builds may require uninstalling the previous test app. The arm64 IPA requires signing and provisioning before installation. It defaults to Debug, with Release available under **Run workflow**.

Sign in to GitHub and open a successful **watch-party** run. Its **Artifacts** section contains the builds from this fork. The release links elsewhere in this README lead to upstream Nuvio.

1. On the sign-in screen, select **⋮ → Connect to custom server** and review the server address. Use the same trusted server on every device. Switching servers signs you out of the current account.
2. Sign in with separate accounts for independent viewers. Start an add-on video in the built-in player, then choose **Watch party → Start watch party**.
3. Open **Settings → Watch party** on the other device, enter the six-character code and select a matching source. Each viewer normally plays their own copy. Leave **Share my stream** off for private sources.
4. Try play, pause and seek, then end the room from the host.

The server must advertise `capabilities.watch_party` at `/.well-known/nuvio` and provide the party RPCs and private realtime channels. After a server upgrade, reopen the app to refresh support. This fork verifies the same backend address and public key before enabling previously hidden controls. It also avoids resending another member’s playback changes and filters URL-shaped add-on IDs from room metadata.

## Get Nuvio Mobile

- [Android on Google Play](https://play.google.com/store/apps/details?id=com.nuvio.app)
- [Android APK](https://github.com/NuvioMedia/NuvioMobile/releases/latest)
- iOS via AltStore or SideStore: add [this source URL](https://raw.githubusercontent.com/NuvioMedia/NuvioMobile/cmp-rewrite/store.json) in the app's Sources section, then install Nuvio.
- iOS beta builds: add [the beta source URL](https://raw.githubusercontent.com/NuvioMedia/NuvioMobile/cmp-rewrite/store-beta.json) instead to get pre-releases as well.

## Build from source

```bash
git clone https://github.com/NuvioMedia/NuvioMobile.git
cd NuvioMobile
```

### Android

Android development requires Android Studio and the Android SDK.

```bash
./gradlew :androidApp:assembleFullDebug
```

### iOS

iOS development requires macOS and Xcode.

```bash
env NUVIO_IOS_DISTRIBUTION=full xcodebuild \
  -project iosApp/iosApp.xcodeproj \
  -scheme iosApp \
  -configuration Debug \
  -sdk iphonesimulator \
  -derivedDataPath build/ios-derived-full-simulator \
  CODE_SIGNING_ALLOWED=NO \
  build
```

The shared app is built with Kotlin Multiplatform and Compose Multiplatform.

## License

[GNU General Public License v3.0](./LICENSE)
