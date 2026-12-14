# Changelog

All notable changes to Muz. Newest first.

## 1.0.91 — 2026-12-14

### 🛠 Improved
- Try androidVr, androidMusic and mweb clients when the first three are refused
- YouTube now rejects the android, ios and tv clients for some videos
- (unplayable / 403). Add three fallback client combos after them.

## 1.0.90 — 2026-12-14

### 🛠 Improved
- Show per-client reason when download formats fail to load
- _getManifest now records why each YouTube client combo (android, ios, tv)
- failed and throws one error listing them. The download options sheet shows
- that detail under the generic message so the real cause is visible.

## 1.0.89 — 2026-11-09

### ✨ New
- Muz Wrapped plays as stories: tap through your month with numbers that count up and colours from your top song.
- A new Muz Wrapped picture on Home that matches your theme.
- The player background slowly moves with colours from the song's cover.
- Lyrics: the current line glows in the cover's colour, the others softly blur.
- Pinch or double-tap the cover in the player to see it full screen.
- The cover grows smoothly from the mini player into the full player.

### 🛠 Improved
- Shimmering placeholders instead of spinners while songs load.
- You tab: your account is back on top; Activity moved under Notifications.
- Profile: the "Your name" label sits neatly above the box.

### 🐞 Fixed
- Swiping the mini player up now opens the player on the first try.
- Search: removed the extra small ✕ inside the search box.

## 1.0.87 — 2026-11-06

### ✨ New
- Listen Together pop-ups: see when friends join or leave, and invite everyone in the playlist with one tap (they get a notification with Join).
- Download all: one button at the top of every playlist downloads the songs you don't have yet.
- Pin playlists to the top of Library and Home (playlist ⋯ › Pin).
- Choose your own cover for shared playlists too.
- Share a playlist straight to Muz friends by email or name.
- The player background takes its colours from the song's cover.

### 🛠 Improved
- Player: a short, bold song name on the left (Spotify style); the bars stop when the song is paused.
- Songs you download now play from the download inside your playlists.

### 🐞 Fixed
- Listen Together: listeners can't accidentally change the song any more (a message explains why), and Android listeners now follow the host's songs even when Muz is in the background.

## 1.0.85 — 2026-11-06

### 🐞 Fixed
- Android: Muz closed straight away (“Muz keeps stopping”) in 1.0.83 and 1.0.84. It opens normally again.

## 1.0.84 — 2026-11-06

### ✨ New
- Import playlists (Premium): Library › ⋯ › Import playlist. Paste a Spotify link (from Spotify or WhatsApp) or choose a playlist file (CSV from Exportify / TuneMyMusic). Muz finds every song on YouTube and lets you check the matches before saving.

## 1.0.83 — 2026-11-06

### ✨ New
- Invite people to a shared playlist by their email or name (they get an invite with Accept / Decline)
- You › Activity: invites, friends playing your playlists and new songs they add
- Notifications for shared playlists, with switches for each kind and muting of people or playlists

## 1.0.81 — 2026-11-02

### ✨ New
- A brand-new Search page: colourful category tiles with artist photos (they stay on your phone for offline), tap one to search it
- Search mode: the bar slides up, a round ✕ appears, and you can switch between Online and your Library; recent searches are remembered
- Voice search: tap the mic and say a song or an artist
- The mini player is now a floating glass bar: drag it up to open the full player, swipe the full player down to shrink it back, swipe the bar left / right for next / previous

## 1.0.80 — 2026-11-02

### ✨ New
- Heart any song: it goes straight into your new Liked Songs playlist (with a little vibration)
- Swipe a downloaded song or video to the left to delete it from Muz and Photos (asks first)
- Your own covers: pick a photo as the cover of any song or playlist (⋮ menu)
- You › Customize: app icons (Premium), glass transparency, Muz logo colour, Wrapped on Home on / off and the starter animation on / off
- New video player: tap for controls, ±10 seconds, heart and ⋮ menu, and a proper full screen with a seek bar, loop, background and queue

### 🛠 Improved
- Menus and questions are now frosted glass and sit flush with the bottom of the screen
- Song covers are no longer zoomed in
- Tapping Home takes you back to the top of Home
- Swipe a finished download to the left to clear it from the Downloads list

### 🐞 Fixed
- Videos no longer pause for a second when you leave the app (they carry on in the Dynamic Island)
- Android: swiping back from the edge of the screen no longer freezes the page

## 1.0.77 — 2026-10-31

