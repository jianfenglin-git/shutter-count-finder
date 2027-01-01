# Shutter Count Finder

A native macOS and Windows app for reading camera shutter and exposure counters from photos taken with the camera or USB/Wi-Fi connections to the camera.

**System requirements:** macOS 14 or later (Apple silicon or Intel). The Windows package is x64 and targets Windows 11; its packaging minimum is Windows 10 version 2004 (build 19041).

![Shutter Count Finder showing a Sony a7C II, a demo serial number and the current date](Screenshots/sony-a7c-ii.png)

*Illustrative Sony a7C II reading: 1,134 mechanical actuations, synthetic serial DEMO-000001. The screenshot is rendered from the actual macOS app. It contains no owner's photo or serial number.*

## Features

- Read shutter count from manually selected original JPEG or RAW files taken with the camera.
- Connect supported Canon cameras over USB or Wi-Fi, Fujifilm cameras over USB, Leica M11-family cameras over USB, Leica M10-family cameras over Wi-Fi, and read shutter count from the camera directly.
- Search 342 supported camera models across 10 brands in Help (?) button → Supported cameras. For 322 models the app can read a count; for 20 models it guides you through the camera’s own service menu. When several methods are available, the preferred one is listed first.
- Display the model name, optional camera serial number/current date, counter value and counter meaning; save the result as a PNG.
- Published on Mac App Store and Microsoft Store.

A counter may mean mechanical actuations, electronic exposures, a combined total, a resettable image count, or an upper bound. Support varies by camera, firmware and method.

