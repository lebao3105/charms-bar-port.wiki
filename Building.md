# Building CharmBar

So you'd like to build this project yourself. No problem at that!

## Requirements

* Visual Studio 2022 with .NET workload with Windows 10 SDK
> Currently this targets Windows 10 17763 as minimum version. Object might change.
> Change if needed.

* Working internet connection, and enough disk space (Visual Studio Installer will tell you how much it needs)

* Git (can be installed from Visual Studio Installer)

Please note that built binaries are placed in `<project root>\src\CharmsBar\bin`.

## Build and run from Visual Studio

Open Visual Studio and clone the project from there. Open the solution file (.sln) if prompted (or not opened by VS itself).

See that green-filled play button? This will build and run the application with a debugger. The button next to it, a green but only the stroke button, won't use a debugger.

You can switch between Debug and Release branches, target CPU.

First build (after cleanse too) will take minutes installing Nuget dependencies.

## Build and run from command line

Open Developer Command Prompt.

Go to somewhere accessible with `cd` command, for example the homefolder: `cd %USERPROFILE%`.

Clone the repository using `git clone <url>`. `cd` to the cloned folder.

Run `msbuild /restore src/CharmsBar.sln` to build.

Adding `/p:Configuration=Debug` will build the project in debug variant, `/p:Configuration=Release` will do the opposite.