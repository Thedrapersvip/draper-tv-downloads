# Install Draper TV Shared

**Downloader code: 3238261** — enter it in Downloader, choose **Go**, then select **Download Android APK** on our page.

Short link: https://aftv.news/3238261

The code opens our stable download page, so it can be reused for future versions.

Download page: https://thedrapersvip.github.io/draper-tv-downloads/

Direct pilot APK: https://github.com/Thedrapersvip/draper-tv-downloads/releases/download/v1.0.0-rc27/draper-tv-shared.apk

The pilot was installed and updated through Downloader on an AFTKA Fire OS7 device. Tests used a synthetic provider/video; other providers and devices require validation.

You need a Fire TV running a supported **Fire OS** version, an internet connection and your own compatible provider login. This APK is intended initially for Fire OS7; other newer Fire OS versions need verification. It cannot run on **Vega OS**, Fire OS5 or Fire OS6. Check Settings → My Fire TV → About for your device/software details. The app supplies no subscription, films or channels.

1. Install **Downloader by AFTVnews** from the Amazon Appstore.
2. In Fire TV Settings → My Fire TV → Developer Options, allow **Install unknown apps → Downloader**. Some versions call this Apps from Unknown Sources. If Developer Options is hidden, open About and select the device name seven times, then go Back. Menu labels vary by Fire OS version.
3. Open Downloader, enter **3238261**, and choose **Go**. After the redirect, select **Download Android APK** on the Draper TV Shared page, then choose **Install**. The direct HTTPS APK address above also works.
4. Open **Draper TV Shared**, choose **Connect provider**, and enter the server address including `https://` (or your provider's required `http://`), username and password. Selecting each field opens the native Fire TV keyboard. Next advances through server and username; Done returns to Connect without submitting automatically. Cancel/Back discards that field’s unsaved edit. These are your provider credentials, not your Amazon or Netflix login. HTTPS protects the connection; HTTP does not.
5. After connection succeeds, choose **Go to Home**. Catalogue counts appear as films, series and channels load. Browse with the top navigation; your connection is saved for future launches. Set up profile names, pictures and interests using **Set up profiles** or **Manage profiles**. Each profile keeps its own lists and viewing progress.
6. After installation, delete the downloaded APK if you want to free space. You can disable Downloader's unknown-app installation permission again until you need an update. ADB debugging is not required for this Downloader method.

## Updates

If you have rc8 or an earlier release, download and install the current APK once manually to gain update notices. Once the new version is installed, Draper TV checks its official release file when opened and periodically while open. A newer compatible release displays an Update available notice and a navigation button. Automatic notices wait while playing a programme, searching or editing a profile. Choose Later to keep watching; Settings → Check for updates checks again on request.

Choose Open Downloader from the notice, enter code **3238261**, download the new APK and install it over **Draper TV Shared**. The Fire TV installer still needs your confirmation. Keep the app installed to retain its login, profiles and viewing progress. A connection failure does not prevent ordinary viewing; try the Settings check later. The app does not silently install updates or send provider credentials with its update checks.

The current published release, rc27, includes update notices. Releases rc8 and earlier have no in-app update checker, so they cannot notify you about this first update.

If Android reports a package/signature conflict, obtain the correct shared release; do not uninstall to work around it unless you accept losing local settings/history.

## Changing accounts or resetting

Settings → **Disconnect & reset this app** → confirm. This erases this app's provider login, catalogue, profiles, lists, caches and watch progress, then closes the app. Reopen it to start fresh. The household Draper TV app is a separate installation.

If reset fails, use Fire TV Settings → Applications → Manage Installed Applications → **Draper TV Shared** → Clear data. This also erases its local settings/history.

## Troubleshooting

- **The code opens our download page:** this is expected. Select **Download Android APK** to start the download. If the short-code service is unavailable, use the direct APK link above.
- **App not installed:** check Fire OS rather than Vega OS, sufficient free storage, and that the APK finished downloading. Older Fire OS5/6 devices are excluded.
- **Provider login fails:** check all three login fields and account status with the provider. This player supports Xtream-compatible services; arbitrary IPTV or subscription services are not interchangeable.
- **Catalogue/stream fails:** test the provider's own player and internet connection. Codec availability, provider restrictions and concurrent-stream limits can differ by device/account. Try disabling Prepare selected titles and Autoplay previews in Settings if the account allows only one stream.
- **No preview:** previews depend on provider metadata, source availability and YouTube embedding. The app can still play provider content without previews.
- **Square launcher tile:** the shared app uses normal Fire TV icon/banner resources. It does not require the household Accessibility artwork helper.

Installation references: [Downloader author's sideloading guide](https://www.aftvnews.com/how-to-sideload-apps-like-kodi-or-spmc-on-the-amazon-fire-tv-stick-using-downloader/), [Amazon Fire OS versions](https://developer.amazon.com/docs/fire-tv/fire-os-overview.html), [Amazon Vega package tooling](https://developer.amazon.com/docs/vega/2.0/developer-mode).
