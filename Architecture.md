* [Overview](#overview)
* [Chromium Ozone](#ozone)
* [Running path](#running)
  * [Initialization](#initialization)

<a name="overview"/>
### Overview

TODO: architecture overview.

<a name="ozone"/>
### Chromium Ozone

Ozone is a set of classes in Chromium for abstracting different window systems on Linux. It provides abstraction for the construction of accelerated surfaces underlying Aura UI framework, input devices assignment and event handling.

http://www.chromium.org/developers/design-documents/ozone

Before when using Aura on Linux, all the native windowing system code (X11) was spread throughout Chromium tree. Now the idea is that Ozone will abstract the native code and because it's a set of class factories, it will switch for whoever is the window system. The biggest advantage of this API is that it allows to implement the needed window system bits externally from the Chromium tree, which is great because it is where the loaded work situates.

Worth to mention also that when Aura is used, there's no need for graphics toolkits, such as GTK+, EFL etc.

<a name="running"/>
### Running path

<a name="initialization"/>
#### Initialization

TODO: single process and multi-process using IPC

### 