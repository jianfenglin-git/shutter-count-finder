# Shutter Count Finder

A native macOS and Windows app for reading available camera shutter and exposure counters from original photos or supported USB/Wi-Fi connections.

**System requirements:** macOS 14 or later (Apple silicon or Intel). The Windows package is x64 and targets Windows 11; its packaging minimum is Windows 10 version 2004 (build 19041). Windows 11 on Arm includes x64 emulation. A native Windows ARM64 package is not currently provided.

## Features

- Read camera shutter count from manually selected original JPEG and RAW files.
- Connect supported Canon cameras over USB or Wi-Fi, Fujifilm cameras over USB, and Leica M10-family cameras over Wi-Fi.
- Fujifilm USB is hardware-verified on the X-T5. The same read-only counter check is experimental on X-H2, X-H2S, X-T50, X-E5, X-S20, X-M5, X100VI, X-T30 III, GFX100 II, GFX100S II and GFX100RF. On the X100VI you can also press MENU → SET UP → USER SETTING → SHUTTER COUNT. This is a standard camera menu.
- Search 341 models across 10 brands in Help → Supported cameras. For 318 models the app can read a count; for 23, including the Leica M9, it guides you through the camera’s own menu. When several methods are available, the preferred one is listed first.
- Display the model name, optional serial/date, counter value and counter meaning; save the result as a PNG.
- Submitted to the Mac App Store and Microsoft Store; both listings are pending review.

A counter may mean mechanical actuations, electronic exposures, a combined total, a resettable image count, or an upper bound. Support varies by camera, firmware and method. Implemented and inferred adapters do not all have independent hardware validation. 

Photos are processed locally using bundled ExifTool and Perl. No photo is uploaded to the web. Direct-camera reads save local diagnostics that can contain serial numbers and network identifiers. If you have a problem with your specific camera model, you can click the help button to email the app screenshot and local diagnostics file to the app author. See the [privacy policy](https://jianfenglin-git.github.io/shutter-count-finder/privacy.html) and [support page](https://jianfenglin-git.github.io/shutter-count-finder/).

## Where the numbers come from

A photo records a counter **as of the exposure**. USB and Wi-Fi query the camera **at the time of the check**. Even on the same body these need not be the same number: an image counter can include silent electronic exposures that did not move the mechanical shutter.

### Original JPEG and RAW files

The app runs bundled ExifTool locally. It reads `Make` and `Model` to select the camera profile, then looks for numeric counters in the manufacturer's **MakerNotes** (camera-specific metadata). The names below are ExifTool field names, not universal EXIF tags. A similarly named XMP field, the filename sequence, or the number of files on the card is not used to estimate shutter wear.

| Camera examples | Field used | What the result means |
| --- | --- | --- |
| Sony a7C II (`ILCE-7CM2`) | `Sony:ShutterCount` | Mechanical actuations on this model; fully electronic exposures are excluded. On bodies that also emit `ShutterCount2` or `ShutterCount3`, those are separate fields, not values to add together. |
| Nikon D70, D850 | `Nikon:ShutterCount`; `MechanicalShutterCount` where present | The D70 reviewer sample reports 526. A D850 can report both a total and a separate mechanical count; when they differ, the app can show the distinct mechanical value rather than treating both as wear. |
| Fujifilm X-series and GFX | `FujiFilm:ImageCount` (MakerNote `0x1438`) | ExifTool exposes the low 15 bits, so the photo value ranges from 0 to 32,767. It can roll over or reset and can include electronic shots. The app labels it **Image count**, not lifetime mechanical actuations. |
| Canon EOS mirrorless | `ShutterCount` in Canon MakerNotes, including manufacturer metadata in numbered CR3 tracks | On the EOS R6, the photo count includes mechanical and electronic exposures. On the R6 Mark III, an available `ImageCount` is a count since card formatting, not a lifetime total. |
| Supported Pentax, Ricoh, Samsung and Hasselblad bodies | Manufacturer-recorded `ShutterCount` on models such as the Pentax K-1, Ricoh GR III, Samsung GX-20 and Hasselblad HV | The tag is readable on these bodies; its name alone does not establish which shutter modes it includes. This is not a claim about every camera from these brands. |

### Direct camera readings

USB uses the Picture Transfer Protocol (PTP) through macOS ImageCaptureCore or Windows Portable Devices. Supported Wi-Fi readers use PTP/IP directly on the local network; they do not need to download a photo from the card.

| Brand and route | What the reader checks |
| --- | --- |
| Canon EOS, USB or supported Wi-Fi | Supported older EOS bodies such as the 5D Mark III expose a 32-bit counter at `0xD1AC`. Some mirrorless bodies instead return two fields in EOS property `0xD167`. The R5 Mark II reader uses field A; the RP reader uses field B. A result such as **≤ 5,000** is an upper bound, not an exact reading of 5,000. The fields are never added or subtracted. |
| Canon EOS, model-specific USB | The 5D Mark IV, 5DS R and 6D Mark II use a different reader: a 24-bit counter in a model-specific response rather than `0xD1AC` or `0xD167`. Those three bodies have hardware reference readings; the Wi-Fi reader does not use this USB fallback. |
| Fujifilm, USB | The app reads the descriptors and 32-bit values for `0xD310` and `0xD154`. Both must have the expected format and agree; otherwise the app does not show a total. On the X-T5 a mechanical shot incremented the count and an electronic shot did not. Other listed fifth-generation models are **experimental**: agreement between the fields does not prove what shutter modes they count. |
| Leica M10 family, Wi-Fi | The reader requests `TotalCaptureCount` (`0xD645`). On the base M10 the value matched the camera's service-menu reading and increased by one after a photo. The M10-P, M10-R and M10 Monochrom reuse this reader; they do not have the same physical validation. |

**On-camera guidance is not a USB or Wi-Fi read.** For example, the Leica M9 shows its count under **Body Debug Data**, and supported Panasonic Lumix bodies display **SHTCNT** in their service menus. The Fujifilm X100VI is different: its **regular menu** has **SET UP → USER SETTING → SHUTTER COUNT**. Use **Help → Supported cameras** to see the methods for your exact model, preferred method first.
