##### Table of Contents  
* [For Distribution Packagers](#header1)  
  * [Ozone-Wayland release](#header11)
  * [FAQ](#header12)

<a name="header1"/>
# For Distribution Packagers

Ozone-Wayland project doesn't intend to constantly build releases of Chromium Wayland Browser. Instead, we believe it is easier for distributions maintain their own build of Chromium Wayland, based on their toolchain and package its build. Ozone-Wayland is committed though to make the life easier of all serious Linux distributions that want to create these packages.

<a name="header11"/>
## Ozone-Wayland release

Check [here](https://github.com/01org/ozone-wayland/wiki/Release-Process)

<a name="header12"/>
## FAQ

* Google releases a new Chromium stable release for Linux, let's say 32.0.1234.56. I, as a packager, download it and prepare to package it for my distro. What other steps do I need to add to my workflow to have Wayland support?

Check the right release from [here](https://github.com/01org/ozone-wayland/releases)(Ensure the version no is same). Follow instructions from our [HowTo Section](https://github.com/01org/ozone-wayland#howto) and build Chromium.
