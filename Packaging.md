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

* Chromium project releases a new Chromium stable release for Linux, let's say 32.0.1234.56. I, as a packager, download it and prepare to package it for my distro. What other steps do I need to add to my workflow to have Wayland support?

Required steps:

1. Unzip chromium package. Lets assume the directory is ~/chromium-release.
2. Download right Ozone-Wayland release from [here](https://github.com/01org/ozone-wayland/releases)(Ensure the version no is same). 
3. Unzip Ozone-Wayland and copy files to chromium-release/src. 
4. cd ~/chromium-release and run ./src/ozone/patches/patch-chromium.sh
5. export GYP_DEFINES='use_ash=0 use_aura=1 chromeos=0 use_ozone=1'
6. cd src
7. ./build/gyp_chromium
8. ninja -C out/Release -j16 chrome
