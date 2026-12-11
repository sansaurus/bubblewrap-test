# Findings: Bubblewrap and Tauri for the Android tablet app

Date: 11 December 2026
Author: Hasan

## Goal

Find out if Bubblewrap or Tauri can fix these 4 problems with the standard Chrome app on an Android tablet:

1. The address bar and tabs stay visible
2. The user can accidentally go to another page
3. The alert sound is blocked until the user touches the screen
4. The page does not reload by itself if the first connection failed

## How I tested

- One test page for both tools: https://sansaurus.github.io (a separate repo, see README.md). The page checks the 4 problems and writes a log.
- Device: Android Studio emulator, Pixel Tablet with a Google Play image. **I have not tested on a real tablet yet.**
- Bubblewrap app: package `io.github.sansaurus.twa`, display mode fullscreen, built with the Bubblewrap CLI.
- Tauri app: Tauri 2 project (package `com.hasan.wrap_tauri`, tauri 2.13.0 and wry 0.58.2 in the build log). The window URL is the test page with fullscreen on. Run with `npm run tauri android dev` (debug build).
- For each app: open it, do not touch the screen for about 35 seconds, then run the tests on the page.

| Test | What I did |
|---|---|
| 1. Address bar | Looked at the top of the screen and read the display mode on the page |
| 2. Leaving the page | Tapped 3 outside link buttons (link, `window.open`, `location` change) and 1 inside link |
| 3. Sound | Read the page result for sound at page load, after 10 seconds and after 30 seconds, with no touch |
| 4. Reload | 4B: tapped "Simulate server error (404)". 4A: turned Wi-Fi and data off with `adb`, opened the app, then turned them on again |

## Results on the emulator

| # | Problem | Bubblewrap | Tauri |
|---|---|---|---|
| 1 | Address bar and tabs | Pass | Pass. No address bar. The Android status bar and navigation bar were still visible in my screenshot (see note 1) |
| 2 | Leaving the page | Pass (see note 2) | **Fail.** All 3 outside link tests opened example.com inside the app, and the page has no back button |
| 3 | Sound without a tap | Pass | Pass |
| 4 | Reload after a failed connection | Pass | Pass (see note 3) |

Notes:

1. The page said display mode `fullscreen` in the Tauri run, but the screenshot still showed the Android status bar and the bottom navigation bar. Hiding them needs a small Kotlin change (not tried). Please re-check this on the next run.
2. I recorded this as a pass because I did not leave the app. I did not write down exactly what happens when an outside link is tapped. A Trusted Web Activity normally opens links outside the verified website in a browser view, so this needs a second look.
3. I did not check why Tauri passed test 4. It may be using the service worker offline page, which only works after the page has loaded once. Test the first launch with no network and no earlier load on both apps.

For Tauri test 2, I did not check what the Android Back action does on the outside site. This matters for a kiosk, because the user can get stuck there.

## Problems neither tool solves (expected, not tested)

Home, Recents and the notification bar still work in both apps. A real kiosk needs one of these:

- Android screen pinning
- Lock task mode (a dedicated device with a device owner app)
- A kiosk mode from MDM software

A Tauri app can start lock task mode from its Kotlin code, but I did not try it.

## Conditions and limits of each tool

### Bubblewrap (Trusted Web Activity)

| Item | Detail |
|---|---|
| What it is | A thin Android app that opens your website in Chrome, in full screen |
| Needs HTTPS | Yes. The site must be on HTTPS, and on the root of the domain |
| Needs a link between the site and the app | `/.well-known/assetlinks.json` with the app package name and the SHA-256 fingerprint of the signing key. Without it, the address bar shows. |
| Needs Chrome on the tablet | Yes. Trusted Web Activity runs in Chrome (Chrome 72 or newer). A tablet with no Chrome cannot run it properly. |
| Sound | Runs under Chrome's autoplay rules. It passed on the emulator, but I could not find a clear statement that a TWA always counts as an installed site |
| Reload | Needs a service worker for the offline page. Chrome can crash a TWA if verification fails, if an offline request does not return HTTP 200, or on a 404 or 5xx response. A service worker can handle the last two. |
| Control over the app | Low. It is the website in Chrome, so no code to block links or retry connections in the app |
| Setup effort | Low. No Rust. Bubblewrap can download its own JDK and Android SDK |
| Every build needs the same key | The fingerprint belongs to the signing key. A new key means a new fingerprint in `assetlinks.json` (the file can list more than one) |

