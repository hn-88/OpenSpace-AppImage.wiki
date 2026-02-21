OpenSpace documentation is at https://docs.openspaceproject.com/

Some AppImage-specific documentation is below.

> **_NOTE:_** Additionally, if using "single-precision" builds which have broader compatibility, 
>
> please note the points at https://github.com/hn-88/OpenSpace-single-precision/wiki/3.-Accuracy-loss-tests 
>
> and all the issues at https://github.com/hn-88/OpenSpace-single-precision/issues 

**Please note** - OpenSpace attempts to download many GB of data depending on the profile selected on launch. If you wish to download a large part of the data as a single zip file download, please download the [OpenSpace-0.21.0.zip](https://data.openspaceproject.com/release/0.21.0/OpenSpace-0.21.0.zip) zip file from the Windows download and set the `OPENSPACE_SYNC` variable to point to the large `sync` directory (which would be the `user/sync` directory inside the downloaded unzipped directory). 

Please set the environment variables `QT_PLUGIN_PATH`, `OPENSPACE_USER` and `OPENSPACE_GLOBEBROWSING` as mentioned at https://github.com/hn-88/OpenSpace-AppImage/releases/tag/0.20.1-1

Additionally, `__NV_PRIME_RENDER_OFFLOAD`, `__GLX_VENDOR_LIBRARY_NAME`, `__VK_LAYER_NV_optimus` may need to be set if you have NVidia cards which are not being detected by the AppImage.

Example usage is:
```
export QT_PLUGIN_PATH=lib/x86_64-linux-gnu/qt6/plugins/
export OPENSPACE_USER="/home/myusername/Downloads/OpenSpace/user"  <-- change this path to some directory where you have write access
export OPENSPACE_GLOBEBROWSING=/home/myusername/Downloads/OpenSpaceData <-- change this path to some directory where you have write access
./OpenSpace-0.21.2*-x86_64.AppImage
```

Alternately, you can run the [runopenspace.sh shell script](https://github.com/hn-88/OpenSpace-AppImage/blob/main/runopenspace0.21.2.sh) in the same directory as the AppImage, which by default will set the `OpenSpace/user` directory under the current directory. Please remember to make the script as well as the AppImage executable before use:
```
chmod +x OpenSpace*AppImage
chmod +x runopenspace.sh
```

Please note the known issues and workarounds at https://github.com/hn-88/OpenSpace-AppImage/issues and please report any new issues there.
