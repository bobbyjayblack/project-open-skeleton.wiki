# Windows setup

Use 64-bit Windows with Unreal Engine **5.8**, a supported Visual Studio C++ toolchain, the Windows SDK, Git, Git LFS, and Blender for asset work. Unreal includes the .NET runtime used by its build tools; a separate .NET installation is not required by these scripts.

From the repository root, run the read-only prerequisite check:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\Scripts\Setup.ps1
```

The helpers find Unreal through `UE_ROOT`, Epic Launcher installation metadata, registered engine locations, or the standard `Program Files\Epic Games\UE_5.8` directory. For a custom engine location, set `$env:UE_ROOT = 'D:\Engines\UE_5.8'`. Set `BLENDER_EXE` to a custom Blender executable if needed. Paths are local environment settings, not repository configuration.

## Installing missing prerequisites

Installation is opt-in. To install missing supported tools with WinGet and add missing Visual Studio C++/Windows SDK components, run the following from an administrator PowerShell when machine-wide installation requires it:

```powershell
.\Scripts\Setup.ps1 -InstallMissing
```

This accepts the package/source terms used by WinGet for the selected missing packages, requests silent installs, and never initiates a reboot. It does not install Unreal or create/sign into accounts. Install Unreal 5.8 through the [official Epic Games Launcher flow](https://dev.epicgames.com/documentation/en-us/unreal-engine/installing-unreal-engine); account access and Epic's applicable agreement are handled there. If WinGet is missing, install Microsoft's [App Installer](https://learn.microsoft.com/en-us/windows/package-manager/winget/) and reopen PowerShell.

Visual Studio 2022 Build Tools with the C++ tools is sufficient for command-line builds. The optional full IDE is not required. The installer path adds the x64/x86 MSVC component and Windows 11 SDK 26100. If an existing compiler is still rejected after component modification, update that Visual Studio installation in Visual Studio Installer, then rerun the check. UE 5.8 bans several compiler builds: consult `Engine/Config/Windows/Windows_SDK.json` in your engine installation. The helper checks the compiler executable's actual product version, because its enclosing MSVC directory can retain an older family number. [Microsoft's installer command-line reference](https://learn.microsoft.com/en-us/visualstudio/install/use-command-line-parameters-to-install-visual-studio).

The initial workstation check found UE 5.8.0, VS 2022 Build Tools with actual MSVC **14.44.35228.0** (family directory `14.44.35207`), Windows SDK **10.0.26100.0**, Blender 5.1, Git, and Git LFS already installed. These are observations, not hardcoded user paths or requirements for a specific patch version.

## Build and launch

```powershell
# Install Git LFS hooks for this checkout, then materialize tracked binary assets.
git lfs install --local
git lfs pull

# Build the editor module, then open the interactive desktop simulation.
.\Scripts\Build.ps1
.\Scripts\Launch.ps1

# Open the full Unreal Editor instead.
.\Scripts\Launch.ps1 -Editor

# Compile the standalone game target.
.\Scripts\Build.ps1 -Target Game -Configuration Development

# Cook and package a Windows application.
.\Scripts\Package.ps1 -Configuration Development
```

Close the editor before a full rebuild if Live Coding has it locked. `Build.ps1` waits for Unreal's build mutex and reports a nonzero build result as an error. `Launch.ps1` uses the editor executable in game mode by default, so build the editor module first. Packaging writes to ignored `Builds/Windows/<Configuration>` and includes prerequisite installer files. Run the packaged executable from that output directory to test without the editor. Packaging requires saved content/maps to be available; it is separate from compiling C++.

Generated `Binaries`, `Intermediate`, `Saved`, caches, and packaged output stay out of Git. `.gitattributes` tracks Unreal maps/assets and common binary source assets through Git LFS. Check binary asset licenses before adding them to the repository.

## Optional VR

The desktop simulation does not require a headset or a VR SDK. For VR, install the software supplied by your headset vendor, connect the headset, and select that software's **OpenXR runtime** as active. The setup helper checks the 64-bit Windows runtime registration at `HKLM\SOFTWARE\Khronos\OpenXR\1\ActiveRuntime` and confirms its JSON manifest exists. A registration alone does not verify headset availability or tracking.

```powershell
.\Scripts\Launch.ps1 -VR
```

No active runtime was registered during the initial workstation check. The user confirmed that no headset is available yet; support is prepared for later. The correct runtime depends on the headset. These scripts do not install arbitrary vendor SDKs or change the active runtime. See [Epic's OpenXR prerequisites](https://dev.epicgames.com/documentation/en-us/unreal-engine/openxr-prerequisites-in-unreal-engine) for the runtime setup process.

## Versioned library and publication

For packaged-only desktop use, Unreal Editor and the build tools are unnecessary: use 64-bit Windows 10/11, the tested DirectX 12 renderer, current compatible graphics drivers, and the prerequisite installer included under the packaged Engine directory. Hardware minimums are unmeasured; the README separates development tools, optional VR/authoring tools, disk usage and measured hardware.

After building, follow [LIBRARY.md](https://github.com/bobbyjayblack/project-open-skeleton/wiki/LIBRARY) to import the supplied snapshot. Runtime data stays under `%LOCALAPPDATA%/ProjectOpenSkeleton`; packaging never overwrites that authored library. `Package.ps1` places [LICENSE.md](https://github.com/bobbyjayblack/project-open-skeleton/wiki/LICENSE) alongside the packaged launcher. The engine and other dependencies retain their own terms.

See the [documentation index](https://github.com/bobbyjayblack/project-open-skeleton/wiki/Home) for all project guides and the generated GitHub wiki.


---
Source: [Docs/SETUP.md](https://github.com/bobbyjayblack/project-open-skeleton/blob/main/Docs/SETUP.md). Regenerate with `Scripts/build_wiki.py`; edit the repository source to keep both copies aligned.
