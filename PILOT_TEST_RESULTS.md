# Fire TV pilot results — 29 November 2026

Tested device: Amazon AFTKA, Fire OS7 / Android9 API28, ARM32.

- Fresh 1.0.0-rc3 APK downloaded from the public GitHub Pages link in Downloader, installed with the normal Fire TV installer, and opened on a clean shared setup screen. No special access was requested.
- 23 native checks passed with a temporary synthetic provider/video source: rejected and accepted login, encrypted credential storage, catalogue loading/search, profile saving, physical remote Select playback, decoded video and selected audio, pause/resume, watch progress, live HLS, series and automatic next episode.
- The version-only 1.0.0-rc4 update was downloaded through Downloader and installed over rc3. Five native checks verified saved login, profile, list and watch progress survived and the encrypted login still decrypted.
- Reset confirmation, safe default and cancel were checked. Confirmed reset intentionally terminated the application. Five native checks after reopening verified clean welcome, no provider login, generic profile, and empty catalogue/list/progress.
- The shared test setup was erased, the temporary helper removed and the test source stopped. The original household app remained separate.
- Public APK bytes matched the signed local APK before both installations. Current APK SHA256: `317486f40bd70e20f2419401940210b7311f4dc3e708c4b1b8454be3ac834925`.

This remains a pilot. Synthetic tests do not prove every real provider, codec, subtitle format, long-session/network-interruption behaviour or other Fire OS generation. No provider account is supplied. Vega OS and Fire OS5/6 are excluded.
