- Get source code

  - Download latest source code [zip](https://github.com/vrcx-team/VRCX/archive/master.zip) or clone repo with `git clone "https://github.com/vrcx-team/VRCX.git"`

- Build .NET

  - Install [.NET 8.0 SDK x64](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)
  - Install [Microsoft Visual C++ 2019](https://aka.ms/vs/17/release/vc_redist.x64.exe)
  - Install [Visual Studio](https://visualstudio.microsoft.com/) or [Rider](https://www.jetbrains.com/rider) if they aren't already installed.
  - In Visual Studio "Open Project/Solution" and browse to the [Solution file](https://docs.microsoft.com/en-us/visualstudio/extensibility/internals/solution-dot-sln-file) provided inside the downloaded source code.
  - Set [Configuration](https://docs.microsoft.com/en-us/visualstudio/ide/understanding-build-configurations?view=vs-2019) to `Release` and Platform to `x64`
  - Restore [NuGet](https://docs.microsoft.com/en-us/nuget/consume-packages/package-restore#restore-packages-automatically-using-visual-studio) packages.
  - [Build](https://docs.microsoft.com/en-us/visualstudio/ide/building-and-cleaning-projects-and-solutions-in-visual-studio) Solution.

- Build Node.js

  - Download and install [Node.js](https://nodejs.org/en/download/).
  - Run `build-node.js.cmd`.
  - Run `make-junction.cmd`.

- Create release zip
  - Run `make-zip.cmd` for [Bandizip](https://www.bandisoft.com/bandizip) or `make-zip-7z.cmd` for [7-Zip](https://www.7-zip.org).