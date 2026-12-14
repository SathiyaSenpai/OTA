## Lunaris AOSP v3.14

**Status:** Unofficial

**Security Patch:** December 2026

**Maintainer:** SathiyaSenpai

### Changelo
**Date:** 16/11/2026
- Added AI tools to Oplus Camera
- Fixed vibration in Oplus Camera
- Fixed Duck RKP
- Fixed HDR color shift when SDR content appears
- Fixed signal strength reporting to match stock behavior
- Fixed Spatial Audio randomly crashing when toggling
- Fixed retouch plugin in Oplus Camera
- Fixed camera crash when long pressing the capture button
- Fixed camera crash at 10x zoom or higher
- Fixed auto brightness fluctuations caused by light themed apps or dark popups near the sensor
- Improved brightness recovery time during screen timeout
- Fixed camera RAW crop alignment which caused purple tint issue on the photos
- Fixed Oplus Camera crash when launching Google Lens
- Fixed frame drops during 4K 60fps video recording
- Removed Google Photos sync option from Oplus Gallery settings
- Improved auto brightness responsiveness
- Disabled Bluetooth Spatial Audio by default
- Configured silver cluster frequency cap under light load to match stock
- Enabled In Sensor Zoom for better 2x photos

g
**Date:** 02/11/2026
- Removed Reality Engine
- Removed BCR
- Fixed auto brightness
- Fixed connection issues with HeyMelody app
- Fixed display green tint during low light dimming
- Fixed Bluetooth audio routing for LHDC
- Fixed stutters while playing 4K HDR content
- Improved thermal management
- Improved vibration
- Improved Dolby audio and media codec support
- Added support for 3D Spatial Audio
- Enabled auto brightness on AOD
- Boosted DSP scheduling for faster and smoother camera image processing
- Refactored power off alarm to run only when alarm set

## Lunaris AOSP v3.12 :: avalon
**Date:** 16/10/2026
- Bug fixes and improvements on Alert Slider Dynamic Island
- Fix Alert Slider dialog trigger randomly on screen wake
- Added Minimal Style for alert slider dialog

**Date:** 12/10/2026
- Add Dynamic Island UI for Alert Slider
- Include OPlus Camera and Gallery
- Fix UI freeze and restart on battery health check
- Improve auto brightness

**Date:** 03/10/2026
- Fix Battery metrics
- Inherit AxionWidget
- Implement Poweroffalarm
- Include Device as Webcam
- Expand surfaceflinger cpuset to all cores
- Clean up 32-bit pinner configuration
- Nuke ATFWD and tcmd daemons
- Fix SurfaceFlinger properties for smooth screen recording
- Enable wide color gamut

**Date:** 14/09/2026
- Device: Inherit LinkToWindows
- Device: Enable VoNR support
- Device: Fix Type-C headset mic not working in calls and recordings
- Device: Fix rare, random Bluetooth failures
- Device: Optimize UI rendering and caching for smoother scrolling and animations
- Device: Fix PowerHAL initialization not triggering on boot
- Device: Fix stutters during screen recording and casting
- Device: Clean up duplicate system properties across partitions
- Merge September security patch
- Merge Upstream changes
- Drop messy blur algorithm changes
- update NOSAtmosphereEffect
- Other miscellaneous improvements
  
**Date:** 01/09/2026
- Device: Fix fingerprint sensor not working when display turned off
- Device: Improve auto-brightness 
- Device: Fix WiFi taking 10-15 seconds to turn on
- Fix charging animation flashing briefly after unlock
- Reduce transition boost duration
- Merge with upstream

**Date:** 17/08/2026

* avalon: Fix HDR brightness level (Imported displayconf from AOSPA which is taken from (pdx256))
* avalon: Enable Bypass charging support
* avalon: Enable support for Reality display engine
* sm8650: Allow surfaceflinger to use the big cluster
* sm8650: Import and reset perf boost configs to stock qcom values
* Improve and fix minor spoofing issue
* Improve QS Smoothness
* Introduce Custom QS scrim color
* Add blur background support in lockscreen widget
* Add dynamic island popup menu background style
* Remove gradient from IOS widget music player and dim background
* Change system dialog background color (Internet dialog, bt, etc..)
* Hide DynamicIsland chip while on lockscreen
* Make app launch animation faster
* Add 2 New Powermenu style
* Prevent DynamicIsland from overlapping statusbar icons
* Fix app close stutter
* Allow change QS widget order
* Limit max keygaurd chip size
* Fix waveform style renderer rounding
* Use MD3 font for keygaurd elements
* Tune QS clocks layout
* Redesign material QS widget player UI
* Allow change QS widget order
* Introduce WS widget utility box
* Implement Dot wave style pulse renderer
* Fix flicker on pulse hide transitions
* Switch back to stock interpolator for launcher animation

**Date:** 09/08/2026

* Add one time hotspot data limit
* Fix empty space when statusbar DynamicBar media disable
* Decouple DynamicBar keyguard music pill from statusbar media toggle
* Added user configuration for minimum and maximum fling velocity
* Fix Updater app Misconfigured

**Date:** 03/08/2026

* Removed the patch for dual sim 5G issue(Now its added in ROM Source)
* Fix notification count not being dismiss
* Dynamic Island implementation
* Allow hiding statusbar while capturing screenshots
* Remove broken app icon from statusbar lyric to restore empty space
* Synced with Latest Source

**Date:** 24/07/2026

* Synced with Latest Source
* Added a patch for dual sim 5G issue 

**Date:** 17/07/2026

* Improved Haptics and fixed no Vibration on Call

**Date:** 14/07/2026

* Dropped Lineage AIDL RichTap vibrator support
* Kang vibrator from 'pong'
* Merged latest android14-6.1-lts upstream updates
* Use lineage-libperfmgr for DT2W
* Adjusted SurfaceFlinger duration to 12.3ms for smoother rendering
* Removed obsolete OplusDoze
* Added optimized network configurations for Jio and Airtel
* Included oneplus IR
* Switched to LunarisDolby
* Fixed Widevine L1 HD streaming issues
* Added a shortcut option to restart SystemUI
* Merged the July 2026 security patch
* Enabled VOOC fast charging status on the lockscreen
* Other miscellaneous improvements

**Date:** 26/06/2026

* Android 16 Stable for the initial release.
* Merged the June 2026 security patch.
* Integrated Dolby audio support.
* Added Basic Call Recorder (BCR).

### Changelog
**Date:** 13/12/2026
- Add AI Upscaler in Oplus Gallery
- Fix Instagram reels spatial audio noise
- Drop Pong Vibrator and Implement Livetaps Haptics
- Improve Auto brightness in edge cases
- Adjust status bar padding

## Lunaris AOSP v3.13 :: avalon
**Date:** 26/11/2026
- Fix spatial audio metallic noise when buffering or closing shorts
- Fix android auto audio stutters and add dynamic wifi low latency mode for gaming, bt audio and android auto
- Fix recognize text in Oplus Gallery
- Port and add OCRScanner to Oplus Camera
- Fix ProXDR in Oplus Gallery
- Fix HDR in Google Photos
- Make auto brightness adjust faster when turning the screen on
- Other miscellaneous improvements