Photos are processed locally using bundled ExifTool and Perl. No photo is uploaded to the web. Direct-camera reads save local diagnostics that can contain serial numbers and network identifiers. If you have a problem with your specific camera model, you can click the help button to email the app screenshot and local diagnostics file to the app author. See the [privacy policy](https://jianfenglin-git.github.io/shutter-count-finder/privacy.html) and [support page](https://jianfenglin-git.github.io/shutter-count-finder/).

## Where the numbers come from

A photo records a shutter counter **at the time of the exposure**. USB and Wi-Fi query the camera **at the time of the check**. Even on the same body these need not be the same number: an image counter can include silent electronic exposures that did not move the mechanical shutter.

### Original JPEG and RAW files

The app runs bundled ExifTool locally. It reads `Make` and `Model` to select the camera profile, then looks for numeric counters in the manufacturer's **MakerNotes** (camera-specific metadata). The names below are ExifTool field names, not universal EXIF tags. A similarly named XMP field, the filename sequence, or the number of files on the card is not used to estimate shutter wear.

| Camera examples | Field used | What the result means |
| --- | --- | --- |
| Sony a7C II (`ILCE-7CM2`) | `Sony:ShutterCount` | Mechanical actuations on this model; fully electronic exposures are excluded. On bodies that also emit `ShutterCount2` or `ShutterCount3`, those are separate fields, not values to add together. |
| Nikon D70, D850 | `Nikon:ShutterCount`; `MechanicalShutterCount` where present | The D70 reviewer sample reports 526. A D850 can report both a total and a separate mechanical count; when they differ, the app can show the distinct mechanical value rather than treating both as wear. |
| Fujifilm X-series and GFX | `FujiFilm:ImageCount` (MakerNote `0x1438`) | Fujifilm shutter count in photo EXIF only has 15 bits, so the value goes up to 32,767 and then reset to 0. The app labels it **Image count**, not lifetime mechanical actuations. USB reading for Fujifilm doesn’t have such limitation and is preferred. |
| Canon EOS mirrorless | `ShutterCount` in Canon MakerNotes, including manufacturer metadata in numbered CR3 tracks | On the EOS R6, the photo count includes mechanical and electronic exposures. On the R6 Mark III, an available `ImageCount` is a count since card formatting, not a lifetime total, thus USB reading is preferred. |
| Supported Pentax, Ricoh, Samsung and Hasselblad bodies | Manufacturer-recorded `ShutterCount` on models such as the Pentax K-1, Ricoh GR III, Samsung GX-20 and Hasselblad HV | The tag is readable on these bodies; its name alone does not establish which shutter modes it includes.|

### Direct camera readings

USB uses the Picture Transfer Protocol (PTP) through macOS ImageCaptureCore or Windows Portable Devices. Supported Wi-Fi readers use PTP/IP directly on the local network; they do not need to download a photo from the card.

| Brand and route | What the reader checks |
| --- | --- |
| Canon EOS, USB or supported Wi-Fi | Supported older EOS bodies such as the 5D Mark III expose a 32-bit counter at `0xD1AC`. Some mirrorless bodies instead return two fields in EOS property `0xD167`. The R5 Mark II reader uses field A; the RP reader uses field B. A result such as **≤ 5,000** is an upper bound, not an exact reading of 5,000, as the model saves the count in 1000 increments.|
| Canon EOS, model-specific USB | The 5D Mark IV, 5DS R and 6D Mark II use a different reader: a 24-bit counter in a model-specific response rather than `0xD1AC` or `0xD167`. Those three bodies have hardware reference readings; the Wi-Fi reader does not use this USB fallback. |
| Fujifilm, USB | The app reads the descriptors and 32-bit values for `0xD310` and `0xD154`. Verified on X-T5 that a mechanical shot incremented the count and an electronic shot did not. Other listed fifth-generation models are **experimental**: and not verified.|
| Leica M11 family, USB | M11, M11-P, M11 Monochrom and M11-D use the same reader. It requests camera statistics (`0x904D`) and displays only `Counter` → `Shutter Actions Count`. Verified on a M11 that the USB reading matches the service menu, and both include mechanical and electronic exposures. |
| Leica M10 family, Wi-Fi | The reader requests `TotalCaptureCount` (`0xD645`). Verified on a M10 that the value matched the camera's service menu reading, and includes only mechanical exposures as M10 doesn’t have electronic shutter. The M10-P, M10-R and M10 Monochrom reuse this reader logic.|

**On-camera guidance is not a USB or Wi-Fi read.** For example, the Leica M9 shows its count under **Body Debug Data**, and supported Panasonic Lumix bodies display **SHTCNT** in their service menus. The Fujifilm X100VI is different: its **regular menu** has **SET UP → USER SETTING → SHUTTER COUNT**. Use **Help → Supported cameras** to see the methods for your exact model, preferred method first.

## Build on macOS

Requires macOS 14+, full Xcode with Icon Composer support, Python 3, and the command-line build tools. The Perl build downloads a checksum-pinned upstream archive; the application itself does not download executable components.

```sh
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
bash scripts/build-perl-runtime.sh arm64  # use x86_64 on Intel
bash scripts/build-app.sh
open 'build/Shutter Count Finder.app'
```

The local build is ad-hoc signed and needs no maintainer certificate. To build a universal app, prepare both Perl architectures and run:

```sh
APP_ARCHS='arm64 x86_64' CONFIGURATION=release bash scripts/build-app.sh
```

App Store archives, signing configuration, certificates, provisioning profiles and submission materials are intentionally excluded from this source distribution.

## Build on Windows

See [Windows/README.md](Windows/README.md) for WPF/.NET prerequisites and the native USB helper. The Windows build uses the same camera catalog and decoder parity fixtures as macOS.

## Tests

```sh
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
python3 scripts/fetch-test-photo.py  # optional pinned upstream JPEG; remains ignored
bash scripts/test.sh
python3 scripts/test-canon-wifi.py
python3 scripts/test-leica-wifi.py
```

The photo download is optional: checks that require it report a skip when it is absent. The network checks use local camera simulators; they do not establish physical-camera compatibility. Raw camera sessions, test logs and sample photos are not part of this repository. Small sanitized protocol fixtures are retained to test decoding and cleanup; their provenance is in [the fixture README](Tests/ShutterCoreTests/Fixtures/README.md).

## Source layout

| Path | Purpose |
| --- | --- |
| `Sources/ShutterCore` | Metadata decoding, camera catalog, bounded protocol parsers and diagnostics |
| `Sources/ShutterCount` | SwiftUI app, camera discovery, reading workflow and sharing |
| `Windows` | WPF app, portable C# core, Windows USB transport and tests |
| `Tests/ShutterCoreTests`, `Checks` | Unit tests, sanitized protocol fixtures and portable checks |
| `App`, `Design` | Runtime metadata/entitlements and the selected icon artwork |
| `scripts` | Local builds, regression checks, preview capture and publication audit |
| `Tools`, `Screenshots` | Synthetic screenshot capture and Swift-to-Windows parity generation |
| `site` | Static support/privacy website; no private review samples |

See [ARCHITECTURE.md](ARCHITECTURE.md) for the reading flow and invariants, and [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines.

## License

Original project code and authored assets use the [MIT license](LICENSE), copyright 2026 Jianfeng Lin. **ExifTool, Perl and other dependencies retain their own licenses**; they are not relicensed under MIT. Read [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) before redistributing the app.
