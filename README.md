# Wrapper Test: Bubblewrap Android app

This is an Android app made with Bubblewrap. It opens the test page at https://sansaurus.github.io in full screen, using a Trusted Web Activity (TWA).

I made it to test if Bubblewrap can fix these problems with Chrome on an Android tablet:

1. The address bar and tabs stay visible
2. The user can accidentally go to another page
3. The alert sound is blocked until the user touches the screen
4. The page does not reload if the first connection failed

The test results are in FINDINGS.md.

## What is in this repo

| Item | What it is |
|---|---|
| twa-manifest.json | Bubblewrap settings for the app (URL, package name, colors, icons) |
| app/ and the gradle files | The Android project that Bubblewrap generated |
| FINDINGS.md | Test results and limitations of Bubblewrap and Tauri |
| .gitignore | Keeps the signing key and build files out of git |

Not in this repo: `android.keystore` and its passwords. Never commit them. Each person who builds the app makes their own key (step 3).

Package name: `io.github.sansaurus.twa`

## The test page (separate repo)

The website that the app opens is in a separate GitHub repo, `sansaurus/sansaurus.github.io`. It is served at https://sansaurus.github.io. It has:

| File | Job |
|---|---|
| index.html | The test page. Runs the 4 tests and shows a log |
| manifest.webmanifest | PWA settings, with `display: fullscreen` |
| sw.js and offline.html | Service worker and the offline page that retries every 3 seconds |
| ping.txt | The small file the offline page checks |
| .well-known/assetlinks.json | Links the website to the Android app. This is what hides the address bar |

## Requirements

- Node.js (LTS)
- JDK 17
- Android SDK with build-tools (Bubblewrap can download its own JDK and SDK)
- `adb` (from Android SDK Platform-Tools) to install the app
- A device or emulator with Chrome (use an emulator image with Google Play)

## How to build the APK

1. Install Bubblewrap:

   ```
   npm install -g @bubblewrap/cli
   bubblewrap doctor
   ```

   `doctor` checks the JDK and Android SDK paths. If Bubblewrap asks to install the JDK and Android SDK, answer Yes. See Troubleshooting if it stops.

2. Go to this repo's folder.

3. Make your own signing key. Use the same password for the key store and the key (PKCS12 key stores ignore a different key password, and the build can fail with a "wrong password" error):

   ```
   keytool -genkeypair -v -keystore android.keystore -alias android -keyalg RSA -keysize 2048 -validity 10000
   ```

4. Build:

   ```
   bubblewrap build --signingKeyPath=./android.keystore --signingKeyAlias=android
   ```

   The two flags are needed because `twa-manifest.json` still has the path to my own key on my computer (`/home/hasan/bw-test/android.keystore`). The flags make Bubblewrap use your key instead.

   Enter the key store password and key password when asked. The output is:

   - `app-release-signed.apk` (install this one)
   - `app-release-bundle.aab` (for the Play Store)

5. Get the SHA-256 fingerprint of your key:

   ```
   keytool -list -v -keystore android.keystore -alias android
   ```

   Copy the line that starts with `SHA256:`.

6. Put the package name and the fingerprint into `.well-known/assetlinks.json` on the website, then deploy the website. The file looks like this:

   ```
   [{
     "relation": ["delegate_permission/common.handle_all_urls"],
     "target": {
       "namespace": "android_app",
       "package_name": "io.github.sansaurus.twa",
       "sha256_cert_fingerprints": ["YOUR:SHA256:FINGERPRINT"]
     }
   }]
   ```

   Check it is online: `curl https://sansaurus.github.io/.well-known/assetlinks.json`

   Important: the fingerprint belongs to the key. If you build with your own key, the fingerprint is different from mine. If the file does not match the key, the address bar will show.

7. Install on the emulator or tablet:

   ```
   adb devices
   adb install -r app-release-signed.apk
   ```

8. Open the app named "Wrapper Test". Do not touch the screen for about 35 seconds, then read the 4 test results on the page.

## How to change the website URL

Edit `host` and `startUrl` in `twa-manifest.json`, then run `bubblewrap update` to regenerate the Android project, then `bubblewrap build` again. Update `assetlinks.json` on the new website too.

## What the website must have

- HTTPS, and the site at the root of the domain (for example `https://example.com/`, not `https://example.com/app/`)
- A web manifest with `"display": "fullscreen"` and a 512x512 icon
- A service worker that shows an offline page when the network fails or the server returns 404 or 5xx
- `/.well-known/assetlinks.json` with the right package name and fingerprint

If the site is on GitHub Pages, the repo must be named `<username>.github.io` and have a `.nojekyll` file, so the `.well-known` folder is published.

## Troubleshooting

| Problem | Fix |
|---|---|
| `bubblewrap init` or `build` stops quietly after "Decompressing the JDK" | Use your own JDK 17. Create `~/.bubblewrap/config.json` with `jdkPath` and `androidSdkPath`, and answer No when it asks to install the JDK |
| `The provided androidSdk isn't correct` | Bubblewrap looks for a `tools` or `bin` folder directly in the SDK folder. With an Android Studio SDK, add a link: `ln -s ~/Android/Sdk/cmdline-tools/latest/bin ~/Android/Sdk/bin` |
| Wrong password error when building | Use the same password for the key store and the key, or make a new key |
| The address bar is still visible | The fingerprint or package name in `assetlinks.json` is wrong or not deployed yet. Check the file online, uninstall the app, clear Chrome data, and install again |
| The app does not open the page on a tablet | The tablet needs Chrome. Check with `adb shell pm list packages \| grep chrome` |
| Emulator is very slow or freezes | Check KVM with `kvm-ok`. Start with `-gpu swiftshader_indirect` and a lower `-memory` value |
