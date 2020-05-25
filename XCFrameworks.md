# XCFrameworks

## When

XCFrameworks were introduced with Xcode 11 at WWDC 2019.

## What

Provide a common bundling approach for all supported platforms / languages, including AppStore.

## Why

Reduces the myriad of packaging options for Swift / Objective-C, and iOS / macOS / tvOS / iPadOS / watchOS. In addition, it provides an option to support Swift ABI stability which is common pain point when packaging Swift binaries.

## How

After creating all the target slices:

```bash
xcodebuild archive ...  -archivePath ... SKIP_INSTALL=NO BUILD_LIBRARIES_FOR_DISTRIBUTION=YES
```

combine the slices into an XCFramework via:

```bash
xcodebuild -create-xcframework -framework ... -framework ... -output Demo.xcframework
```
