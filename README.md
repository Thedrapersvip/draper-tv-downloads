# Draper TV Shared downloads

Official distribution files for Draper TV Shared. This repository contains installation information and binary releases. Application source code and release signing keys are not published here.

Current pilot: **1.0.0-rc4**, package `tv.draper.shared`.

[Download APK](https://github.com/Thedrapersvip/draper-tv-downloads/releases/download/v1.0.0-rc4/draper-tv-shared.apk) · [Install guide](INSTALL_GUIDE.md) · [Software notices](licenses/NOTICES.txt)

Pilot installed and updated through actual Downloader on an AFTKA Fire OS7 device. Synthetic-source playback, update persistence and reset checks passed; [pilot results](PILOT_TEST_RESULTS.md). Real-provider and wider-device validation remain pending. Initial target is Fire OS7 / Android API28. Vega OS and Fire OS5/6 are excluded. Other Fire OS versions need their own validation.

Each person supplies their own compatible content provider server address, username and password. Draper TV supplies no channels, films or subscription. Login details are encrypted on the device. Provider artwork is used; enabled previews may contact YouTube. HTTP providers do not encrypt credentials in transit.

This shared app installs separately from the household Draper TV app. Updates are manual: install a later official shared APK over the existing shared app to retain local data. Do not uninstall unless you accept losing that app's local settings/history. Settings offers an explicitly confirmed local reset.

Signed APK SHA256: `317486f40bd70e20f2419401940210b7311f4dc3e708c4b1b8454be3ac834925`.

Copyright remains with the respective owners. Third-party software notices and licences are included; this repository does not grant a source-code licence for the application.
