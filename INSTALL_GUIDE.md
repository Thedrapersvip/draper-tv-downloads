# Install Draper TV Shared

Download page: https://thedrapersvip.github.io/draper-tv-downloads/

Direct pilot APK: https://github.com/Thedrapersvip/draper-tv-downloads/releases/download/v1.0.0-rc8/draper-tv-shared.apk

The pilot was installed and updated through Downloader on an AFTKA Fire OS7 device. Tests used a synthetic provider/video; other providers and devices require validation. No Downloader numeric code is needed for the URL route.

You need a Fire TV running a supported **Fire OS** version, an internet connection and your own compatible provider login. This APK is intended initially for Fire OS7; other newer Fire OS versions need verification. It cannot run on **Vega OS**, Fire OS5 or Fire OS6. Check Settings → My Fire TV → About for your device/software details. The app supplies no subscription, films or channels.

1. Install **Downloader by AFTVnews** from the Amazon Appstore.
2. In Fire TV Settings → My Fire TV → Developer Options, allow **Install unknown apps → Downloader**. Some versions call this Apps from Unknown Sources. If Developer Options is hidden, open About and select the device name seven times, then go Back. Menu labels vary by Fire OS version.
3. Open Downloader and enter the official HTTPS APK address, or the official numeric code once provided. Download the APK, then choose **Install**.
4. Open **Draper TV Shared**, choose **Connect provider**, and enter the server address including `https://` (or your provider's required `http://`), username and password. Selecting each field opens the native Fire TV keyboard. Next advances through server and username; Done returns to Connect without submitting automatically. Cancel/Back discards that field’s unsaved edit. These are your provider credentials, not your Amazon or Netflix login. HTTPS protects the connection; HTTP does not.
5. After connection succeeds, choose **Go to Home**. Catalogue counts appear as films, series and channels load. Browse with the top navigation; your connection is saved for future launches. Set up profile names, pictures and interests using **Set up profiles** or **Manage profiles**. Each profile keeps its own lists and viewing progress.
6. After installation, delete the downloaded APK if you want to free space. You can disable Downloader's unknown-app installation permission again until you need an update. ADB debugging is not required for this Downloader method.

## Updates

Download the new APK from the same official address/code and install it over **Draper TV Shared**. Keep the app installed to retain its local data. There is no automatic updater in this release. If Android reports a package/signature conflict, obtain the correct shared release; do not uninstall to work around it unless you accept losing local settings/history.

## Changing accounts or resetting

Settings → **Disconnect & reset this app** → confirm. This erases this app's provider login, catalogue, profiles, lists, caches and watch progress, then closes the app. Reopen it to start fresh. The household Draper TV app is a separate installation.

If reset fails, use Fire TV Settings → Applications → Manage Installed Applications → **Draper TV Shared** → Clear data. This also erases its local settings/history.

## Troubleshooting

- **Download opens a web page:** obtain the direct APK link. Login pages, expiring sharing links and cloud-drive preview pages are unsuitable.
- **App not installed:** check Fire OS rather than Vega OS, sufficient free storage, and that the APK finished downloading. Older Fire OS5/6 devices are excluded.
- **Provider login fails:** check all three login fields and account status with the provider. This player supports Xtream-compatible services; arbitrary IPTV or subscription services are not interchangeable.
- **Catalogue/stream fails:** test the provider's own player and internet connection. Codec availability, provider restrictions and concurrent-stream limits can differ by device/account. Try disabling Prepare selected titles and Autoplay previews in Settings if the account allows only one stream.
- **No preview:** previews depend on provider metadata, source availability and YouTube embedding. The app can still play provider content without previews.
- **Square launcher tile:** the shared app uses normal Fire TV icon/banner resources. It does not require the household Accessibility artwork helper.

Installation references: [Downloader author's sideloading guide](https://www.aftvnews.com/how-to-sideload-apps-like-kodi-or-spmc-on-the-amazon-fire-tv-stick-using-downloader/), [Amazon Fire OS versions](https://developer.amazon.com/docs/fire-tv/fire-os-overview.html), [Amazon Vega package tooling](https://developer.amazon.com/docs/vega/2.0/developer-mode).
