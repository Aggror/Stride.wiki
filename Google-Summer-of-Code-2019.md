Here is a list of Google Summer of Code 2019 proposals.

Please use this list as an inspiration, and feel free to come up with your own idea.

## Editor

### Terrain editor & renderer

Xenko could have much more use case if it came out of the box with a powerful terrain editor, renderer and physics integration.

### Asset & Project system improvements

Xenko is based is working with Visual Studio solutions and C# projects, which also contain Xenko assets.

There are quite a few improvements that could be done:

* Background asset loading (for much faster project opening)
* Asset HDD reloading (if something changes on HDD)
* Better Roslyn integration (the code is still in transition from old Xenko projects to VS projects, there is still various rewrite/improvements to finish)

GitHub issue: https://github.com/xenko3d/xenko/issues/178

### In-editor preview and editing

Currently, user needs to compile and start its game after any asset edit.

We would like to streamline the process by making the game running inside the editor (can still be out of process, or even possibly remote).
Also, we would like to be able to edit various properties of the live game using the editor, and possibly copy them back to design-time assets.

GitHub issue: https://github.com/xenko3d/xenko/issues/333

### Visual Scripting

Xenko already contain an (non-relased) prototype for Visual Scripting (think Unreal blueprints).
It highly leverage Roslyn (Microsoft opensource C# compiler API) to emit code, report errors and allow user to write custom code blocks easily.

It would be good to finish to design and implement this feature.

GitHub issue: https://github.com/xenko3d/xenko/issues/19

## Engine

### Entity Component System improvements

Some improvements needs to be done to our entity-component system:

* cache localized data
* easier parallelism/jobs
* easier background preloading to avoid stuttering when a new entity is added to scene

GitHub issue: https://github.com/xenko3d/xenko/issues/132

### Task/Job System rewrite

Make our task system alloc-free (possible with recent C# version) so that people are not afraid to create thousands of scripts with `await`.

Reorganize task system so that we can wait various points of engine.
So far we only have Update, but we want a much finer control to resume scripts before/after draw, physics, and even custom gameplay steps (one idea is to use a graph node editor to describe the various steps).

GitHub issue: https://github.com/xenko3d/xenko/issues/20

### Unified Material System

Currently, we have a nice material system for meshes but it is not currently being used for sprites, UI and other things.
The idea for this task would be to generalize it so that it could be used in other parts of the engine.

GitHub issue: https://github.com/xenko3d/xenko/issues/106

### Rendering: new techniques & improvements

There quite a bunch of rendering techniques/effects in Xenko. However, we need help to improve the existing ones and add new ones.
We could either point you toward some specific techniques we would like to get added/improved, but feel free to come up with your own proposals.

## Cross-platform

### Cross-platform editor (Avalonia?)

Currently, Xenko GameStudio is built on top of WPF.
This is going to be problematic if we want to make the editor cross-platform (macOS & Linux).

First, we will need to take a quick look and agree on a framework to switch to (Avalonia might be a good candidate since it is close to WPF, but other options might be considered).
Then we can prototype a few things and start to move parts of the editor to this new framework.

GitHub issue: https://github.com/xenko3d/xenko/issues/8

### Remove managed C++ code from editor

Another part that will be necessary to make Xenko cross-platform is its asset pipeline.
Currently, some specific parts of it are written in Managed C++, more specifically the part importing meshes (using [Assimp](http://www.assimp.org/) and [FBX SDK](https://www.autodesk.com/developer-network/platform-technologies/fbx-sdk-2019-0)).
We want to rewrite this code to be portable on other platforms using C++ and C#.

GitHub issue: https://github.com/xenko3d/xenko/issues/360