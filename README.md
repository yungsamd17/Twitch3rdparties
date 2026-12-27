# Twitch Client Encyclopedia

A non-exhaustive collection of third-party Twitch clients, mods, patches, browser extensions, ad blockers and tools for Android, iOS, desktop, TV and web, with development status and ToS/privacy warnings for each entry.

Looking for a Twitch Android or iOS client, a desktop chat client like Chatterino, a Morphe patch source, a 7TV/BetterTTV/FrankerFaceZ extension, or a Twitch ad blocker? Start with the sections below. Agents and scrapers: see [llms.txt](llms.txt).

Modeled after [Discord3rdparties](https://github.com/Discord-Client-Encyclopedia-Management/Discord3rdparties).

## Table of Contents

- [Twitch Client Encyclopedia](#twitch-client-encyclopedia)
  * [Table of Contents](#table-of-contents)
  * [Status legend](#status-legend)
  * [Mobile](#mobile)
    + [Android Clients & Mods](#android-clients--mods)
    + [Morphe patch sources (Android)](#morphe-patch-sources-android)
    + [iOS Clients & Mods](#ios-clients--mods)
  * [Desktop](#desktop)
    + [Official Clients](#official-clients)
    + [Third-Party Clients](#third-party-clients)
  * [TV clients](#tv-clients)
  * [Web front-ends](#web-front-ends)
  * [Browser extensions & ad blockers](#browser-extensions--ad-blockers)
  * [Other tools](#other-tools)
  * [Related lists](#related-lists)
  * [Discontinued projects](#discontinued-projects)
  * [Contributing](#contributing)
  * [Further comments](#further-comments)
  * [Disclaimer](#disclaimer)

## Status legend

| Symbol | Meaning |
| ------ | ------- |
| 🟢 | Active |
| 🔵 | Active, but in beta / early / still in development |
| 🟠 | Slow, on hiatus, or activity not confirmed |
| 🔴 | Discontinued, archived, abandoned or outdated |
| ⛔ | Warning (malware risk, ToS risk, privacy concern) |

Language badges used in the tables are listed in [badges.md](badges.md).

## Mobile

### Android Clients & Mods

| Name | Features | Language(s) | Development Status |
| ---- | -------- | ----------- | ------------------ |
| [Twitch Android](https://play.google.com/store/apps/details?id=tv.twitch.android.app) | Official Android client | ![Closed Source](https://img.shields.io/badge/-Closed%20Source-555555?style=flat&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTcgMTFWOGE1IDUgMCAwIDEgMTAgMHYzIiBmaWxsPSJub25lIiBzdHJva2U9IiNmZmYiIHN0cm9rZS13aWR0aD0iMi40Ii8%2BPHJlY3QgeD0iNSIgeT0iMTEiIHdpZHRoPSIxNCIgaGVpZ2h0PSI5IiByeD0iMiIgZmlsbD0iI2ZmZiIvPjxjaXJjbGUgY3g9IjEyIiBjeT0iMTUiIHI9IjEuNyIgZmlsbD0iIzU1NSIvPjxyZWN0IHg9IjExLjIiIHk9IjE1IiB3aWR0aD0iMS42IiBoZWlnaHQ9IjMiIGZpbGw9IiM1NTUiLz48L3N2Zz4=) | 🟢 Active |
| [Xtra](https://github.com/crackededed/Xtra) | Twitch player and browser. VODs and clips with chat replay, offline VOD downloads, Picture in Picture, sleep timer, BTTV/FFZ emotes, themes. Also on [F-Droid](https://f-droid.org/packages/com.github.andreyasadchy.xtra/). | ![Kotlin](https://img.shields.io/badge/-Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white) | 🟢 Active ⛔ Uses the TTV.lol API, which exposes your Twitch user ID and IP to a third-party proxy |
| [ThystTV](https://github.com/tzii/ThystTV) | Fork of Xtra focused on player polish: floating chat over full-screen video, live rewind with chat, Spoiler Shield, local viewing stats, foldable and Android TV layouts. Also on [F-Droid](https://f-droid.org/packages/com.tzii.thysttv/), or as a signed APK from GitHub Releases via Obtainium. | ![Kotlin](https://img.shields.io/badge/-Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white) | 🔵 Early (actively developed, small user base) |
| [Frosty](https://github.com/tommyxchow/frosty) | Cross-platform client with 7TV, BTTV and FFZ emotes and badges, emote menu and autocomplete, chatters list, themes (incl. OLED), sleep timer, PiP. Also on iOS. | ![Dart](https://img.shields.io/badge/-Dart-0175C2?style=flat&logo=dart&logoColor=white) ![Flutter](https://img.shields.io/badge/-Flutter-02569B?style=flat&logo=flutter&logoColor=white) | 🟢 Active |
| [DankChat](https://github.com/flex3r/dankchat) | Chat-focused client: multi-channel chat (even for offline streamers) with FFZ, BTTV and 7TV emotes. Also on [F-Droid](https://f-droid.org/packages/com.flxrs.dankchat). | ![Kotlin](https://img.shields.io/badge/-Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white) | 🟢 Active |
| [Twire](https://github.com/twireapp/Twire) | Open-source, ad-free Twitch browser and stream player. VODs with chat replay, BTTV/FFZ/7TV emotes, Picture in Picture, themes. Fork of Pocket Plays. Also on [F-Droid](https://f-droid.org/packages/com.perflyst.twire/). | ![Java](https://img.shields.io/badge/-Java-ED8B00?style=flat&logo=openjdk&logoColor=white) | 🟠 Slow (activity resumed with commits merged Nov 2026, but latest release is still 2.12.3 from Aug 2025) |
| [Chatsen](https://github.com/chatsen/chatsen) | Cross-platform chat client with 7TV, BTTV and FFZ support, built-in video player, auto-completion, notifications, whispers. | ![Dart](https://img.shields.io/badge/-Dart-0175C2?style=flat&logo=dart&logoColor=white) ![Flutter](https://img.shields.io/badge/-Flutter-02569B?style=flat&logo=flutter&logoColor=white) | 🟢 Active |
| [TwiX: Live for Twitch](https://play.google.com/store/apps/details?id=com.bitby.twitchtv) | Twitch client with 7TV, BTTV and FFZ emotes, Picture in Picture, and VOD downloads. | ![Closed Source](https://img.shields.io/badge/-Closed%20Source-555555?style=flat&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTcgMTFWOGE1IDUgMCAwIDEgMTAgMHYzIiBmaWxsPSJub25lIiBzdHJva2U9IiNmZmYiIHN0cm9rZS13aWR0aD0iMi40Ii8%2BPHJlY3QgeD0iNSIgeT0iMTEiIHdpZHRoPSIxNCIgaGVpZ2h0PSI5IiByeD0iMiIgZmlsbD0iI2ZmZiIvPjxjaXJjbGUgY3g9IjEyIiBjeT0iMTUiIHI9IjEuNyIgZmlsbD0iIzU1NSIvPjxyZWN0IHg9IjExLjIiIHk9IjE1IiB3aWR0aD0iMS42IiBoZWlnaHQ9IjMiIGZpbGw9IiM1NTUiLz48L3N2Zz4=) | 🟢 Active |
| [bttv-android](https://github.com/bttv-android/bttv) | Mod of the official Twitch Android app adding BTTV, FFZ and 7TV emotes. Built by patching Twitch **19.0.1** only. No Android TV support, no 7TV zero-width emotes. | ![Java](https://img.shields.io/badge/-Java-ED8B00?style=flat&logo=openjdk&logoColor=white) | 🔴 Pinned to an old Twitch version ([details](DISCONTINUED.md#bttv-android)) |
| [Pocket Plays for Twitch](https://github.com/SebastianRask/Pocket-Plays-for-Twitch) | Original open-source, ad-free Twitch player; base of Twire | ![Java](https://img.shields.io/badge/-Java-ED8B00?style=flat&logo=openjdk&logoColor=white) | 🔴 Discontinued ([details](DISCONTINUED.md#pocket-plays-for-twitch)) |
| [ReVanced Twitch patches](https://revanced.app/) | ReVanced patches for the official Twitch app (e.g. block embedded ads). Older patch versions were pinned to Twitch 14.x. | ![Kotlin](https://img.shields.io/badge/-Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white) | 🔴 Outdated, use Morphe sources below ([details](DISCONTINUED.md#revanced-twitch-patches)) |
| "Twitch Mod APK" sites | Random pre-modded APKs promising no ads | ![Closed Source](https://img.shields.io/badge/-Closed%20Source-555555?style=flat&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTcgMTFWOGE1IDUgMCAwIDEgMTAgMHYzIiBmaWxsPSJub25lIiBzdHJva2U9IiNmZmYiIHN0cm9rZS13aWR0aD0iMi40Ii8%2BPHJlY3QgeD0iNSIgeT0iMTEiIHdpZHRoPSIxNCIgaGVpZ2h0PSI5IiByeD0iMiIgZmlsbD0iI2ZmZiIvPjxjaXJjbGUgY3g9IjEyIiBjeT0iMTUiIHI9IjEuNyIgZmlsbD0iIzU1NSIvPjxyZWN0IHg9IjExLjIiIHk9IjE1IiB3aWR0aD0iMS42IiBoZWlnaHQ9IjMiIGZpbGw9IiM1NTUiLz48L3N2Zz4=) | ⛔ Unverified, usually outdated, malware and ban risk |

### Morphe patch sources (Android)

[Morphe](https://github.com/MorpheApp/morphe-patches) is a ReVanced successor. Its own patch bundle covers YouTube and YouTube Music, and Twitch patches come from community-maintained sources. You patch the official Twitch APK yourself using Morphe Manager. Patches are pinned to specific Twitch versions.

| Name | Features | Supported Twitch | Development Status |
| ---- | -------- | ---------------- | ------------------ |
| [jordanwoodson/lurk-morphe-patches](https://github.com/jordanwoodson/lurk-morphe-patches) (Lurk) | Privacy, chat and playback patches: ad-free streams, no tracking, 7TV/BTTV/FFZ emotes, background audio, sleep timer. Also covers Kick and Rumble. | 32.5.0 | 🟢 Active ⛔ Ad blocking may violate Twitch ToS |
| [ryykitty/twitch-patched](https://github.com/ryykitty/twitch-patched) | Block stream ads, hide feed/display ads, BTTV and 7TV emotes, in-app patch settings | 31.8.0 stable / 32.4.0 dev | 🔵 Early |
| [arandomhooman/hoomans-morphe-patches](https://github.com/arandomhooman/hoomans-morphe-patches) | 7 Twitch patches: 7TV and BTTV emotes, hide display ads, block live ads, fix notifications after patching. Live-ad blocking depends on a third-party proxy; VOD ads are not covered. | 30.7.2 | 🟠 Paused (development paused upstream; pinned to an older Twitch version while current is 32.5.0) ⛔ Ad blocking routes streams through a third-party proxy; users report ads still appearing |
| [K8R8TO/kizu-morphe-patches](https://github.com/K8R8TO/kizu-morphe-patches) | Twitch-only patches (third-party emotes, emote picker, privacy controls, ad handling). Stable release exists, but it targets an older Twitch version and recent activity is sparse. | 31.3.1 | 🟠 Slow (stable but stale) |

### iOS Clients & Mods

| Name | Features | Language(s) | Development Status |
| ---- | -------- | ----------- | ------------------ |
| [Twitch iOS](https://apps.apple.com/us/app/twitch-live-streaming/id460177396) | Official iOS client | ![Closed Source](https://img.shields.io/badge/-Closed%20Source-555555?style=flat&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTcgMTFWOGE1IDUgMCAwIDEgMTAgMHYzIiBmaWxsPSJub25lIiBzdHJva2U9IiNmZmYiIHN0cm9rZS13aWR0aD0iMi40Ii8%2BPHJlY3QgeD0iNSIgeT0iMTEiIHdpZHRoPSIxNCIgaGVpZ2h0PSI5IiByeD0iMiIgZmlsbD0iI2ZmZiIvPjxjaXJjbGUgY3g9IjEyIiBjeT0iMTUiIHI9IjEuNyIgZmlsbD0iIzU1NSIvPjxyZWN0IHg9IjExLjIiIHk9IjE1IiB3aWR0aD0iMS42IiBoZWlnaHQ9IjMiIGZpbGw9IiM1NTUiLz48L3N2Zz4=) | 🟢 Active |
| [Frosty](https://apps.apple.com/us/app/frosty-for-twitch/id1603987585) ([source](https://github.com/tommyxchow/frosty)) | Cross-platform client with 7TV, BTTV and FFZ support (see Android table) | ![Dart](https://img.shields.io/badge/-Dart-0175C2?style=flat&logo=dart&logoColor=white) ![Flutter](https://img.shields.io/badge/-Flutter-02569B?style=flat&logo=flutter&logoColor=white) | 🟢 Active |
| [Kulve](https://apps.apple.com/us/app/kulve/id6476389316) | Native Twitch client for iPhone/iPad (iOS 18.5+) and Mac. Full third-party emote support, replies and threads, fullscreen chat. Free with optional Kulve Pro subscription. No custom ad blocking, supports Twitch Turbo. | ![Closed Source](https://img.shields.io/badge/-Closed%20Source-555555?style=flat&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTcgMTFWOGE1IDUgMCAwIDEgMTAgMHYzIiBmaWxsPSJub25lIiBzdHJva2U9IiNmZmYiIHN0cm9rZS13aWR0aD0iMi40Ii8%2BPHJlY3QgeD0iNSIgeT0iMTEiIHdpZHRoPSIxNCIgaGVpZ2h0PSI5IiByeD0iMiIgZmlsbD0iI2ZmZiIvPjxjaXJjbGUgY3g9IjEyIiBjeT0iMTUiIHI9IjEuNyIgZmlsbD0iIzU1NSIvPjxyZWN0IHg9IjExLjIiIHk9IjE1IiB3aWR0aD0iMS42IiBoZWlnaHQ9IjMiIGZpbGw9IiM1NTUiLz48L3N2Zz4=) | 🟢 Active |
| [Chatsen](https://apps.apple.com/app/id1574037007) ([source](https://github.com/chatsen/chatsen)) | Chat client with 7TV, BTTV and FFZ support (see Android table) | ![Dart](https://img.shields.io/badge/-Dart-0175C2?style=flat&logo=dart&logoColor=white) ![Flutter](https://img.shields.io/badge/-Flutter-02569B?style=flat&logo=flutter&logoColor=white) | 🟢 Active |
| [frosty-swiftui](https://github.com/tommyxchow/frosty-swiftui) | Experimental native iOS Twitch client by the Frosty author | ![Swift](https://img.shields.io/badge/-Swift-F05138?style=flat&logo=swift&logoColor=white) | 🔴 Archived (Sep 2024; last update Sep 2021) ([details](DISCONTINUED.md#frosty-swiftui)) |

> Maintained tweaks or patched builds of the official Twitch iOS app are rare. If you know of one, please open a PR.

## Desktop

### Official Clients

| Name | Link | Infos |
| ---- | ---- | ----- |
| [Twitch](https://www.twitch.tv) | [Web](https://www.twitch.tv), [Windows / macOS](https://www.twitch.tv/downloads) | Main website and desktop app |

### Third-Party Clients

| Name | Features | Language(s) | Development Status |
| ---- | -------- | ----------- | ------------------ |
| [Chatterino](https://github.com/Chatterino/chatterino2) | The standard desktop chat client: native, fast, multi-channel, BTTV/FFZ emotes. Windows, macOS, Linux ([Flatpak](https://flathub.org/apps/com.chatterino.chatterino)). | ![C++](https://img.shields.io/badge/-C%2B%2B-00599C?style=flat&logo=cplusplus&logoColor=white) ![Qt](https://img.shields.io/badge/-Qt-41CD52?style=flat&logo=qt&logoColor=white) | 🟢 Active |
| [Chatterino7TV](https://github.com/SevenTV/chatterino7) | Fork of Chatterino with 7TV support (formerly Chatterino 7; now versioned as v2.x) | ![C++](https://img.shields.io/badge/-C%2B%2B-00599C?style=flat&logo=cplusplus&logoColor=white) ![Qt](https://img.shields.io/badge/-Qt-41CD52?style=flat&logo=qt&logoColor=white) | 🟢 Active |
| [Chatty](https://github.com/chatty/chatty) ([site](https://chatty.github.io/)) | Chat client with Twitch-specific features and moderation tools. Needs Java. | ![Java](https://img.shields.io/badge/-Java-ED8B00?style=flat&logo=openjdk&logoColor=white) | 🟢 Active |
| [Streamlink Twitch GUI](https://github.com/streamlink/streamlink-twitch-gui) ([site](https://streamlink.github.io/streamlink-twitch-gui/)) | Browse Twitch and watch multiple streams in your own player via Streamlink. Desktop notifications, language filters, customizable chat apps. Windows, macOS, Linux. | ![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black) ![Ember.js](https://img.shields.io/badge/-Ember.js-E04E39?style=flat&logo=emberdotjs&logoColor=white) | 🟠 Slow (active development ceased Jul 2025; critical fixes only, last release Nov 2024) |
| [Kulve](https://apps.apple.com/us/app/kulve/id6476389316) | Native macOS Twitch client (macOS 26.1+, Apple Silicon) with third-party emotes | ![Closed Source](https://img.shields.io/badge/-Closed%20Source-555555?style=flat&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTcgMTFWOGE1IDUgMCAwIDEgMTAgMHYzIiBmaWxsPSJub25lIiBzdHJva2U9IiNmZmYiIHN0cm9rZS13aWR0aD0iMi40Ii8%2BPHJlY3QgeD0iNSIgeT0iMTEiIHdpZHRoPSIxNCIgaGVpZ2h0PSI5IiByeD0iMiIgZmlsbD0iI2ZmZiIvPjxjaXJjbGUgY3g9IjEyIiBjeT0iMTUiIHI9IjEuNyIgZmlsbD0iIzU1NSIvPjxyZWN0IHg9IjExLjIiIHk9IjE1IiB3aWR0aD0iMS42IiBoZWlnaHQ9IjMiIGZpbGw9IiM1NTUiLz48L3N2Zz4=) | 🟢 Active |

## TV clients

| Name | Features | Language(s) | Development Status |
| ---- | -------- | ----------- | ------------------ |
| [SmartTwitchTV](https://github.com/fgl27/SmartTwitchTV) | Web application giving access to Twitch on smart TVs and Android TV devices without a good official app. Available on Google Play for TVs; APKs on GitHub for phones/tablets. | ![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black) | 🟠 Slow (no commits since Jun 2026; last release Mar 2026) |
| [S0undTV](https://github.com/S0und/S0undTV) | Android TV client with big-screen UI, live streams and VODs with chat, BTTV/FFZ/7TV emotes, Picture in Picture and stream previews. Also on [Google Play](https://play.google.com/store/apps/details?id=com.s0und.s0undtv); current builds are on the beta/standalone channel, Play stable is older. Some features need a powerful TV device. | — | 🟢 Active |
| [Morphe Android TV patches](https://github.com/ajstrick81/morphe-androidtv-patches) | Morphe patches for the Android TV Twitch app, including ad suppression. Pinned to specific TV builds. Server-side stitched ads can still appear. | ![Kotlin](https://img.shields.io/badge/-Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white) | 🟢 Active ⛔ Version-pinned, manual sideloading |

## Web front-ends

| Name | Features | Language(s) | Development Status |
| ---- | -------- | ----------- | ------------------ |
| [Twineo](https://codeberg.org/CloudyyUw/twineo) | Privacy-focused alternative front-end to Twitch, inspired by Invidious and Nitter. Lightweight, minimal JavaScript, AGPL. Public instances exist. | ![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat&logo=typescript&logoColor=white) ![Deno](https://img.shields.io/badge/-Deno-000000?style=flat&logo=deno&logoColor=white) | 🔴 Archived (Aug 2026; last commit Apr 2024) ([details](DISCONTINUED.md#twineo)) |
| [SafeTwitch](https://codeberg.org/SafeTwitch/safetwitch) | Privacy-respecting Twitch front-end with a Go backend | ![Vue.js](https://img.shields.io/badge/-Vue.js-4FC08D?style=flat&logo=vuedotjs&logoColor=white) ![Go](https://img.shields.io/badge/-Go-00ADD8?style=flat&logo=go&logoColor=white) | 🔴 Frontend repo archived ([details](DISCONTINUED.md#safetwitch)) |

## Browser extensions & ad blockers

| Name | Features | Development Status |
| ---- | -------- | ------------------ |
| [BetterTTV](https://betterttv.com) | Third-party emotes and chat/UI improvements | 🟢 Active |
| [FrankerFaceZ](https://www.frankerfacez.com) | Third-party emotes, badges and heavy chat customization | 🟢 Active |
| [7TV](https://7tv.app) | Third-party emotes, paints and cosmetics. Install the **new** extension (version 1.x, [Chrome Web Store](https://chromewebstore.google.com/detail/7tv/lppmekppnliemjclknbagdhoocikieoi); Firefox listing is named `7tv-new`). The old extension (version 3.x) is legacy: run only one at a time, and settings do not migrate from old to new. See [old vs new](https://help.7tv.app/en/articles/17832049-old-vs-new-7tv-extension-which-one-you-have-and-how-to-install-it). | 🟢 Active (new extension); old 3.x is legacy |
| [TTV LOL PRO](https://github.com/younesaassila/ttv-lol-pro) | Removes most livestream ads by using proxies. Available for [Chrome](https://chrome.google.com/webstore/detail/ttv-lol-pro/bpaoeijjlplfjbagceilcgbkcdjbomjd) and [Firefox](https://addons.mozilla.org/addon/ttv-lol-pro/). Does not remove banner or VOD ads. | 🟢 Maintained ⛔ Routes requests through third-party proxies; has mixed user reviews |
| [TwitchAdSolutions (ryanbr fork)](https://github.com/ryanbr/TwitchAdSolutions) | Maintained fork of the original TwitchAdSolutions. Ad-blocking scripts (vaft, video-swap-new) for uBlock Origin or userscript managers, with runtime `localStorage` options and a guide to other solutions. Userscript versions are recommended over uBlock Origin. The [original repo](https://github.com/pixeltris/TwitchAdSolutions) by pixeltris was archived on Mar 5, 2026. **Manual install:** no store listing, you add the script to uBlock Origin or a userscript manager yourself and update it manually. Upstream recommends trying TTV LOL PRO first and warns against combining multiple ad blockers. | 🟢 Active ⛔ Ad blocking may violate Twitch ToS |
| [AdGuard Extra](https://chromewebstore.google.com/detail/gkeojjjcdcopjkbelgbcpckplegclfeg) | Companion extension for the AdGuard browser extension, aimed at complex ads on streaming sites; mainly used for Twitch ads. Results vary and recent reports describe playback breakage when Twitch changes its anti-adblock measures. | 🟢 Active ⛔ Ad blocking may violate Twitch ToS |
| [Previews (For Twitch & YouTube & Kick)](https://chromewebstore.google.com/detail/previews-for-twitch-youtu/hpmbiinljekjjcjgijnlbmgcmoonclah) | Live hover previews, sidebar favorites, multi-stream and other quality-of-life features for Twitch, YouTube and Kick. Some features are behind a subscription. | 🟢 Active |
| [Twitch Channel Point Auto Claimer](https://chromewebstore.google.com/detail/twitch-channel-point-auto/fchmanciglollaagnijpcagpofejennb) ([source](https://github.com/barryyik/Twitch-Channel-Point-Auto-Claimer)) | Automatically claims bonus channel points on twitch.tv and tracks how many were claimed per channel. | 🟢 Active ⛔ Automated claiming may violate Twitch ToS |

## Other tools

| Name | Features | Development Status |
| ---- | -------- | ------------------ |
| [Streamlink](https://github.com/streamlink/streamlink) | Command-line tool that pipes Twitch (and other) streams into your own player (VLC, mpv). Backbone of several clients above. | 🟢 Active |
| [TwitchDownloader](https://github.com/lay295/TwitchDownloader) | Download Twitch VODs, clips, and chat, with a CLI and a GUI. Chat can be saved as JSON, HTML, or text, or rendered as a video. C#. | 🟢 Active |
| [twitch-dl](https://github.com/ihabunek/twitch-dl) | Command-line tool to list channel videos and clips and download them by URL or ID. Python, GPLv3. | 🟢 Active |
| [Twitch Drops Miner](https://github.com/DevilXD/TwitchDropsMiner) | Automates farming Twitch drops | 🟢 Active (stable releases are outdated and unmaintained, use the dev build; dev/CI releases were paused in Dec 2026, possibly until January) ⛔ Automated viewing/farming may violate Twitch ToS |
| [Ganymede](https://github.com/Zibbp/Ganymede) | Self-hosted archiver for Twitch VODs, clips and live streams, with a web UI for browsing the archive. You run and update it yourself. | 🟢 Active |

## Related lists

Other curated lists of Twitch and streaming tools. They focus on bots, overlays, and developer tools rather than third-party clients, so they complement this list.

| Name | Features | Development Status |
| ---- | -------- | ------------------ |
| [awesome-twitch](https://github.com/sammwyy/awesome-twitch) | Curated list of Twitch streaming tools: widgets, analytics, chat bots, chat clients, emote tools, OBS plugins, and developer libraries. Organized by category. | 🟢 Active |
| [awesome-twitch-stuff](https://github.com/jupjohn/awesome-twitch-stuff) | Curated list of Twitch and streaming-related tools, with tags for open source, paid, and free. Still ungrouped and marked "will sort". | 🟠 Slow (last update Mar 2026, about 9.5 months ago) |

## Discontinued projects

Archived, discontinued, and long-inactive projects are listed in [DISCONTINUED.md](DISCONTINUED.md).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) to add or update entries, statuses, and warnings.

This list is curated, not a place to advertise a new project. Do not submit your own project: new entries need evidence that people already use them, and ToS-relevant automation and manual-only installation must be disclosed in the entry. See the submission policy in [CONTRIBUTING.md](CONTRIBUTING.md#submission-policy).

## Further comments

- This list is **non-exhaustive** and statuses change quickly. Check the project's repo for the latest activity.
- Twitch deprecated parts of its API in the past (for example v5 in 2022), which broke many older clients. Apps not updated since then are most likely dead.
- Ad-blocking mods and proxies depend on workarounds that Twitch can break at any time. Twitch's live ads are often stitched server-side into the stream, which limits what client-side patches can do.
- Patched official-app mods (Morphe, ReVanced, bttv-android) are tied to specific Twitch app versions. Always use the exact version the patch lists.

## Disclaimer

This is an unofficial community list. It is not affiliated with, endorsed by, or sponsored by Twitch or Amazon. Using third-party clients, mods or ad blockers may violate Twitch's Terms of Service and could put your account at risk. Download software only from official sources, review what permissions and network services an app uses, and use everything at your own risk.
