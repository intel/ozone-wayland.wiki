* [Architectural Overview](#overview)
  * [Chromium Ozone](#ozone)
  * [Multi-process architecture](#multiprocess)
* [Rendering and Drawing](#drawing)
* [Input Handling](#input)
* [Running path](#running)
  * [Initialization](#initialization)

<a name="overview"/>
### Architectural Overview

TODO(vignatti): draw diagrams to show the architecture overview.

<a name="ozone"/>
#### Chromium Ozone

[Ozone]( http://www.chromium.org/developers/design-documents/ozone) is a set of classes in Chromium for abstracting different window systems on Linux. It provides abstraction for the construction of accelerated surfaces underlying [Aura UI framework](http://www.chromium.org/developers/design-documents/aura/graphics-architecture), input devices assignment and event handling.

Before when using Aura on Linux, all the native windowing system code (X11) was spread throughout Chromium tree. Now the idea is that Ozone will abstract the native code and because it's a set of class factories, it will switch for whoever is the window system. The biggest advantage of this API is that it allows to implement the needed window system bits externally from the Chromium tree, which is great because it is where the loaded work situates.

Worth to mention also that when Aura is used, there's no need for graphics toolkits, such as GTK+, EFL etc.

<a name="multiprocess"/>
#### Multi-process architecture

TODO(kalyan): talk about [multi-processed nature of Chromium](http://www.chromium.org/developers/design-documents/multi-process-architecture) and how oz-wl deals with it specially regarding Wayland's wl_surface that is not able to be shared among process and decision of not using the mini Wayland compositor approach to solve it.

<a name="drawing"/>
### Rendering and Drawing

TODO(kalyan): offscreen rendering, compositor methods, etc.

<a name="input"/>
### Input handling

TODO(etrunko): describe the overview functioning.

### 

<a name="running"/>
### Running path

<a name="initialization"/>
#### Initialization

TODO(vignatti): single process and multi-process using IPC

### 