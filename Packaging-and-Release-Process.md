##### Table of Contents  
* [For Distribution Packagers](#header1)  
  * [source-code releases](#header11)
  * [FAQ](#header12)
* [For Ozone-Wayland Developers](#header2)
  * [binary releases](#header21)
  * [rolling a new Chromium Browser release](#header22)

<a name="header1"/>
# For Distribution Packagers

Ozone-Wayland project doesn't intend to constantly build releases of Chromium Wayland Browser. Instead, we believe it is easier for distributions maintain their own build of Chromium Wayland, based on their toolchain and package its build. Ozone-Wayland is committed though to make the life easier of all serious Linux distributions that want to create these packages.

<a name="header11"/>
## source-code releases

* TODO: coming soon.

<a name="header12"/>
## FAQ

* Google releases a new Chromium stable release for Linux, let's say 32.0.1234.56. I, as a packager, download it and prepare to package it for my distro. What other steps do I need to add to my workflow to have Wayland support?

  TODO:

<a name="header2"/>
# For Ozone-Wayland Developers

<a name="header21"/>
## binary releases

Note that **this is not meant for the distribution itself** but only for developers hacking on it.

*  Release date 11.11.2013; Chromium version 32.0.1700.0; [release information](https://01.org/ozone-wayland/downloads/2013/chromium-browser-wayland-preview-developers-only)

  Chromium Browser Wayland for Ubuntu 12.04 x86_64, [binary tarball](https://01.org/sites/default/files/downloads/chromium-wayland_ubuntu-12.04-x86-64_32.0.1700.0.tar.gz)

  Chromium Browser Wayland for Fedora 19 x86_64, [binary tarball](https://01.org/sites/default/files/downloads/chromium-wayland_fedora-19-x86_64-32.0.1700.0.tar.gz)

<a name="header22"/>
## rolling a new Chromium Browser release

One need to follow these steps for rolling a new release:

1. test for regression
  TODO: unittests, etc

2. release the binaries

  Ideally release them for a few Linux distributions. There's [a simple hack](https://github.com/01org/ozone-wayland/blob/master/tools/export-chromium-browser-binary.txt) for doing these binary releases, where it shows how to create a tarball from the build directory that excludes a few files.

3. create source code tarball

  From now on, every binary release will come together with a source code tarball of Chromium + Ozone-Wayland, so **distro packagers can use that** for enhancing the releases with their own needs.

4. tag Ozone-Wayland
  Tag ozone-wayland repository using:

    `$ git tag -a v33.0.1713.0 -m 'Chromium Wayland Browser version 33.0.1713.0'`

  where 'v33.0.1713.0' is actually the output of the command `./chrome --version`