For a local build, follow [Building CEmu](https://github.com/CE-Programming/CEmu/wiki/Building-CEmu). The default macOS presets build a static Qt and produce a runnable `CEmu.app`. Signing with a Developer ID and notarization are distribution steps.

## Prepare the app

1. Build `Mac-arm64-Release` for Apple silicon or `Mac-x64-Release` for Intel. Keep each architecture's output separate.
2. For shared Qt, use the CMake install step to deploy the Qt frameworks and plugins before signing. For example, from `gui/qt`, run `cmake --install CEmu.build/cpm/Mac-arm64 --config Release`. The preset's install directory is `CEmu.build/cpm/Mac-arm64/stage`.
3. Test the app on a Mac without the build environment. The bundled Qt targets macOS 14.4 or newer.

## Distribute a disk image

The [macOS release workflow](https://github.com/CE-Programming/CEmu/blob/master/.github/workflows/build.mac.workflow.yml) contains the current commands and disk image layout. For each architecture it performs the following steps when signing and notarization are configured.

1. Sign the app with a Developer ID Application identity, hardened runtime, and a secure timestamp. Sign any nested code before signing the outer bundle.
2. Package the app and an Applications shortcut using [create-dmg](https://github.com/create-dmg/create-dmg). Sign the disk image.
3. Submit the signed DMG with `xcrun notarytool submit` and wait for an accepted result.
4. Staple the ticket to the **DMG** with `xcrun stapler staple`. Check the finished image with `xcrun stapler validate` before distributing it.

See Apple's [notarization guide](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution) for account setup and troubleshooting.
