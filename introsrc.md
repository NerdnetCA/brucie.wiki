The core package is currently a thin layer over lidbgdx's own class heirarchy.

# Overview

Start by reading these files:

  * DesktopLauncher
  * BrucieConfig
  * BrucieCore
  * NewUiTest

# DesktopLauncher

This is the code entrypoint for the the desktop build.

You can find this under the desktop module source tree.

You will find that it hardcodes a few values, instantiates a BrucieConfig and a BrucieCore, and then passes these to a LWJGL call. (LightWeight Java Game Library)

If you have a repository/branch with desktop tests, you may find a line such as the following:
`bconfig.setSceneConfig("filepath.json");`
This sets a custom path for the scene definition file. The result is that when using this as the code entrypoint, the scene map, and therefore the entire game, is different.

# BrucieConfig

There is much to be improved here.  This is under the "core" module source tree.

# BrucieCore

This is what replaces "MyGdxGame" in the default LibGDX template.

Most of the actual functionality is in the superclass, BrucieGame, but we don't need to worry about that for now.

# NewUiTest

This is an example Scene.. it is rough, and basic.

