OpenSpace documentation is at https://docs.openspaceproject.com/

Running Windows and Linux builds of OpenSpace on Virtual Machines on MacOS - [some documentation is below](#running-openspace-on-vms-in-macos).

Some Mac-specific documentation is below. Currently this repository offers "minimal zip file" downloads for Mac. Please note that OpenSpace and its dependencies will use quite a few GB of space. Just a bare minimum install may take up to 5 or 10 GB of space on your Macintosh HD main disk, and an additional 7 to 10 GB in the volume where you unzip the OpenSpace app if you use the default profile.

Please first install homebrew by seeing the instructions at https://brew.sh/

Then install the OpenSpace dependencies by going to the terminal and entering
```
brew install glm glew boost freeimage mpv vulkan-headers vulkan-loader brotli gdal@3.12.1 qt@6
```


Please download and unzip the  zip file. Run the OpenSpace.app which is located in the bin folder inside the OpenSpace folder, directly by double-clicking on it. 

You will then be asked to permit running this app from an unknown publisher - please see https://github.com/hn-88/OpenSpace-AppImage/wiki/How-to-run-unsigned-apps-on-Mac .

It is likely that immediately after allowing OpenSpace to run, double-clicking the app file may still not allow it to run. In that case, run it for the first time using the terminal. You can also run using the terminal if you wish to see diagnostic terminal messages. To run from the terminal, change the directory with cd into the bin directory, and then run `OpenSpace.app/Contents/MacOS/OpenSpace` from the terminal. For example,
```
cd Downloads
cd OpenSpace-minimal-daily-mac
cd bin
OpenSpace.app/Contents/MacOS/OpenSpace
``` 
It is possible that building (compiling) the app on your own computer may be required to allow the "double-click to run" functionality. It may be also possible that you can create a script which can run OpenSpace for you on double-clicking the script.

An interactive script which allows you to build OpenSpace on your Mac is made available at https://github.com/hn-88/OpenSpace-AppImage/blob/main/MacOS-patches/download-patch-build-OpenSpace.sh

Please note the points at https://github.com/hn-88/OpenSpace-single-precision/wiki/3.-Accuracy-loss-tests  .  

Please note all the issues at https://github.com/hn-88/OpenSpace-AppImage/issues?q=is%3Aissue%20state%3Aopen%20Mac

**Please note** - OpenSpace attempts to download many GB of data depending on the profile selected on launch. If you wish to download a large part of the data as a single zip file download, please download the [OpenSpace-0.21.3.zip](https://data.openspaceproject.com/release/0.21.3/OpenSpace-0.21.3.zip) zip file from the Windows download and copy the sync folder into the sync folder inside your MacOS OpenSpace install. You can also set the `OPENSPACE_SYNC` environment variable to point to the large `sync` directory (which would be the `user/sync` directory inside the downloaded unzipped directory). But OpenSpace will not read the environment variable set in the terminal if it is launched by double-clicking, so you need to launch from the terminal, like
```
export OPENSPACE_SYNC=/Users/user/Downloads/OpenSpace-0.21.3/sync
cd OpenSpace-minimal-mac
cd bin
./OpenSpace.app/Contents/MacOS/OpenSpace
```

## Running OpenSpace on VMs in MacOS

| Virtualizing software | Operating System | OpenSpace version tested | Frames per second | Brief howto and notes |
|-----------------------|------------------|--------------------------|-------------------|-----------------------|
| VMware Fusion 26H1 | Windows 11 ARM | 0.21.4 official Windows x64 build | 🟢Default scene view 25 fps / 15 fps min | Install VMware Tools and enable 3D acceleration. Atmosphere renders OK. |
| VMware Fusion 26H1 | Windows 11 ARM | 0.22.0 official Windows x64 build | 🔴Crashes due to memory allocation error unrelated to OpenGL. | Install VMware Tools and enable 3D acceleration. |
| VMware Fusion 26H1 | Ubuntu 24.04 ARM | 0.22.0+ ARM Deb | 🟢Default scene view 25 fps / 15 fps min | Install open-vm-tools and enable 3D acceleration. |
| UTM 4.7 | Ubuntu 24.04 ARM | 0.21.4+ ARM Deb | 🔴Any asset with a globe crashes | Use VirtIO GPU with VirGL. |
| UTM 4.7 | Ubuntu 24.04 ARM | 0.22.0+ ARM Deb |🟡12 fps / 3 fps min | Disable 3D acceleration and use Mesa software rendering with `MESA_GL_VERSION_OVERRIDE=4.6 MESA_GLSL_VERSION_OVERRIDE=460 openspace`. Atmosphere renders OK, but Molecule module is not available. |
| VMware Fusion 26H1 | Windows 11 ARM | 🟡0.21.3+ "single precision" x64 build | 🟢Default scene view 50 fps / 15 fps min | Install VMware Tools and enable 3D acceleration. 🔴Atmosphere does not render correctly. |
| No virtualization | MacOS 26 | 🟡0.21.3+ "single precision" MacOS ARM build | 🟢Default scene view 50 fps / 15 fps min | Install homebrew and required packages, need to run the executable from the Terminal. 🔴Atmosphere does not render correctly. |


