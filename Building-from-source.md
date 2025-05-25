## Windows

- Get source code
  - Download latest source code [zip](https://github.com/vrcx-team/VRCX/archive/master.zip) or clone repo with `git clone "https://github.com/vrcx-team/VRCX.git"`

- Build .NET
  - Install [.NET 9.0 SDK x64](https://dotnet.microsoft.com/en-us/download/dotnet/9.0)
  - Install [Microsoft Visual C++ 2019](https://aka.ms/vs/17/release/vc_redist.x64.exe)
  - Install [Visual Studio](https://visualstudio.microsoft.com/) or [Rider](https://www.jetbrains.com/rider) if they aren't already installed.
  - In Visual Studio "Open Project/Solution" and browse to the [Solution file](https://docs.microsoft.com/en-us/visualstudio/extensibility/internals/solution-dot-sln-file) provided inside the downloaded source code.
  - Set [Configuration](https://docs.microsoft.com/en-us/visualstudio/ide/understanding-build-configurations?view=vs-2019) to `Release` and Platform to `x64`
  - Restore [NuGet](https://docs.microsoft.com/en-us/nuget/consume-packages/package-restore#restore-packages-automatically-using-visual-studio) packages.
  - [Build](https://docs.microsoft.com/en-us/visualstudio/ide/building-and-cleaning-projects-and-solutions-in-visual-studio) Solution.

- Build Node.js
  - Download and install [Node.js](https://nodejs.org/en/download/).
  - Run the following commands from the **root of the project**, referencing the scripts in the `build-scripts` folder:
    ```cmd
    build-scripts\build-node.js.cmd
    build-scripts\make-junction.cmd
    ```
  - These scripts will set up the Node.js environment and create necessary symbolic links for the build process.

- Run
  - `.\build\Cef\VRCX.exe`
  - Auto build script changes with `npm run watch` then reload with `Ctrl + R`

- Create release zip
  - Run `build-scripts\make-zip.cmd` for [Bandizip](https://www.bandisoft.com/bandizip) or `build-scripts\make-zip-7z.cmd` for [7-Zip](https://www.7-zip.org) from the **root of the project**.

## Linux

- Get source code
  - Download latest source code [zip](https://github.com/vrcx-team/VRCX/archive/master.zip) or clone repo with `git clone "https://github.com/vrcx-team/VRCX.git"`

- Build .NET
  - Install Dotnet 9.0 SDK
    - arch `sudo pacman -S dotnet-sdk-9.0`
    - ubuntu `sudo apt install dotnet-sdk-9.0`
    - other [Install .NET on Linux](https://learn.microsoft.com/en-us/dotnet/core/install/linux)
  - Build with GUI or CLI
    - Open .sln file with Rider, restore nuget packages and build VRCX-Electron.
    - Run `dotnet build 'Dotnet/VRCX-Electron.csproj' -p:Configuration=Release -p:Platform=x64 -p:RestorePackagesConfig=true -t:"Restore;Clean;Build" -m --self-contained`

- Build Node.js
  - Install nodejs and npm
    - arch `sudo pacman -S nodejs npm`
    - ubuntu `sudo apt install nodejs npm`
    - other [Installing Node.js via Package Managers](https://nodejs.org/en/download/package-manager/all)
  - Restore node modules, only necessity for first build `npm ci`
  - Build main app `npm run prod-linux` or `npm run watch-linux`
  - Build electron, only necessity for first build `npm run build-electron`
  - Launch app `npm run start-electron`
