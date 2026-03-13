# FRP Bypass Helper v2.0
A Simple FRP bypass helper. It simply helps easily open Developer Options and Settings :P

```
Disclaimer: This tool is to be used for bypassing FRP on personal devices.
Please don't use for illegal uses. I will not be liable for any misuse of this tool.
```

## Installation
You can download a build from the releases.

[Download v2.0](https://github.com/Coden809/frp-bypass-helper/releases/download/2.0/app-release.apk)

**OR**

Compile Yourself:

* Clone the repo
* Run `./gradlew assembleRelease` for release build
* Run `./gradlew assembleDebug` for debug build

## Changelog

### v2.0
- Updated to Android API 33
- Updated dependencies to latest stable versions:
  - AppCompat 1.7.0
  - Material Design 1.12.0
  - ConstraintLayout 2.2.1
- Enabled ProGuard/R8 code shrinking for release builds
- Added explicit debug build configuration

## Build Requirements
- Android Studio Hedgehog or newer
- JDK 17 or higher
- Android SDK with API 33

# Credits
- **CypherpunkSamurai** - Original Author (https://github.com/CypherpunkSamurai/frp-bypass-helper)
- This fork - Maintained with updated dependencies

# License
MIT License - See [LICENSE](LICENSE) file
