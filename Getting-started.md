# Getting started with Visual Studio

Here's how to get a Visual Studio project set up to start using hvn3-engine in your game.

## Clone and compile hvn3-engine

First, compile `hvn3-engine` itself. This will produce a static library file `hvn3.lib` that you will link to in your project.

You can clone the project with git, or download the repository as a [.ZIP archive](https://github.com/gsemac/hvn3-engine/archive/master.zip).

The [Allegro](https://github.com/liballeg/allegro5) library is required to compile `hvn3-engine`. The `Allegro` NuGet package should be downloaded and installed automatically, but if it isn't, go to `Tools > NuGet Package Manager > Manage Nuget Packages for Solution...` and install it before attempting to compile. 

If you open the solution in a version of Visual Studio later than Visual Studio 2015, it may ask if you'd like to upgrade the project. Doing so should not cause any problems, but if you have issues compiling, reverting the platform toolset to `Visual Studio 2015 (v140)` may resolve it.

Using the Debug configuration, you'll end up with `Debug\hvn3.lib` under x86, and `x64\Debug\hvn3.lib` under x64 after compilation. Similarly, Using the Release configuration, you'll have `Release\hvn3.lib` and `x64\Release\hvn3.lib` respectively. Which one you link to in your project depends your project's build configuration.

## Create your game project

Create a new Solution in Visual Studio. This will be your game, so name it accordingly.

### Packages

Because `hvn3-engine` depends on Allegro, the Allegro library is required here too. The easiest route is to install it via NuGet under `Tools > NuGet Package Manager > Manage Nuget Packages for Solution...`. If you don't have the NuGet package manager installed, you can install it via the Visual Studio Installer.

After Allegro has been installed, you need to enable a few add-ons that are used by `hvn3-engine`. In the Solution Explorer, right click your project, select `Properties`, and under `Allegro 5`, set `Image Addon`, `Truetype Font Addon`, `Primitives Addon`, `Audio Addon`, `Audio Codec Addon`, `Dialog Addon`, `Memory File Addon`, and `Font Addon` to `Yes`. Click `Apply` to save your changes.

### Includes

Next, you need to add the engine's header files directory to your include directories. You can do this by setting `General > Additional Include Directories` under the `C\C++` property page. If you don't see it, just add an empty C++ source file to your project (e.g., `main.cc`). The `C\C++` property page will now be available.

You'll want to include the `hvn3-engine\hvn3\include` folder (or `hvn3-engine-master\hvn3\include` if you used the .ZIP archive). If you have your project in the same directory as the engine files, you can use something like `$(SolutionDir)..\hvn3-engine\hvn3\include` for portability, as opposed to an absolute path.

### Linker

Lastly, you need to set the linker settings to link to the `hvn3.lib` library you compiled earlier.

Under `Linker > General`, you need to add the library directory to `Additional Library Directories`. The directory you add here depends on your build configuration. For example:

* **Debug, x86 (Win32):** `$(SolutionDir)..\hvn3-engine\Debug`
* **Debug, x64:** `$(SolutionDir)..\hvn3-engine\x64\Debug`
* **Release, x86 (Win32):** `$(SolutionDir)..\hvn3-engine\Release`
* **Release, x64:** `$(SolutionDir)..\hvn3-engine\x64\Release`

It would be wise to set all of these for their respective configurations to avoid compilation problems later on if you happen to change your build configuration.

Under `Linker > Input`, add `hvn3.lib` to `Additional Dependencies`. Fortunately, this remains the same for all configurations (make sure you have `All Configurations` and `All Platforms` selected when you change this setting).