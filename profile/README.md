<div align="center">

# ko client for deadshot.io

**tiny native client. no electron tax.**

[![download](https://img.shields.io/badge/DOWNLOAD-KO%20CLIENT%20(.zip)-FF4655?style=for-the-badge&logo=windows&logoColor=white)](https://download.ko-client.online/releases/latest/KO-Client.zip)
[![website](https://img.shields.io/badge/SITE-KO--CLIENT.ONLINE-151820?style=for-the-badge&logo=googlechrome&logoColor=white)](https://ko-client.online/)
[![discord](https://img.shields.io/badge/DISCORD-JOIN-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.com/invite/nY2gbDjy)
[![godot](https://img.shields.io/badge/ENGINE-GODOT%204.7-478CBF?style=for-the-badge&logo=godotengine&logoColor=white)](https://godotengine.org/)
[![license](https://img.shields.io/badge/LICENSE-MIT-22C55E?style=for-the-badge)](https://ko-client.online/terms-of-service)

<br/>

<a href="https://ko-client.online/">
  <img src="https://ko-client.online/assets/og-splash.jpg" alt="ko client preview" width="100%" />
</a>

</div>

---

## why bother

- **actual game engine (godot 4.7)** — not another chrome / electron / webview wrapper eating half ur ram
- **potato mode & max fps** — `very low (max fps)` preset, low shader mode, 256px textures, turn off smoke/blood/weather fx, low-cpu audio, auto `gl_compatibility` fallback on weak gpus, fps cap up to 480 or unlimited
- **custom res & aspect ratios** — `4:3 stretched`, `5:4 stretched`, `16:10 stretched`, `4:3 black bars`, or native (4:3 stretched = ~33% wider enemies)
- **custom color presets** — built-in nvidia-style color grading (`valorant pro`, `high visibility`, `vivid`, or custom vibrance / brightness / contrast / gamma sliders)
- **footstep audio boost** — dedicated enemy footstep bus (up to 200% vol, never cut off by gunshots) + separate gunshot volume slider
- **deep crosshair & visibility tweaks** — separate custom crosshairs for hipfire, ar dot, and smg holo + enemy outline colors (`red`, `yellow`, `purple`) + left-hand viewmodel + separate hip/ads/scope sens
- **all gun skins unlocked** — every skin ready out of the box with 3d locker preview
- **plugins, mods & aim training** — custom hud, fx, sound booster, aim training modes, and more
- **zero ads** — no popups, no banners, no browser tab clutter
- **portable zip + auto update** — unzip once (~25.6 mb) and forget about it

---

## vs other clients

| | **ko client** | haveli | omniverse | chrome |
| --- | --- | --- | --- | --- |
| **engine** | **native godot 4.7** | edge webview2 | electron (chromium) | browser tab |
| **low-end fps & ram** | **best fps, lowest ram** | edge overhead | heavy chromium tax | lag spikes |
| **stretched & color** | **4:3 / 5:4 / 16:10 + valorant pro** | nah | nah | nah |
| **footstep boost** | **dedicated enemy step bus** | nah | nah | nah |
| **gun skins** | **all unlocked** | manual swap | manual swap | locked |
| **plugins / mods** | **full plugins (hud, fx, aim training...)** | crosshair + skin swap | css + img swap | nah |
| **ads** | **none** | adblock | adblock | banners & video ads |
| **install** | **portable zip** | installer | installer | web |
| **open source** | **yep (mit)** | closed | yep | no |

---

## how to run (win 10 / 11 x64 — linux & mobile soon)

1. grab [`KO-Client.zip`](https://download.ko-client.online/releases/latest/KO-Client.zip) (~25.6 mb)
2. unzip anywhere
3. run `KO-Client.exe` — loader grabs the latest packs automatically and boots straight into the game

> [!TIP]
> u dont need to redownload the zip for updates, the loader handles it on startup. linux & mobile builds are coming soon.

---

## faq

<details>
<summary>does it actually boost fps on potato laptops?</summary>

yeah. running natively on windows instead of inside chrome cuts a ton of cpu/ram overhead, plus u get potato mode (`very low` preset, low shaders, fx toggles), auto `gl_compatibility` fallback, and zero browser ads.

</details>

<details>
<summary>do i have to redownload every update?</summary>

nope. extract the portable zip once and `KO-Client.exe` updates automatically when u launch it.

</details>

<details>
<summary>can i use my normal deadshot.io account?</summary>

yes, just log in like normal (google sign-in uses local rfc 8252 pkce — tokens never leave ur pc). all gun skins are unlocked inside ko client too.

</details>

<details>
<summary>is there telemetry? can i turn it off?</summary>

starting in v1.0.2, anonymous hardware/fps/crash stats go to posthog under a random local `install_id` (zero account data, secrets redacted) so we can fix crashes on weak laptops. hate it? launch with `KO-Client.exe --no-telemetry` and it sends nothing.

</details>

---

## links

- site: [ko-client.online](https://ko-client.online/) · [privacy](https://ko-client.online/privacy) · [tos](https://ko-client.online/terms-of-service) · [llms.txt](https://ko-client.online/llms.txt)
- discord: [join server](https://discord.com/invite/nY2gbDjy) · contact: `support@ko-client.online`
- *not affiliated with or endorsed by deadshot.io.*
