## Voltage OS v6.4

**Status:** Unofficial

**Security Patch:** December 2026

**Maintainer:** SathiyaSenpai

### Device Changelog
**Date:** 14/12/2026
- Add AI Upscaler in Oplus Gallery
- Fix Instagram reels spatial audio noise
- Drop Pong Vibrator and Implement Livetaps Haptics
- Improve Auto brightness in edge cases
- Adjust status bar padding

**Date:** 26/11/2026
- Fix spatial audio metallic noise when buffering or closing shorts
- Fix android auto audio stutters and add dynamic wifi low latency mode for gaming, bt audio and android auto
- Fix recognize text in Oplus Gallery
- Port and add OCRScanner to Oplus Camera
- Fix ProXDR in Oplus Gallery
- Fix HDR in Google Photos
- Make auto brightness adjust faster when turning the screen on
- Other miscellaneous improvements

## VoltageOS v6.3 :: avalon
**Date:** 16/11/2026
- Added AI tools to Oplus Camera
- Fixed vibration in Oplus Camera
- Fixed HDR color shift when SDR content appears
- Fixed signal strength reporting to match stock behavior
- Fixed Spatial Audio randomly crashing when toggling
- Fixed retouch plugin in Oplus Camera
- Fixed camera crash when long pressing the capture button
- Fixed camera crash at 10x zoom or higher
- Fixed auto brightness fluctuations caused by light-themed apps or dark popups near the sensor
- Improved brightness recovery time during screen timeout
- Fixed camera RAW crop alignment which caused purple tint issue on the photos
- Fixed Oplus Camera crash when launching Google Lens
- Fixed frame drops during 4K 60fps video recording
- Removed Google Photos sync option from Oplus Gallery settings
- Improved auto brightness responsiveness
- Disabled Bluetooth Spatial Audio by default
- Configured silver cluster frequency cap under light load to match stock
- Enabled In Sensor Zoom for better 2x photos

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

## VoltageOS v6.2 :: avalon
**Date:** 16/10/2026
- Bug fixes and improvements on Alert Slider Dynamic Island
- Fix Alert Slider dialog trigger randomly on screen wake
- Added Minimal Style for alert slider dialog
- Merge with upstream

**Date:** 12/10/2026
- Add Dynamic Island UI for Alert Slider
- Include OPlus Camera and Gallery
- Fix UI freeze and restart on battery health check
- Improve auto brightness

## VoltageOS v6.1 :: avalon
**Date:** 03/10/2026
- Fix Battery metrics
- Implement Poweroffalarm
- Include Device as Webcam
- Expand surfaceflinger cpuset to all cores
- Clean up 32-bit pinner configuration
- Nuke ATFWD and tcmd daemons
- Fix SurfaceFlinger properties for smooth screen recording
- Enable wide color gamut

**Date:** 14/09/2026
- Improve RichTap Haptics
- Enable Inbuilt Updater app for Unoffcial Build
- Enable VoNR support
- Fix Type-C headset mic not working in calls and recordings
- Fix rare, random Bluetooth failures
- Optimize UI rendering and caching for smoother scrolling and animations
- Fix stutters during screen recording and casting
- Clean up duplicate system properties
- Merge September security patch
- Merge Upstream changes
  
**Date:** 01/09/2026
- Fingerprint unlock fails when the screen is off and you disable lift to wake.
- RichTap haptic feedback(from pong) is now fully working across the entire system on A17
- Fixed WiFi taking 10-15 seconds to turn on
- Vibration strength now properly obeys your android settings
- Improved Auto-Brightness

**Date:** 23/08/2026
- Merge with Upstream
    
**Date:** 17/08/2026
- Initial Android 17 build
- Fixed Alert Slider

## VoltageOS v5.11 :: avalon
**Date:** 05/08/2026
- Initial Bringup for avalon
