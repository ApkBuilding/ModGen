# ModGen

ModGen is an Android Minecraft content discovery app powered by the official public Modrinth API.

## Current Android features
- Browse Mods, Modpacks, Resource Packs and Shaders.
- Search the Modrinth catalogue and filter by Minecraft version and mod loader.
- View project descriptions, categories, supported versions/loaders, licence and available version files.
- Start downloads from the official file URLs. Android DownloadManager saves downloads under `Downloads/ModGen/`.
- Save favourite project IDs locally on the device.
- View recent download requests on this device.
- Mod Finder Helper translates a plain-language request into a Modrinth catalogue search. It is a search helper, not a generative AI model.
- Guest browsing; no account is required for discovery.

## Build
The Android APK workflow is `.github/workflows/android-apk.yml`. Push to `main` or run the workflow manually from GitHub Actions. The debug APK is uploaded as the `ModGen-APK` artifact.

## Important limitations
- Email/password registration, OTP verification, resend OTP, password reset, verified profiles and cloud account sync are not active. They require a secure backend, database and email delivery provider; this repository does not currently contain those services. The UI deliberately does not collect or store passwords.
- Saved projects and download history are stored locally in this app installation; they are not synced between devices.
- Downloads are handed to Android DownloadManager. Pause/resume and exact progress controls depend on Android's download service and are not implemented as custom in-app controls.
- Windows MSI packaging is not included in the current Android-only workflow.
- The Mod Finder Helper uses Modrinth search results and does not claim to be an AI chatbot.

## Security
- Modrinth API and project file links use HTTPS.
- Android WebView blocks mixed content, file URL cross-origin access and SSL-error bypasses.
- No API key is required for public Modrinth catalogue browsing.

ModGen is an independent community app and is not affiliated with or endorsed by Modrinth or Mojang.


### Android downloads

ModGen hands supported HTTPS Modrinth file downloads to Android DownloadManager and saves them under `Download/ModGen/`.
