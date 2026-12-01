# Current pilot — 1 December 2026

Current published build: **1.0.0-rc27/code27**. Same package and signing certificate as earlier Shared releases; updated over the saved account on an AFTKA Fire OS7 / Android9 device.

- 56 rc27 native checks passed: remote motion/focus/Back, cached Home with background workers busy, profile feedback/progress preservation, native artwork queue/deduplication/cancellation/cache/WebView decoding, and real-provider TV guide/future-day navigation.
- 309 controlled browser checks,20 queue concurrency checks and27 package/source checks passed. Native and browser evidence have different scopes.
- The same synthetic24-row/48-command remote fixture ran on rc26 and rc27. Handler95th percentile changed64.3ms→7.9ms; animation callback-gap95th percentile changed66.8ms→16.8ms. These are single controlled WebView runs, not physical input-to-presented-pixel or universal FPS guarantees.
-  Earlier targeted native tests cover Search/profile keyboard Back, playback recovery with controlled synthetic streams and programme-aware pause/ratings. A prior real-provider VOD sample was accepted; real guide metadata was sampled. No footage/account details are published.
-  Saved account/install identity, UI preferences, progress and ratings were preserved by the rc27 tests. The separate household app remained unchanged. Test helpers and device-local fixtures were removed.
-  APK SHA256: `c45948a92758cae81253ee1a8791be2b6636cc78bfa337168cbb87363447eb41`.

This remains a pilot. Other Fire OS/hardware, codecs/providers and extended real-world viewing require their own acceptance. No content/provider account is included. Fire OS5/6 and Vega OS are excluded.

Historical rc3–rc8 results follow; their version/hash statements describe those earlier releases.

- --

# Fire TV pilot results — 29 November 2026

Tested device: Amazon AFTKA, Fire OS7 / Android9 API28, ARM32.

- Fresh 1.0.0-rc3 APK downloaded from the public GitHub Pages link in Downloader, installed with the normal Fire TV installer, and opened on a clean shared setup screen. No special access was requested.
- 23 native checks passed with a temporary synthetic provider/video source: rejected and accepted login, encrypted credential storage, catalogue loading/search, profile saving, physical remote Select playback, decoded video and selected audio, pause/resume, watch progress, live HLS, series and automatic next episode.
- The version-only 1.0.0-rc4 update was downloaded through Downloader and installed over rc3. Five native checks verified saved login, profile, list and watch progress survived and the encrypted login still decrypted.
- Reset confirmation, safe default and cancel were checked. Confirmed reset intentionally terminated the application. Five native checks after reopening verified clean welcome, no provider login, generic profile, and empty catalogue/list/progress.
- The shared test setup was erased, the temporary helper removed and the test source stopped. The original household app remained separate.
- Public APK bytes matched the signed local APK before both installations. Current APK SHA256: `317486f40bd70e20f2419401940210b7311f4dc3e708c4b1b8454be3ac834925`.

This remains a pilot. Synthetic tests do not prove every real provider, codec, subtitle format, long-session/network-interruption behaviour or other Fire OS generation. No provider account is supplied. Vega OS and Fire OS5/6 are excluded.

## Provider keyboard fix — rc7

The owner found that selecting provider fields in rc4 did not open the Fire TV keyboard. Earlier synthetic login tests set field values directly and did not prove native keyboard activation.

rc7 uses native provider text editors opened by physical Select. Twenty-six real-device checks passed: all three native keyboards, focus, Next/Done with the Fire remote Play/Pause shortcut, password masking/exact characters, no automatic login, Back/cancel, reopening and dummy-value cleanup. Native editor windows protect screen capture; passwords are not logged. Thirty shared browser checks, 52 browser regressions and the 19-check artifact/source audit passed. The original household app is unchanged. Real-provider acceptance remains separate from these tests.

## Clear connection handoff and real-provider sample — rc8

rc8 adds an explicit successful-connection screen with Go to Home and live catalogue counts, replacing an unclear toast-only handoff. Its native keyboard/player code is unchanged from rc7. Thirty-six shared browser checks and the 52 browser regressions passed, including error-vs-success distinction, catalogue progress and the explicit Home action. The 19-check source/package audit passed.

The owner entered their password privately. One real provider login and catalogue were accepted in the shared app, and a real VOD sample reached 1:12 of a 1:45:39 film with pause and Back exercised. Credentials and footage screenshots are not published here. This remains a limited sample, not validation of every provider, live/series stream, extended/network condition or Fire OS generation.
