# DreamWeaver Bedtime Tales: updates

Release files only for the DreamWeaver Bedtime Tales Android app (no source code, no keys).

- **Latest version info** (read by the app on launch and once a day): [`latest.json`](https://raw.githubusercontent.com/rabi2016g-magix/dreamweaver-updates/main/latest.json)
- **Signed APKs**: attached to each [GitHub Release](https://github.com/rabi2016g-magix/dreamweaver-updates/releases)

Every APK is signed with the same release key (certificate SHA-256 `9B:2A:43:EB:C0:09:64:15:41:DE:43:5B:E5:96:E6:4E:95:E9:9E:78:D7:C0:28:AF:0F:17:E2:7E:7C:17:80:9A`). The app checks the file's SHA-256 from `latest.json` and its signer before opening the Android installer.

`test/latest-test.json` is used only by debug builds in automated emulator tests.
