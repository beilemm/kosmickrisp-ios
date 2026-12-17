# kosmickrisp-ios

Builds [Mesa's KosmicKrisp](https://docs.mesa3d.org/drivers/kosmickrisp.html) Vulkan-on-Metal driver for **iOS (arm64)** on [Codemagic](https://codemagic.io) and packages it as a small **Fabric mod** so Minecraft: Java Edition can use Vulkan through LWJGL on iOS launchers.

## What it produces

| Artifact | Description |
| --- | --- |
| `kosmickrisp-ios-0.1.0.jar` | Fabric mod that bundles the driver and points LWJGL at it |
| `mesa/ios/**/*.dylib` | Raw iOS build of `libvulkan_kosmickrisp.dylib` |
| `build.log` | Full ninja build log (useful when a build fails) |

## How it works

1. **Host tools.** Builds `mesa-clc` and the precompiler for macOS, since they must run during the cross build.
2. **Patches Mesa for iOS.**
   - Guards `displaySyncEnabled` (macOS only).
   - Replaces the macOS-only `mach_vm.h` include with iOS declarations.
   - Exports `vkGetInstanceProcAddr` so LWJGL can `dlopen` the driver without the Vulkan loader.
3. **Cross-compiles** the driver with the iphoneos SDK for `arm64-apple-ios26.0`.
4. **Packages the jar.** A pre-launch entrypoint (`kk.KK`) extracts the dylib to a temp file and sets `org.lwjgl.vulkan.libname`. The dylib is ad-hoc signed.

## Usage

1. Push `codemagic.yaml` to a repository connected to Codemagic.
2. Run the `kosmickrisp-ios` workflow (Mac mini M2, up to 120 minutes).
3. Download `kosmickrisp-ios-0.1.0.jar` from the build artifacts.
4. Put the jar in your instance's `mods/` folder (Fabric loader required).

## Known limitations

- The workflow hardcodes `/opt/homebrew/bin/python3.14`. If the Codemagic image changes, update that path.
- Loading a dylib from a temp folder depends on your iOS launcher and signing method. Some setups may need re-signing or a different extraction path.
- This builds the **Vulkan driver only**. Mods with their own native libraries (for example SuperResolution, which looks for `libSuperResolution+macarm64+release.dylib`) need their own iOS builds.
- Mesa is cloned from `main` with `--depth 1`, so upstream changes can break the patches. Pin a commit if you need reproducible builds.

## Licenses

- This repository's files: MIT, see [LICENSE](LICENSE).
- Mesa and KosmicKrisp: MIT, see the [Mesa license documentation](https://docs.mesa3d.org/license.html). Mesa's own copyright notices stay with its code.
- Not affiliated with Mojang, Microsoft, Mesa, LunarG or Apple. Minecraft is a trademark of Mojang AB.
