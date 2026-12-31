# mindful. 8.1
Own your attention. An offline Android focus and uninstall-protection app (package `com.mindful`).
Made by Rezoan Hossen, mrhisonline@gmail.com. No `INTERNET` permission.

## Screens
- **Home**: protection status, screen-time graph, Bedtime and Focus status, Quick Focus.
- **Blocking**: Blocklist and Whitelist (Blocklist wins), websites, adult website and word presets (on by default, turning off follows the Time Delay), Reels & Shorts blocker, blocked words.
- **Wellbeing**: today's screen time, app limits, Bedtime, Focus Mode (schedules, Quick Focus, Free time, whitelists).
- **Protection**: Accountability (Time Delay 24/48/72h, pending requests), Uninstall Protection, Lock Period, Prevent DNS Change.
- **Settings**: permissions, app info, Settings Backup (export/import, never includes the PIN or Lock Period), Emergency unlock.

## First setup
Set up your Blocklist and limits first, then turn on permissions in this order:
1. Restricted settings
2. Display over other apps
3. Battery: unrestricted
4. Usage access
5. Autostart (Xiaomi / Redmi)
6. Device admin
7. Accessibility service

If Accessibility is greyed out, open App info, tap the three dots, then Allow restricted settings.
Turn on Uninstall Protection and Lock Period only after everything is enabled.

## Emergency and updating
- **Update / uninstall window**: small download icon beside Uninstall Protection. Typing challenge (about 320 characters, 10 minutes, checked only on Submit), then pause protection for 15, 30 or 60 minutes. Not available during Focus Mode, Bedtime or a Lock Period.
- **Emergency unlock** (small "i" on Protection): typing challenge, then 1, 2, 4 or 6 hours with protection, blocking, limits and Focus paused. The adult website preset stays blocked if it is on.

## New in 6.7
- New Home and Protection tabs; Status merged into Home; simpler section headings.
- New installs start with no blocked apps. Adult presets have on/off switches.

## New in 8.1
- Four tabs: Blocking, Lists, Settings, About. Boxed groups.
- Focus button on Blocking opens Focus, Bedtime and app limits.
- Choose accountability partner menu (Partner PIN or Time Delay).

## New in 8.0
- Emergency unlock text is 180 characters with a few symbols; wrong characters turn red.
- Time pickers use scrolling wheels (1 minute steps).
- Block unsupported browsers and Block newly installed apps (Protection, Advanced area).
- New About tab with Why mindful, philosophy and privacy open.
- Smaller update window icon.

## New in 7.1
- Four tabs: Home, Blocking, Protection, Settings. App limits, Bedtime and Focus open from Home.
- Longer sections open on tap. Uninstall Protection stays visible.

## New in 7.0
- Theme setting in Settings: Phone default (default), Dark, Light. Block screens stay dark.
- About now shows the real version number.

## New in 6.9
- Flat lists with dividers instead of rounded cards.
- Home: protection status, screen time, Start Focus, then Schedule.
- Ad blocker entry at the top of Blocking (Private DNS choices).

## New in 6.8
- Partner PIN or Time Delay (one at a time). PIN applies while Uninstall Protection is on.
- With Partner PIN, Emergency unlock and the update window need the PIN, or a 72 hour wait.
- Emergency unlock is now a small "i" at the bottom of Protection (not in Settings).
- Added dns.adguard-dns.com to the Private DNS presets.

## Build
GitHub Actions (`.github/workflows/build.yml`) builds the debug APK with JDK 17 and Gradle 8.7. Keep `app/mindful.keystore` so updates install over the old app.
