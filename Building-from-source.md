## Windows

- Get source code
  - Download latest source code [zip](https://github.com/vrcx-team/VRCX/archive/master.zip) or clone repo with `git clone "https://github.com/vrcx-team/VRCX.git"`

- Build Node.js
  - Download and install "Windows Installer (.msi)" for [Node.js LTS](https://nodejs.org/en/download/).
  - Browse to `build-scripts\node` folder and run these files in this order.
    - Restore node modules (only necessity for first build) `restore-node-dependencies.cmd`
    - Choose your build type (needs to match up with dotnet) Release/Debug: `build-node-release.cmd`/`build-node-debug.cmd`
    - In `build-scripts` open `make-junction.cmd`
  - These scripts will set up the Node.js environment and create necessary symbolic links for the build process.

- Build .NET
  - Install [.NET 10.0 SDK x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)
  - Install [Microsoft Visual C++ 2022](https://aka.ms/vs/17/release/vc_redist.x64.exe)
  - Install [Visual Studio](https://visualstudio.microsoft.com/) or [Rider](https://www.jetbrains.com/rider) if they aren't already installed.
  - Install [NSIS](https://sourceforge.net/projects/nsis/)
  - Install [7-zip](https://www.7-zip.org/download.html)
  - In Visual Studio/Rider "Open Project/Solution" and browse to the [Solution file (.sln)](https://docs.microsoft.com/en-us/visualstudio/extensibility/internals/solution-dot-sln-file) provided inside the downloaded source code.
  - Set [Configuration](https://docs.microsoft.com/en-us/visualstudio/ide/understanding-build-configurations?view=vs-2019) to Release/Debug (needs to match up with node.js), Platform to "x64" and Project to "VRCX-Cef".
  - Restore [NuGet](https://docs.microsoft.com/en-us/nuget/consume-packages/package-restore#restore-packages-automatically-using-visual-studio) packages.
    - VS: Right click "Solution" in Solution Explorer -> Restore NuGet Packages
    - Rider: Tools -> NuGet -> NuGet Restore
  - [Start/Run](https://docs.microsoft.com/en-us/visualstudio/ide/building-and-cleaning-projects-and-solutions-in-visual-studio) Project.

## Windows Extras

- Run build outside of IDE
  - `.\build\Cef\VRCX.exe`
  - Release: Build script changes with `npm run prod` then reload with `Ctrl + R`
  - Debug: First run `npm run prod` to copy needed files then run `npm run dev` for hot-reload.

- Overlay debug
  - in Chrome visit `chrome://inspect`
  - Configure network targets, add `localhost:8089`

- Create release zip
  - Run `build-scripts\make-zip.cmd` for [Bandizip](https://www.bandisoft.com/bandizip) or `build-scripts\make-zip-7z.cmd` for [7-Zip](https://www.7-zip.org) from the **root of the project**.

- Create release setup
  - Run `build-scripts\build-all.ps1` this will also runs all the steps above for you.

## Linux (x64/arm64)

- Packages needed for running AppImage, will vary depending on distro, if you can already run the AppImage you don't need to install these
  - Ubuntu >= 24.04 ONLY libfuse2t64
  - Otherwise check distro: zlib1g, fuse, fuse2, libfuse2

- Get source code
  - Download latest source code [zip](https://github.com/vrcx-team/VRCX/archive/master.zip) or clone repo with `git clone "https://github.com/vrcx-team/VRCX.git"`

- Build .NET
  - Install Dotnet 10.0 SDK
    - arch `sudo pacman -S dotnet-sdk-10.0`
    - ubuntu `sudo apt install dotnet-sdk-10.0`
    - other [Install .NET on Linux](https://learn.microsoft.com/en-us/dotnet/core/install/linux)
  - Build Dotnet
    - GUI: Open solution file (.sln) with Rider, restore NuGet packages and build project "VRCX-Electron".
    - CLI (x64): `dotnet build 'Dotnet/VRCX-Electron.csproj' -p:Configuration=Release -p:WarningLevel=0 -p:Platform=x64 -p:PlatformTarget=x64 -p:RestorePackagesConfig=true -t:"Restore;Clean;Build" -m -a x64`
    - CLI (arm64): `dotnet build 'Dotnet/VRCX-Electron-arm64.csproj' -p:Configuration=Release -p:WarningLevel=0 -p:Platform=arm64 -p:PlatformTarget=arm64 -p:RestorePackagesConfig=true -t:"Restore;Clean;Build" -m -a arm64`

- Build Node.js
  - Install nodejs and npm
    - arch `sudo pacman -S nodejs npm`
    - ubuntu `sudo apt install nodejs npm`
    - other [Installing Node.js via Package Managers](https://nodejs.org/en/download/package-manager/all)
  - Restore node modules, only necessity for first build `npm ci`
  - Build main app `npm run prod-linux`
  - Build Electron AppImage
    - x64 `npm run build-electron`
    - arm64 `npm run build-electron-arm64`

- Run with hot-reload
  - In a separate terminal run `npm run dev-linux`
  - Launch app with `npm run start-electron`


## macOS (x64/arm64)
- Install [brew](https://brew.sh)
- `brew install --cask dotnet-sdk@10`
- `brew install node git`
- `git clone "https://github.com/vrcx-team/VRCX.git"`
- `cd VRCX`
- `npm ci`
- `npm run prod-linux`
- arm64
  - `dotnet build 'Dotnet/VRCX-Electron-arm64.csproj' -p:Configuration=Release -p:WarningLevel=0 -p:Platform=arm64 -p:PlatformTarget=arm64 -p:RestorePackagesConfig=true -t:"Restore;Clean;Build" -m -a arm64`
  - `npm run build-electron-arm64`
- x64
  - `dotnet build 'Dotnet/VRCX-Electron.csproj' -p:Configuration=Release -p:WarningLevel=0 -p:Platform=x64 -p:PlatformTarget=x64 -p:RestorePackagesConfig=true -t:"Restore;Clean;Build" -m -a x64`
  - `npm run build-electron`
- `npm run start-electron` or open ./VRCX/build folder for .app and .dmg files
- Optionally sign the app bundle `codesign --sign - --deep build/mac/VRCX.app/`
