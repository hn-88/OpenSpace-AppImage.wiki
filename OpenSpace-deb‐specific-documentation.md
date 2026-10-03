****Please note****: ARM64 OpenSpace builds do not have the `molecule` module. Please see https://github.com/OpenSpace/OpenSpace/issues/3918

> [!NOTE]
> Builds from October 2026 onwards are based on vcpkg for dependencies and use the packaging file from the OpenSpace official repository. There are several changes from earlier builds. 
>
>(1) The binaries and other files are no longer installed in `/usr/lib/openspace` - the installation instead creates symlinks in the user's home directory to the actual file locations in `/opt/OpenSpace-<version>`
>
>(2) The daily builds are being built using docker images which have the vcpkg dependencies cached. For example, the 26.04 Ubuntu docker image is built using [this workflow](https://github.com/hn-88/OpenSpace-AppImage/blob/main/.github/workflows/Build%20and%20Push%20Docker%20Image%20Ubuntu%2026.04%20GCC%2015.yml). 

**The notes below are for older releases.**

There are separate OpenSpace 0.21.x .deb files for Ubuntu 22.04 LTS and distros based on that release, and for Ubuntu 24.04 LTS and distros based on that release. They are not interchangeable.

On installing this .deb file, you can run openspace by typing 'openspace' in a terminal window, or using the desktop integration.  `/usr/bin/openspace` contains a script which sets the user directory and other env variables, which you can change as desired. Please note all the issues at [the Deb issues filtered issues page](https://github.com/hn-88/OpenSpace-AppImage/issues?q=is%3Aissue%20state%3Aopen%20deb%20created%20with%20cpack).