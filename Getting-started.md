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