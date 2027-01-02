# BandidOS changelog (r8q)

Release notes of every published version, newest first. Only the versions with a download link are still available.

## 20270102-r1

Published 2027-01-02. [Download](https://github.com/bemerguy/bandidos-ota/releases/tag/20270102-r1)

This version fixes a restart loop with wireless display and Cast. There are no other changes since 20270101-r1.

### Fixes
- **The phone restarted when using wireless display.** Turning on "Enable wireless display" in the Cast settings restarted Android. After that, it restarted again every time you opened the Cast settings or the Cast tile in Quick Settings. Thanks to those who reported it!

### Good to know
- If your phone is restarting because of this, just install this update. Your settings do not need to be changed.
- To stop the restarts before updating, turn Wi-Fi off, open the Cast settings, tap the three-dot menu and uncheck "Enable wireless display".

The kernel is still #108. This is a full update. Your data, apps and root are kept.

**If your updater shows "The update check failed",** or closes without installing, download the zip below and install it from TWRP once, over your current BandidOS.

**Tested on device:** update from TWRP with data kept, searching for devices from the Cast settings and from the Cast tile with wireless display on, volume and power keys, notifications, quick settings, recent apps, rotation, battery saver and airplane mode.

**Not tested:** casting to a real TV or monitor (I don't have one that supports it nearby, so please tell me how it works on yours), installing through the updater app, clean install, calls, and days of continuous use.

## 20270101-r1

Published 2027-01-01. [Download](https://github.com/bemerguy/bandidos-ota/releases/tag/20270101-r1)

This version adds **Expert RAW** to the camera, which is now called **BandiCAM**, and one more volume step for the speaker. It also brings a faster kernel.

### New
- **Expert RAW,** Samsung's app for RAW photos, is now a mode of the camera: open BandiCAM > MORE > EXPERT RAW. Each photo combines several RAW frames and saves a JPEG and a DNG that you can edit in apps such as Lightroom.
  - It works with all four cameras: main, ultra wide, telephoto and front.
  - A photo is ready in about 8 seconds.
  - The JPEG is tuned for natural skin and colors, and its middle tones are darker than in the normal photo mode.
- **The camera is now called BandiCAM.** It is the same One UI camera as before, in the same place on the home screen.
- **One more volume step for the speaker.** When the media volume is at the maximum, press volume up once more, or drag the slider to the end. Quiet videos get about 9 dB louder. Music that is already loud does not get louder. It works only with the phone's speaker, and turns off when you connect headphones or Bluetooth.

### Improvements
- **Kernel #108:** faster memory access, better use of the eight cores under heavy load, and a faster boot. BandidOS with this kernel against LineageOS 24 with its own kernel, on the same phone, best of 3 runs:

| | LineageOS 24 | BandidOS | Difference |
|---|---|---|---|
| Boot time | 23.6 s | **10.8 s** | 54% less |
| First launch of 8 apps after boot | 1838 ms | **1644 ms** | 11% less |
| Cold launch of 8 apps | 1549 ms | **1422 ms** | 8% less |
| Switching between 9 apps * | 535 ms | **384 ms** | 28% less |
| GPU, fill test | 80 fps | **91 fps** | 14% more |
| GPU, shader test | 66 fps | **97 fps** | 45% more |
| GPU, geometry test | 107 fps | **163 fps** | 53% more |
| Storage, random read | 37,782 IOPS | **45,193 IOPS** | 20% more |
| Storage, random write | 6,419 IOPS | **9,705 IOPS** | 51% more |

  \* Median of 10 rounds. In a shorter test, with one round after each boot, LineageOS was faster: 480 ms against 528 ms. CPU and RAM speed were about the same on both. The GPU and storage tests are our own, so compare these numbers only with each other.

- **500 MB more RAM,** for those who did not install the kernel update 20261231-r6.

### Fixes
- **SystemUI** could crash while showing the charging animation.
- **Updater:** it now also offers full versions to those who installed a kernel-only update.

### Good to know
- Expert RAW has no AI noise reduction, because it needs libraries that this ROM does not have.
- Searching for "camera" in the app drawer may not find the camera anymore: search for "BandiCAM".
- The download is about 110 MB larger, because of Expert RAW.

This is a full update. Your data, apps and root are kept.

**If your updater shows "The update check failed",** or closes without installing, download the zip below and install it from TWRP once, over your current BandidOS.

**Tested on device:** update from TWRP with data kept, Expert RAW photos with the four cameras, photos and a video in BandiCAM, the extra volume step, the default home screen, volume and power keys, notifications, quick settings, recent apps, rotation, battery saver and airplane mode.

**Not tested:** the special modes of Expert RAW (astrophotography, ND filter, multiple exposure and virtual aperture), Expert RAW at night, the extra volume step while connecting real headphones or Bluetooth, installing through the updater app, clean install, calls, and days of continuous use.

**Credits:** the Expert RAW port is based on the work of [gagzr](https://github.com/gagzr/ExpertRAW_r8q) and rsta. Thank you!

## 20261231-r6

Published 2026-12-31. [Download](https://github.com/bemerguy/bandidos-ota/releases/tag/20261231-r6)

### Kernel-only update: 500 MB more RAM
This is a small update (about 17 MB) with only the kernel, now #104. It needs BandidOS 24.0 **20261231-r5**: if you are on an older version, install that one first. Your data, apps and root are kept.

If you already installed the #104 kernel zip by yourself, you do not need this update.

### Improvements
- **500 MB more RAM for your apps.** The kernel was reserving 500 MB for the camera at boot, but the camera takes its memory from the normal system memory, so nothing used that region. Total memory seen by Android: 5.27 GB before, 5.78 GB now.
- **Removed RBIN,** the Samsung feature behind that reservation. In my tests, app launches and switching between apps are the same with and without it. With RBIN the camera opened about 30 ms faster when memory was almost full, which is not worth 500 MB.

### Fixes since #93, the kernel of 20261231-r5
- **Fingerprint:** the sensor area gets its full brightness even when the screen is already at the highest brightness levels.
- **USB keyboards, mice and controllers:** an empty packet from a faulty or malicious device could make the kernel read memory it should not.
- **USB hubs:** fixed a problem with pending work when a hub is suspended.
- **GPU, Wi-Fi and DisplayPort drivers:** small memory safety fixes.

**Tested on device:** clean install of 20261231-r5 followed by this update, both from TWRP: boot, amount of RAM, taking photos, volume and power keys, notifications, quick settings, recent apps, rotation, battery saver and airplane mode. A Full HD video and KernelSU were tested with the same kernel, installed from its own zip.

**Not tested:** installing through the updater app, USB accessories, DisplayPort output, and days of continuous use.

## 20261231-r5

Published 2026-12-31. [Download](https://github.com/bemerguy/bandidos-ota/releases/tag/20261231-r5)

This version adds an FPS limit for games, removes the 60 FPS limit that Android puts on them, and updates many of the libraries of the system.

### New
- **FPS limit for games,** in Settings > Display. Choose any value from 15 to 132, for example to save battery or to keep a heavy game stable. It changes right away, is kept after a reboot, and is off by default: games can go up to the refresh rate of the screen.
  - Movement is smoothest when the refresh rate is a multiple of the limit, such as 30, 40, 48, 60 or 120. The other values work too, but the time between frames varies a little.
  - For 132 FPS, set the refresh rate to 132 Hz. Automatic goes up to 120.

### Improvements
- **Games are no longer limited to 60 FPS by Android.** The switch for this was in the developer options and was lost at every reboot. It is gone, because it is not needed anymore. A game can still have its own limit, in its settings or when battery saver is on.
- **Faster web pages inside apps.** The WebView now runs in 64 bits: my JavaScript and layout tests went from 1.87 s to 1.33 s, and it uses less memory.
- **Less CPU when scrolling:** apps now draw with Vulkan instead of OpenGL, which used about 10% less CPU in my test.

### Fixes
- **Settings: the page that chooses the apps of a Mode** (such as Do Not Disturb) had an error in 20261230-r2 that could close Settings.

### Under the hood
- **18 libraries updated to their newest stable versions:** SQLite 3.55.0, FreeType 2.15.0, HarfBuzz 15.2.0, libjpeg-turbo 3.2.2, libpng 1.6.59, dav1d 1.6.0, Brotli 1.2.1, Zstandard 1.6.0, LZ4 1.12.0, Expat 2.11.0, fmt 12.2.1, Arm Optimized Routines 26.07, Guava 33.8.0, Gson 2.15.0, Okio 3.19.0, Lottie 6.7.1, kotlinx.serialization 1.13.0 and atomicfu 0.33.0.
- **More security checks removed from the native code** (CFI, UBSan and shadow call stack), to save CPU. As in the rest of this ROM, speed was chosen over protection against exploits.
- App launch speed is the same as before.

The kernel is still #93. If you installed a newer Bandido kernel, this update replaces it, so install that kernel again afterwards. This is a full update. Your data, apps and root are kept.

**If your updater shows "The update check failed",** or closes without installing, download the zip below and install it from TWRP once, over your current BandidOS.

**Tested on device:** update from TWRP with data kept, the FPS limit with a small test app at many values between 15 and 132, volume and power keys, notifications, quick settings, recent apps, rotation, battery saver, airplane mode, taking photos and videos, and the gallery.

**Not tested:** the FPS limit with real games (please tell me how it works in yours), days of continuous use, calls, Bluetooth audio, installing through the updater app, and clean install.

## 20261230-r2

Published 2026-12-30. [Download](https://github.com/bemerguy/bandidos-ota/releases/tag/20261230-r2)

**If you installed 20261230-r1, please update.** In that version the system interface (status bar, volume panel, notifications) crashed and restarted every time you pressed a volume key. Sorry about that: my tests did not press the volume keys. Now they do, before every release.

### Fixes
- **The volume keys no longer crash the system interface.** The optimizer of the build merged three small pieces of code that must stay separate. That kind of merge is now off for the whole system, and every build is checked for it.
- **Three Settings screens no longer crash when another app opens them:** "Turn screen on" for one app, notifications on the lock screen, and languages. A fourth one, for a feature that this ROM does not have, no longer pretends to exist.

### Under the hood
The Java code is now built with JDK 25 instead of 21, and Dagger is updated to 2.61. You should not notice any difference. App launch speed is the same.

The kernel is still #93. If you installed a newer Bandido kernel, this update replaces it, so install that kernel again afterwards. This is a full update. Your data, apps and root are kept.

**If your updater shows "The update check failed",** or closes without installing, download the zip below and install it from TWRP once, over your current BandidOS.

**Tested on device:** update from TWRP with data kept, volume keys (also with the screen off, on the lock screen and in landscape), power menu, notifications, quick settings, recent apps, screenshot, dark theme, rotation, battery saver, airplane mode, and the Settings screens above.

**Not tested:** days of continuous use, calls, Bluetooth audio, games, installing through the updater app, and clean install. Please tell me if something stops working.

## 20261230-r1

Published 2026-12-30. [Download](https://github.com/bemerguy/bandidos-ota/releases/tag/20261230-r1)

This version makes the apps of the system open faster, brings back the camera icon and adds an option to hide the bar below the keyboard.

### Speed
- **The apps of the system open faster, mostly right after an update.** Opening 8 of them one after the other went from 2.18 s to 1.50 s right after the installation. Before, they only got faster after some days of use, when Android compiled them. Compared with a phone that already did that, the difference is about 6%.
- **The camera is the biggest change:** it opens in 0.2 s instead of 0.7 s right after an update.
- **The system uses a little less memory,** and the download is 90 MB smaller.

### New
- **You can hide the bar below the keyboard.** With gesture navigation, Android draws a bar with an arrow and a globe there. The new option is in the gesture navigation settings, **Hide keyboard bar**, and is off by default. It gives half of that space back to the app, and the other half stays for the home gesture. Swipe back to close the keyboard.

### Fixes
- **The camera icon is back on the home screen.** It disappeared when the One UI camera replaced the old one. It only comes back by itself if its place, at the bottom right, is still empty. You can remove it later.
- **Some information on the screen could stop updating** after the phone was on for a long time, until a restart. It was rare.
- **The camera no longer asks for the Nearby devices permission.** Without it, the camera closed itself. If you already denied it, allow it in Settings > Apps > Camera > Permissions.

### Under the hood
Newer compilers for almost all the code: R8 9.6.3, Kotlin 2.5.0 and Rust 1.101. The services of the system, Wi-Fi, network and Bluetooth are now optimized too, not only made smaller.

The kernel is still #93. If you installed a newer Bandido kernel, this update replaces it, so install that kernel again afterwards. This is a full update. Your data, apps and root are kept.

**If your updater shows "The update check failed",** or closes without installing, download the zip below and install it from TWRP once, over your current BandidOS.

**Tested on device:** update from TWRP with data kept, Wi-Fi, turning Bluetooth off and on, opening the screens of the system apps, and the new keyboard option with the keyboard of the ROM.

**Not tested:** days of continuous use, because this version is only a few hours old; calls, Bluetooth audio, games, other keyboards such as Gboard with the new option, installing through the updater app, and clean install. Please tell me if something stops working.

## 20261229-r2

Published 2026-12-29. [Download](https://github.com/bemerguy/bandidos-ota/releases/tag/20261229-r2)

This version makes the installation safer and improves **desktop mode**, when the phone is connected to an external monitor.

### Installer
- **Fixed phones that stopped in Download Mode after the installation.** It happened when the stock Samsung `vbmeta` was still active, or was active again: the bootloader did not accept our `dtbo` partition. The installer now writes what the bootloader expects, and also repairs the other partitions it checks when another kernel, ROM or recovery left them incomplete.
- **If there is something that it cannot repair safely, it stops before changing anything** and tells you what to do.
- `vbmeta_disabled.tar` should no longer be required, but it is still recommended, because your recovery may need it. The bootloader must be unlocked, as always.

### Desktop mode
- **The monitor no longer turns off with the phone.** The power button and the screen timeout only turn off the screen of the phone. If you unplug the monitor while the phone screen is off, the phone locks.
- **The monitor has its own wallpaper.** Long press or right click an empty area of the desktop to choose it. There are 6 new 4K landscape wallpapers, or you can use your own landscape image and choose how it fits: whole image, fill or stretch. Your image is not recompressed.
- **You can organize the desktop.** Add apps to it from the menu of the taskbar icons, drag them to change the order, and remove them. The order is saved.
- **YouTube restarts when it moves to the monitor,** so that it uses the size of the monitor instead of keeping the one of the phone. A video that is playing will stop.
- **The fullscreen button of YouTube now fills the monitor.** Before, the video only filled its window.
- **Better colors on the monitor.** The extra saturation of the Vice City profile and extra dim were also applied to it, although they are made for the screen of the phone. Night Light still works on both.
- **Game sharpness is halved on the monitor,** because its pixels are much larger.
- **The performance overlay goes to the monitor** when you use an app there, and shows the FPS and refresh rate of that screen.
- **Fixed the missing taskbar** when the monitor was already connected while the system started.

### Camera
- **Fixed Night mode with the ultra wide lens (0.5x),** which failed in the One UI camera.

If you come from 20261227-r1 or older, see also the notes of 20261228-r6 in the [changelog](https://github.com/bemerguy/bandidos-ota/blob/main/CHANGELOG.md): it brought the One UI camera, a faster boot and the fix for TWRP being replaced.

The kernel is still #93. If you installed a newer Bandido kernel, this update replaces it, so install that kernel again afterwards. This is a full update. Your data, apps and root are kept.

**If your updater shows "The update check failed",** or closes without installing, download the zip below and install it from TWRP once, over your current BandidOS.

**Tested on device:** update from TWRP with data kept, and Night mode at 0.5x. The desktop mode changes, including YouTube, were tested only on a **simulated** monitor, because I do not have an HDMI/DisplayPort adapter. The Download Mode fix was tested with a simulator of the bootloader check, using the real partitions of my phone and the stock `vbmeta`.

**Not tested:** a real monitor (please tell me how it works on yours), a phone with the stock `vbmeta` really active, recoveries other than TWRP, installing this version through the updater app, and clean install.

## 20261229-r1

Published 2026-12-29. [Download](https://github.com/bemerguy/bandidos-ota/releases/tag/20261229-r1)

### Improvements
- **Night Light now overrides every other color option.** While it is on, the Colors profiles (Dynamic, Vice City, Adaptive, Reading) and the color calibration are ignored, because they changed its tint. Your choice comes back when you turn it off.
- **Night Light at the maximum really removes blue.** The panel calibration was adding a little blue back. Green is also lower at the maximum, so the screen looks warmer and less greenish. The default intensity has the same tint curve as before.

### Fixes
- **HDR videos changed the colors and brightness of the whole screen** when extra dim or Night Light was on. It was easy to see in Instagram Reels: with extra dim the screen got almost black, and with Night Light the tint changed from one video to the next.
- **Extra dim with automatic brightness:** the backlight went up to compensate for it, which canceled part of the effect. Now extra dim always makes the screen darker.

### Removed
- **"Scenario" in Advanced Display.** The ROM already chooses it for each app and overwrote your choice, and some of its options did nothing on this panel.

If you come from 20261227-r1 or older, see also the notes of 20261228-r6 in the [changelog](https://github.com/bemerguy/bandidos-ota/blob/main/CHANGELOG.md): it brought the One UI camera, a faster boot and the fix for TWRP being replaced.

The kernel is still #93. This is a full update. Your data, apps and root are kept.

**If your updater shows "The update check failed",** or closes without installing, download the zip below and install it from TWRP once, over your current BandidOS.

**Tested on device:** update from TWRP with data kept, and the color values sent to the panel with normal and HDR videos (including Instagram Reels), with Night Light and extra dim on and off. **Not tested:** automatic brightness with extra dim in a bright place, installing this version through the updater app, and clean install.

## 20261228-r7

Published 2026-12-28. [Download](https://github.com/bemerguy/bandidos-ota/releases/tag/20261228-r7)

### New
- **Game sharpness slider,** in Settings > Display, below the refresh rate. The sharpening filter for games can now be adjusted from 0 to 300% without root, and it changes right away. **0 turns it off completely.** The default is still 200%: if your games look too sharp, try 100% or less.

### Improvements
- **Smaller download:** 1.72 GB instead of 2.03 GB, with nothing removed. The zip is now compressed with xz.
- **The partitions are installed at the same time.** Installing from TWRP took 40 seconds on my phone, against 46 before.
- **Translations:** the BandidOS options in Settings (refresh rate, render resolution, system font and game sharpness) were only in English and Brazilian Portuguese. They are now also in Spanish, Portuguese (Portugal), Russian, Ukrainian, Turkish, Indonesian, Vietnamese, Arabic, Hindi, German, French, Italian and Polish. If something sounds wrong in your language, please tell me.

If you come from 20261227-r1 or older, see also the notes of 20261228-r6 in the [changelog](https://github.com/bemerguy/bandidos-ota/blob/main/CHANGELOG.md): it brought the One UI camera, a faster boot and the fix for TWRP being replaced.

The kernel is still #93. This is a full update. Your data, apps and root are kept.

**If your updater shows "The update check failed",** or closes without installing, download the zip below and install it from TWRP once, over your current BandidOS.

**Tested on device:** update from TWRP and from the LineageOS recovery (adb sideload) with data and root kept, every partition compared with the original after installing, and the slider with a game open. **Not tested:** installing this version through the updater app, and clean install.

## 20261228-r6

Published 2026-12-28. [Download](https://github.com/bemerguy/bandidos-ota/releases/tag/20261228-r6)

### New
- **One UI camera.** The Samsung camera app replaces Aperture and works as the official camera of the ROM: photo, video up to 4K at 60 fps, night, pro modes and portrait. Portrait uses one lens and needs a face in the picture. Modes that do not work yet are hidden, such as portrait video and night hyperlapse.
- **HDR10+ video** with the rear camera, up to 4K at 60 fps. It is off by default; turn it on in the camera settings. After you stop recording, the phone still needs some time to add the HDR10+ data (about 47 seconds for one minute of 4K60).
- **"No wallpaper" option:** a plain black background, in the wallpaper picker.

### Improvements
- **Faster boot:** from 28 to 16 seconds on my phone. The system was waiting 12 seconds for a security chip service that this ROM does not have.
- **Slightly faster app launches:** the system partitions are now uncompressed EROFS.
- **Less flicker under artificial light:** the camera uses the mains frequency (50 or 60 Hz) of the country you are in.
- Four wallpapers were removed: Moonlit ocean, Spheres, Silk and Facets · Ocean.

### Fixes
- **TWRP was being replaced by the LineageOS recovery.** The "Update recovery" option was on by default and wrote the recovery again at every boot. The ROM no longer includes a recovery and never touches yours. If you lost TWRP, install it again once; it will stay.
- **HDR videos looked almost white** in gallery thumbnails and still pictures. New recordings also store the correct peak brightness.
- **Gallery: a video could show a still picture while its sound played in a loop.**

The kernel is still #93. This is a full update. Your data, apps and root are kept.

**If your updater shows "The update check failed",** or closes without installing, download the zip below and install it from TWRP once, over your current BandidOS.

**Tested on device:** update from TWRP with data and root kept, TWRP still there after rebooting, photos and 4K60 HDR10+ recording, HDR pictures in the gallery, and adding and deleting videos. **Not tested:** installing this version through the updater app (it worked with a build from earlier today), clean install, and in the camera: panorama, opening it from the lock screen, use inside WhatsApp, front slow motion and burst. If something in the camera fails, please tell me which mode and which lens.

**Credits:** the One UI camera is based on the [port by juankyman22](https://github.com/juancamilocastaneda85/camara-nativa-aosp-s20fe) for the S20 FE. The camera app and its libraries belong to Samsung.

## 20261227-r1

Published 2026-12-27. [Download](https://github.com/bemerguy/bandidos-ota/releases/tag/20261227-r1)

### Fixes
- **Extra dim and Night Light: one half of some areas without the effect,** mostly in the advanced restart menu and on the navigation bar. This time I reproduced the bug, found the cause in the display driver and measured the result on the phone. The fix in 20261226-r1 and r2 did not solve it, sorry about that. The kernel is now #93.
- **Fingerprint: long wait after "not recognized".** With the screen off, a failed attempt lit the screen but the touchscreen stayed asleep, so you had to wait for the screen to turn off before trying again. Now you can try again right away.

### Improvements
- **Extra dim goes much darker.** At the maximum the screen is almost black, for use in complete darkness. Be careful with the maximum in a bright place: you may not be able to see the screen.
- **Night Light goes up to pure yellow.** At the maximum, blue is completely off. The default color is the same as before. The old maximum is now near the middle of the slider, so drag it to the end again if you want the strongest setting.

This is a full update. Your data, apps and root are kept.

**If your updater shows "The update check failed",** download the zip below and install it from recovery once, over your current BandidOS. Later updates will work from the updater again.

**Tested on device:** update from recovery with data and root kept, both sliders, a second fingerprint attempt right after a failed one, and the colors sent to the screen, which are now the same on both halves. **Not tested:** installing through the updater app, and clean install.

Thanks to the user who reported the extra dim bug and sent the details.

## 20261226-r2

Published 2026-12-26. [Download](https://github.com/bemerguy/bandidos-ota/releases/tag/20261226-r2)

### New
- **Sharper games.** Games now get a sharpening filter, similar to the ones used on PC with ReShade. It turns on by itself when a game is opened and off when you leave it, so videos and other apps are not changed. Apps that do not declare themselves as games, such as emulators and Winlator, get it too if you add them in Settings > Apps > (app) > Render resolution.

  It is on by default. To turn it off, run `setprop persist.sys.bandidos.sharpen 0` as root. The value is the strength: 200 is the default, and 100 is softer. It applies right away and is kept after a reboot.

### Improvements
- **Faster downloads from distant servers.** The kernel (now #90) allows receive buffers of up to 64 MB per connection, instead of the 8 MB set by Android on Wi-Fi. This matters on fast connections with a high ping. The memory is only used when a download needs it.

### Fixes
- Includes the extra dim fix from 20261226-r1 (one half of the screen darker than the other). I still need feedback from users who saw that bug.

This is a full update and replaces 20261226-r1. Your data, apps and root are kept.

**If your updater shows "The update check failed",** download the zip below and install it from recovery once, over your current BandidOS. Later updates will work from the updater again.

**Tested on device:** update from recovery with data and root kept, and the filter turning on and off with one light game (Sky Force, 60 FPS, no missed frames). The filter uses some GPU time: before the final adjustments, GPU use in that game went from 10-13% to 16-23% at 400 MHz. **Not tested:** heavy 3D games, emulators, downloads on mobile data, installing through the updater app, and clean install. If a game gets slower or looks too sharp, please tell me which one.

## 20261226-r1

Published 2026-12-26. [Download](https://github.com/bemerguy/bandidos-ota/releases/tag/20261226-r1)

### Kernel-only update
This is a small update (about 17 MB) with only the kernel, now #89. It needs BandidOS 24.0 **20261225-r1**: if you are on an older version, install that one first. Your data, apps and root are kept.

### Fixes
- **Extra dim: one half of the screen darker than the other,** for example when opening the notifications. The two halves of the screen could end up with different dimming levels.

I found this bug by reading the code, but I have not reproduced it on my phone. If you reported it or have seen it, please update and tell me if it is gone. If it still happens, tell me whether the split is left/right or top/bottom.

**Tested on device:** installed from recovery over 20261225-r1 with data and root kept. Extra dim, notifications and color inversion were checked with the same fix in build #87. **Not tested:** installing it through the updater app.

Thanks to the user who reported this.

## 20261225-r1

Published 2026-12-25. [Download](https://github.com/bemerguy/bandidos-ota/releases/tag/20261225-r1)

### Fixes
- **Sound cutting out when switching from speaker to earpiece in VoLTE and Wi-Fi calls.** If the call audio was opened on the speaker, switching to the earpiece could silence the call for good, even after going back to the speaker. The call audio now uses a path that follows the switch.

This may also help with the crackling reported on the speaker, but I could not reproduce that noise, so it is not confirmed as fixed. If you still hear it, please say whether it was a VoLTE, Wi-Fi or 2G/3G call and send a logcat taken right after it happens.

Kernel is still #85. If you come from a version older than 20261224-r3, see the entries below for the other changes.

**If your updater shows "The update check failed",** download the zip below and install it from recovery once, over your current BandidOS. Later updates will work from the updater again.

**Tested on device:** update over an existing install with data kept, and switching between speaker and earpiece with a test program that opens the audio the same way as the call player. **Not tested:** a real call with a SIM card, and clean install.

Thanks to the user who reported this.

## 20261224-r4

Published 2026-12-24.

### Fixes
- **Pairing watches, bands and other devices from their own app.** The system dialog that apps use for this was missing, so an app such as Mi Fitness could find the device and then get stuck. The dialog is back.

Kernel is still #85. If you come from a version older than 20261224-r3, see the entries below for the other changes.

**If your updater shows "The update check failed",** download the zip below and install it from recovery once, over your current BandidOS. Later updates will work from the updater again.

**Tested on device:** update over an existing install with data kept, and the pairing dialog opened by a test app, which listed nearby Bluetooth devices. **Not tested:** Mi Fitness itself, completing a pairing with a real watch or band, and clean install.

Thanks to the user who reported this.

## 20261224-r3

Published 2026-12-24.

### Fixes
- **Proximity sensor during calls.** Near and far were swapped, so the screen could go dark as soon as a call started and turn on at your ear. It now turns off at the ear and back on when you move the phone away.
- **"The update check failed" in the updater.** This happened when a root-hiding module removed the `ro.lineage.*` properties. The updater no longer depends on them, and if a check does fail it now shows the reason.
- **No more line near the camera cutout when opening apps.** It was the desktop mode handle. Desktop mode is now off on the phone's own screen only, and remains enabled for external displays.

### New
- **Automatic time zone from your location.** It works offline, without a SIM card, and is on by default. Location must be turned on. If it takes long to detect indoors, turn on Google Location Accuracy in the location settings.
- BandidOS logo in the updater.

Kernel updated to #85.

**If your updater shows "The update check failed",** it can't download this version by itself. Download the zip below and install it from recovery once, over your current BandidOS. Later updates will work from the updater again.

**Tested on device:** update over an existing install with data kept, simulated call with the real proximity sensor, time zone detection, and the updater with the properties removed. **Not tested:** a real call with a SIM card, desktop mode on an external display, clean install, and phones with the Zinitix touch panel.

Thanks to the users who reported these issues.

## 20261224-r2

Published 2026-12-24.

### Fixes
- **KernelSU Next: Kernel Umount works again.** The option looked enabled, but the kernel never unmounted anything for apps. Module mounts are now removed for apps that should not see them.
- **KernelSU Next: SELinux Hide no longer gives itself away.** Apps got a different error when probing root-related SELinux types in `/proc/self/attr/current`. Hidden types now answer exactly like types that don't exist.
- **AdServices no longer crashes in the background.** Its system service was already off in BandidOS, but the app was still active.

### Changes
- AdServices, OnDevicePersonalization and FederatedCompute are disabled, so three fewer processes start on every boot.

Kernel updated to #83. These root-hiding fixes don't guarantee that banking apps will work.

**Tested on device:** dirty flash, unmounting for regular apps with the option on and off, SELinux probing from a regular app, root access, and Play Store. **Not tested:** clean install, real KernelSU modules and banking apps.

Themes, fonts and wallpapers arrived in [20261224](#20261224).

Thanks to the user who reported the KernelSU issues.

## 20261224

Published 2026-12-24.

### New: Themes
Find it in *Settings → Display → Appearance → Themes*, or in the app drawer.
- **24 ready-made themes:** one tap changes wallpaper, colors, font, icons and animations.
- **293 wallpapers:** 279 pictures (art, space, nature, abstract, AMOLED and more), 8 live 3D scenes and 6 video loops. Live wallpapers stop drawing when covered or when the screen is off.
- **119 fonts** for the whole system, also in *Settings → Display → Font*. Apps that ship their own font don't change.
- **Colors:** any system color, plus Material You style, saturation and brightness.
- **123 icon and animation styles:** system icons, mobile signal, Wi-Fi, battery, fingerprint, charging and back gesture.
- **App icon packs:** packs installed from the Play Store work on the home screen and in the app drawer. None is included.
- **Reset to default** undoes everything.

Only the items you select are loaded, so the rest just takes storage.

### Changes
- The "Performance" tile is now **Power save**, with On/Off.
- The performance HUD follows the selected font.
- Packages signed with the ROM's own platform key skip Play Protect verification, because it blocked the theme icons. Every other app is still checked.

### Good to know
- The interface restarts for a moment when the font changes. Right after applying a theme, the Home button may take a few seconds to respond.
- **Tested on device:** dirty flash, three complete themes, reset, fonts, live wallpapers, charging animation and a third-party icon pack.
- **Not tested:** clean install, fingerprint icons and animations with a finger, back gesture styles, and every theme and style one by one.

Same kernel as 20261223-r2 (#82).

### Credits
The theme engine and most icon and animation styles come from [crDroid](https://github.com/crdroidandroid) and its contributors. Pictures come from NASA and Wikimedia Commons (CC0 / public domain), plus our own generated art.

## 20261223-r2

Published 2026-12-24.

### Fixes
- **"Set up nearby device" no longer loops:** Google Play Services was missing Android 17's new local network permission, so the screen kept restarting.
- **OTA updates are now detected as system upgrades.** Package and code caches are rebuilt and default permissions are re-applied after each update. The first boot after an update can take a little longer.

### New
- **KernelSU Next manager included** (v3.4.2-412, spoofed package name). It is installed once, on first boot, as a regular app, so you can update or uninstall it. If you already have a manager signed by KernelSU Next, nothing is installed. No app gets root until you allow it.
- **Google Photos sees an original Pixel XL** (on by default). Experimental: Google decides on its servers how backups are counted, so free storage is **not guaranteed** and may stop working at any time. Check your account storage before relying on it. To turn it off, run as root: `setprop persist.sys.pihooks.photos false`, then force-stop Photos.

Same kernel as 20261223 (#82).

**Tested on device:** dirty flash over 20261223, upgrade detection, permission restored by the update, nearby device discovery, KernelSU Next install command. **Not tested:** clean install and the Google Photos spoof.

## 20261223

Published 2026-12-23.

### Display
- **New refresh rates:** 48, 96 and 132 Hz panel modes (kernel #82). The Settings "Refresh rate" list offers *Automatic (60–120 Hz)* or a fixed rate; 132 Hz is marked experimental. 48 Hz and 132 Hz are only used when picked.
- **Vice City colour mode:** a neon pink/cyan/sunset mDNIe table with 1.6× saturation. Dynamic stays the default. Standard and Natural were removed because this panel has no tables for them.
- **Sunlight mode** now uses Samsung's own HBM_CE tables, with a 10 s sensor average and 12000/6000 lux hysteresis.
- **Per-app display scenarios** (video, gallery, camera, browser, game), as on OneUI.
- **Auto-brightness:**
  - the brightness you set is never overwritten; auto only moves the real brightness ±25 % around it;
  - the under-display light sensor no longer makes the screen pulse in the dark with a light theme (brightening needs +100 lux).
- The Colors summary in Settings > Display now updates after a change.

### Games and performance
- **Per-app render resolution** (App info > Render resolution, 50–100 %) for any installed app, emulators included, through GameManager downscaling.
- **Performance HUD:**
  - shows FPS and refresh rate;
  - redraws only on change, stops while the screen is off and allocates nothing per tick;
  - smaller font, remembered across reboots;
  - no longer keeps the screen at 120 Hz: a static screen drops to 60 Hz.
- **Kernel #82:**
  - low-latency touch event paths (fts5cu56a, synaptics_tcm, zt7650);
  - IRQF_HIGHPRI touch IRQs;
  - leaner qcom-geni I2C.

### System
- Three-finger swipe-down screenshot.
- Auto reboot when locked, and Wi-Fi/Bluetooth auto-off timeouts (Trust).
- Balanced and Power save performance profiles without boost floors, plus a Performance QS tile.
- Play Integrity build spoofing.
- Updater checks daily by default and counts kernel-only OTAs in the build date.
- LiveDisplay HAL fixes: it reconnects after a HAL restart and reads Samsung's text mDNIe/outdoor state correctly.
- Built with Clang 23.1.8.

**Tested on device:** dirty flash over 20261222, no crashes. Checked refresh modes (48/60/96/120/132 measured), Vice City persistence across reboot, render resolution (Brave at 50 % → 540×1200, ×2.0), HUD at 60 Hz idle, and auto-brightness in the dark.

## 20261221

Published 2026-12-21.

### What's New
- Updated **bandido-lineageos kernel to #70** (`6a81fac9e7aa`):
  - **IRQ-driven GPU thermal control (zero idle polling):** replaced virtual `gpuss-max-step` (100 ms polling even at idle) with direct hardware TSENS IRQ-driven `gpuss-0-step` (`&tsens0 15`) and `gpuss-1-step` (`&tsens1 8`). Every thermal zone on the device now has `polling_delay = 0`.
  - **Smooth, gradual throttling for stable gaming FPS:** replaced the hard 400 MHz GPU cliff across `ddr-step`, `video-step`, `cwlan-step`, `q6-hvx-step`, `camera-step`, `cmpss-step`, and `npu-step` with gradual step-wise scaling (`0..8`, 2 °C hysteresis), raised `polling-delay-passive` to 100 ms, and set GPU Bin 0 `qcom,throttle-pwrlevel = <3>` (GMU LM active on 900/800/670/587 MHz only).
  - **Cleanup & brownout protection:** removed 8 orphan 95 °C `cpu7_notify` trips on `cpu-1-0..7-step`, enabled `pm8150l-bcl-lvl0/1/2` VPH brownout protection, disabled unused `CONFIG_QTI_BCL_SOC_DRIVER`, and disabled the periodic 60 s `ts_print` debug timer.
- Userspace identical to 20261220 (repacked & re-signed with private `releasekey`, AVB footers verified).
- **Tested on device:** sustained CPU-only, 3D WebGL 2 GPU-only, and combined CPU+GPU stress tests — smooth throttling, zero crashes, zero spurious IRQs.

## 20261220

Published 2026-12-21.

### What's New in BandidOS 24.0 (20261220)

### Toolchain Upgrade
- **Clang 23.1.8 Full LTO:** Entire ROM native userland and bundled kernel rebuilt with **ClangBuiltLinux 23.1.8** (`-O3`, Full LTO, `-mcpu=cortex-a77`).

### Bundled Bandido Kernel (#68)
- **KernelSU-Next UAPI 7 (PR #1786 Backport):** Backported UID policy snapshots and pollable change notifications (`v3.4.0-legacy (33341-7)`, `KERNEL_SU_UAPI_VERSION = 7`) plus 9 upstream legacy fixes (SELinux policy-load permission check, manager replacement rescan, fsnotify mark lifetime, symbol lookup dispatch, `logd` getattr rule, native module blacklist, rate-limited ioctl diagnostics). *Note: use a UAPI 7 KernelSU-Next Manager (`33767+`).*
- **`/proc/cmdline` Fix for `libfs_avb`:** Root processes (`uid == 0`) see the real bootloader cmdline while non-root processes and apps continue to receive the sanitized cmdline (`verifiedbootstate=green`, `warranty_bit=0`, `ulcnt=0`).
- **SuSFS:** `v2.4.0 (NON-GKI)`.

### LineageOS 24.0 Base
- **Android 17 (API 37)** — Security Patch `2026-12-01`.

### Installation
- Existing BandidOS users: update directly via *Settings -> System -> BandidOS updates* (OTA) or dirty flash in TWRP / LineageOS Recovery.
- First-time install from OneUI or another ROM: flash via TWRP or LineageOS Recovery; the Smart Installer will guide you.

## 20261218-r3

Published 2026-12-18.

### What's New in BandidOS 24.0 (20261218-r3)

### Bundled Bandido Kernel (#66)
- **Speculative Page Fault (`CONFIG_SPECULATIVE_PAGE_FAULT=y`):** Lockless per-VMA page fault resolution (RCU + `vm_sequence`, integrated with MGLRU, `MREMAP_DONTUNMAP`, and read-only `filemap_fault`). Verified **8.3x faster** sustained anonymous fault throughput under `mmap_sem` contention.
- **`futex_waitv()` syscall (`449`):** Backported from Linux 7.x (64-bit & 32-bit compat) for native multi-futex waiting (`fsync` in Wine/Proton/Winlator and modern C++ runtimes).
- **Restartable Sequences (`CONFIG_RSEQ=y`):** Lockless per-CPU operations for modern Android 16/17 userspace allocators and runtimes.
- **ARM64 Assembly SHA-512 (`CONFIG_CRYPTO_SHA512_ARM64=y`):** Faster SHA-512 hashing replacing generic C implementation.
- **F2FS Unfair RWSEM (`CONFIG_F2FS_UNFAIR_RWSEM=y`):** Reduced lock-convoy stalls on `/data` under concurrent read/fsync load.
- **Power-Efficient Workqueues (`CONFIG_WQ_POWER_EFFICIENT_DEFAULT=y`):** Better battery efficiency by routing periodic background workqueues onto awake Little cores via EAS/WALT.
- Built with **Clang 23.1.6 Full LTO**, **KernelSU-Next v3.4.0-legacy (33331)**, and **SuSFS v2.4.0**.

### LineageOS 24.0 Base
- **Security Patch:** `2026-12-01`
- **Always-On Display Auto-Brightness:** Samsung SLPI/SensorHub AoD Brightness Sensors SubHAL (`sensors.r8q.so`) + proper ALPM mode (`65538`) + ProToS Sensors SubHAL (`sensors.protos.so`).

### Installation
- Existing BandidOS users: update directly via *Settings -> System -> BandidOS updates* (OTA) or dirty flash in TWRP / LineageOS Recovery.
- First-time install from OneUI or another ROM: flash via TWRP or LineageOS Recovery; the Smart Installer will guide you.

## 20261218-r2

Published 2026-12-18.

### What's New in BandidOS 24.0 (20261218-r2)

### LineageOS 24.0 Upstream Sync
- **Security Patch:** Updated to **2026-12-01**
- **Always-On Display Auto-Brightness:** Added Samsung SLPI/SensorHub AoD Brightness Sensors SubHAL (`sensors.r8q.so`) with 4-step hardware AoD brightness levels (2 / 10 / 30 / 60 nits) and proper ALPM mode (`65538`)
- **ProToS Sensors SubHAL:** Switched to `sensors.protos.so` for improved proximity handling and disabled proximity/pocket/handwave drain during Doze
- **USB & Framework:** Latest LineageOS 24.0 fixes across `frameworks/base`, `Settings`, `LineageParts`, `lineage-sdk`, and `hardware/samsung`

### Bundled Bandido Kernel (#62)
- Backported `MADV_COLD`, `MADV_PAGEOUT`, and `process_madvise()` syscall for Android 17 memory management
- Backported `clone3()` syscall and ARM64 `HAVE_COPY_THREAD_TLS`
- Enabled ARM64 hardware CRC32/CRC32C (`CRYPTO_CRC32_ARM64_CE`)
- Updated **KernelSU-Next** to latest upstream `v3.4.0-legacy` (33330)
- Upgraded **SuSFS** to `v2.4.0` (with priority UID filter support)
- Includes `CAP_CHECKPOINT_RESTORE` fix for Android 17 `zygote_next` (Brave / Play Store stability)

### Installation
- Existing BandidOS users: update directly via *Settings -> System -> BandidOS updates* (OTA) or dirty flash in TWRP / LineageOS Recovery.
- First-time install from OneUI or another ROM: flash via TWRP or LineageOS Recovery; the Smart Installer will guide you.

## 20261218

Published 2026-12-18.

### Changelog (20261218)
- **Bandido Kernel `#58` (`CAP_CHECKPOINT_RESTORE` fix):** Fixed `zygote_next` (`zygote-child`) `SIGABRT` crashes that caused Brave, Play Store, and sandboxed apps to freeze or stop opening on Android 17.
- **Disabled USAP pool (`dalvik.vm.usap_pool_enabled=false`):** Improved Zygote stability and compatibility with KernelSU / Zygisk modules while saving RAM.
- **Automatic 240 Hz Touch in Games:** Wired Android's native `GAME` PowerHAL hint (`powerhint.json`) to `/sys/class/sec/tsp/cmd` (`set_game_mode,1/0`) so 240 Hz high touch polling activates automatically only when a game is in the foreground.

### SHA-256
`fedb73303573de3a1d18717d1a1aaa8ee6d9e856a0fccc60a6266776331ddcb5`

## 20261210

Published 2026-12-10.

BandidOS 24.0 (Android 17 / LineageOS 24.0) for Samsung Galaxy S20 FE (r8q)
- Built with Clang 23.1.6, Full LTO (--lto-O3), -O3, -mcpu=cortex-a77
- EROFS on system/system_ext/product/odm/vendor + Bandido Kernel #57 (BPF_ADD | BPF_FETCH)
- Native Android 17 Desktop Mode enabled by default (external & internal display)
- Linear OneUI-like brightness slider + comfortable minimum brightness (~6 nits)
- Universal Smart Installer supporting both TWRP and LineageOS Recovery (silent dirty flash/OTA + bootloop protection)
- SetupWizard BandidOS logo fixed, Safety & Emergency crash fixed
- Aggressive debloat + telemetry/tracing disabled

## 20261208

Published 2026-12-08.

BandidOS 24.0 (Android 17 / LineageOS 24.0) for Samsung Galaxy S20 FE (r8q)
- Built with Clang 23.1.6, Full LTO (--lto-O3), -O3, -mcpu=cortex-a77
- EROFS on system/system_ext/product/odm/vendor + Bandido Kernel #57 (BPF_ADD | BPF_FETCH)
- Native Android 17 Desktop Mode enabled by default
- Aggressive debloat + telemetry/tracing disabled
- Tested dirty flash from BandidOS 23.2

## 20261205

Published 2026-12-05. [Download](https://github.com/bemerguy/bandidos-ota/releases/tag/20261205)

Initial public release of BandidOS 23.2 (Android 16) for Samsung Galaxy S20 FE 5G (r8q).

- Kernel: bandido-los-sm8250 (#56, Clang Full LTO)
- Built with Clang 23.1.6 Full LTO + -O3 + cortex-a77
- EROFS system partitions + F2FS /data
- Embedded minimal GApps + OTA Updater
- Custom Synthwave 3D icons & BandidOS branding
