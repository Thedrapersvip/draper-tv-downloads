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