### Tauri 2 (Android)

| Item | Detail |
|---|---|
| What it is | An Android app with its own WebView (the system WebView), made from a Rust project |
| Needs HTTPS or a domain | No. It can open any URL, including a local network address |
| Needs Chrome on the tablet | No, but it uses the tablet's Android System WebView. An old or vendor WebView may behave differently from desktop Chrome |
| Address bar | None, by design |
| Sound | The Android code in wry sets the WebView so media does not need a user gesture. It passed on the emulator |
| Leaving the page | Not blocked by default (test failed). It needs code, see the next section |
| Reload | Passed on the emulator (see note 3). Because it is your own app, a local retry page can be added in code |
| Control over the app | High. Rust and Kotlin code can block links, retry connections and start lock task mode |
| Setup effort | High. Needs Rust, the Android NDK and several targets. The first build took a long time and the PC froze once |

## Fix idea for Tauri test 2 (not tested)

Create the window in code and allow only navigation to our own site. In `src-tauri/tauri.conf.json` set `"windows": []`, then in `src-tauri/src/lib.rs`:

```rust
use tauri::{WebviewUrl, WebviewWindowBuilder};

// inside run(), before .run(...)
.setup(|app| {
    let url = "https://sansaurus.github.io".parse().unwrap();
    WebviewWindowBuilder::new(app, "main", WebviewUrl::External(url))
        .fullscreen(true)
        .on_navigation(|url| url.host_str() == Some("sansaurus.github.io"))
        .build()?;
    Ok(())
})
```

I have not compiled or run this. I also do not know if it blocks `window.open` on Android, so each of the 3 outside link buttons needs its own test.

## Not tested yet

- A real tablet. The tablet I looked at shows `pad7proUltra`, Android 15.0, kernel 3.18.79 and security patch 2024-06-02. The Android version label does not match that old kernel, so check it with `adb shell getprop ro.build.version.release` and check which Chrome and WebView versions it has.
- First launch with no network and no earlier visit (Bubblewrap, and Tauri).
- What the Android Back action does after an outside link opens (Tauri).
- Hiding the status bar and navigation bar in Tauri.
- Screen pinning, lock task mode or MDM kiosk mode.
- Whether our real system is on HTTPS with its own domain. Bubblewrap needs this.

## Setup problems I hit

| Problem | What fixed it |
|---|---|
| `git commit` said author unknown | Set `user.name` and `user.email` |
| GitHub rejected my password on `git push` | Used a personal access token |
| GitHub Pages gave 404 on `/.well-known/assetlinks.json` | Renamed the repo to `<username>.github.io`, turned on Pages, kept the `.nojekyll` file |
| `bubblewrap init` stopped quietly after "Decompressing the JDK" | Used my own JDK 17 with `~/.bubblewrap/config.json` |
| `The provided androidSdk isn't correct` | Linked `~/Android/Sdk/bin` to `cmdline-tools/latest/bin` |
| PC froze during the first Tauri build, and the emulator was very slow | Closed other programs, restarted with lighter emulator options (`-gpu swiftshader_indirect`) |
| Tauri build failed on a JSON error | A missing comma in `tauri.conf.json` |

## Preliminary view

This is not final because I tested only on the emulator.

- If our real system is on HTTPS with its own domain, and the tablets have a current Chrome, Bubblewrap is the simplest. It passed all 4 tests.
- If the system is only on a local network, or the tablet has no Chrome, Tauri is the better fit, but it needs code to block outside links.
- Neither tool locks the Home and Recents buttons.

## Sources

- Chrome autoplay policy: https://developer.chrome.com/blog/autoplay
- Trusted Web Activity and Bubblewrap changes: https://developer.chrome.com/docs/android/trusted-web-activity/whats-new
- wry Android WebView settings: https://docs.rs/crate/wry/latest/source/src/android/kotlin/RustWebView.kt
- Tauri prerequisites: https://v2.tauri.app/start/prerequisites/