### 🐞 Fixed
- M4A audio downloads no longer fail with a "PlatformException" when they finish
- HD video downloads (merged video + sound) finish properly too

## 1.0.76 — 2026-10-17

### ✨ New
- A message from Muz pops up when your plan changes (for example when Premium is switched on)
- Your account shows each device by its model (e.g. iPhone 13, Samsung A30s)

## 1.0.75 — 2026-10-16

### ✨ New
- Optional Muz account: sign in with Google or email + password (You › Account)
- Muz Premium (Rs 199 a month or Rs 1,499 a year): unlimited downloads, HD video, equalizer, crossfade, Listen Together hosting, Wrapped sharing and 5 devices
- Pay with Easypaisa and send the transaction ID on WhatsApp from the app
- Account screen: your plan, your devices (sign one out remotely), change password, delete account

## 1.0.74 — 2026-10-16

### ✨ New
- Welcome screens for new users: pick favourite artists and moods so Home has music for you from day one
- Muz Wrapped: your top songs, top artists and minutes each month, as a picture you can share
- Listening history and a Recently played row on Home
- Smart Radio: when your queue ends, Muz keeps playing similar songs
- Crossfade (0–12 seconds) and gap-free start of the next streamed song
- Equalizer with Bass Boost, Vocal, Qawwali, Treble, Pop, Rock and Night presets, plus your own curve (Android)
- Notifications for new songs from your favourite artists and for new Muz versions
- Android home-screen widget with artwork and play / pause / next / previous
- Privacy Policy and Terms of Use in the app and on the website

### 🛠 Improved
- Clear "No internet", "Song unavailable" and "No results" screens with a Try again button
- An offline bar shows when there is no connection (downloads still play)
- Crash reports help fix problems faster

## 1.0.73 — 2026-10-15

### 🐞 Fixed
- **Android:** downloaded songs and videos now play (they stayed paused before).
- **Android:** you feel a short vibration when you add a song to the queue.

## 1.0.72 — 2026-10-15

### 🛠 Improved
- **Android:** a clearer, more see-through glass tab bar that floats over the content, edge to edge.

### 🐞 Fixed
- **Android:** songs now play — downloaded and streamed songs no longer close the app.
- **Android:** fixed "App not installed" on some phones (such as Samsung Galaxy on Android 11); the download is also about half the size.

## 1.0.71 — 2026-10-15

### 🐞 Fixed
- **Android:** fixed "App not installed" on some phones (such as Samsung Galaxy on Android 11); the download is also about half the size.

## 1.0.70 — 2026-10-15

### ✨ New
- **Muz for Android** — the full app on Android phones, with playback controls in the notification and on the lock screen. Download **Muz.apk** below.

### 🛠 Improved
- **Mac:** music keeps playing when you close the window — control it from **Control Center › Now Playing**, the media keys, or by right-clicking Muz in the Dock. Click the Dock icon to bring the window back; quit with ⌘Q.

## 1.0.68 — 2026-10-15

### ✨ New
- The official Muz website — [muzwebsite.vercel.app](https://muzwebsite.vercel.app) — linked from **You › About**.

### 🛠 Improved
- "Check for updates" now opens the Muz website for install help.

## 1.0.67 — 2026-10-15

### 🛠 Improved
- Updates now come from the official Muz download page, with checksums for every file.
- Faster, more reliable start-up checks.

## 1.0.65 — 2026-10-14

### ✨ New
- **Listen Together** — join a shared playlist session and hear the same song at the same moment as your friends.
- Developer credits with Instagram link in **About**.

### 🛠 Improved
- Home carousel shows three full cards on wide screens (Mac).
- About › "What you can do" cards redesigned.

## 1.0.64 — 2026-10-13

### ✨ New
- **Muz for Mac** — one universal app for Apple chips and Intel, with sidebar, menu bar and keyboard shortcuts.

## 1.0.57 — 2026-10-13

### ✨ New
- **Dark mode** — follow the iPhone or pick Light / Dark yourself.
- Profile picture (avatar) on the **You** tab.
- **Stream** button in search results — play instantly without downloading.
- Recently streamed songs in your library.
- **About** page.
- Artist pictures available offline.

## 1.0.56 — 2026-10-13

### ✨ New
- **Shared playlists** — share a playlist with a code; friends can join and edit together live.

## 1.0.55 — 2026-10-12

### ✨ New
- Versioned releases with a SideStore / AltStore source.
- **You › About › Check for updates** and an update badge on the **You** tab.
