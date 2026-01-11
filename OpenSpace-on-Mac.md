OpenSpace documentation is at https://docs.openspaceproject.com/

Some Mac-specific documentation is below. Currently this repository offers "minimal zip file" downloads for Mac. 

Please download and unzip the  zip file. Run the OpenSpace.app which is located in the bin folder inside the OpenSpace folder, directly by double-clicking on it. 

You may be asked to permit running this app from an unknown publisher - please see https://github.com/hn-88/OpenSpace-AppImage/wiki/How-to-run-unsigned-apps-on-Mac .

It is likely that immediately after allowing OpenSpace to run, double-clicking the app file may still not allow it to run. In that case, run it for the first time using the terminal. You can also run using the terminal if you wish to see diagnostic terminal messages. To run from the terminal, change the directory with cd into the bin directory, and then run `OpenSpace.app/Contents/MacOS/OpenSpace` from the terminal. For example,
```
cd Downloads
cd OpenSpace-minimal-daily-mac
cd bin
OpenSpace.app/Contents/MacOS/OpenSpace
``` 

But please note the points at https://github.com/hn-88/OpenSpace-single-precision/wiki/3.-Accuracy-loss-tests  .  

Please note all the issues at https://github.com/hn-88/OpenSpace-AppImage/issues?q=is%3Aissue%20state%3Aopen%20Mac%20build

**Please note** - OpenSpace attempts to download many GB of data depending on the profile selected on launch. If you wish to download a large part of the data as a single zip file download, please download the [OpenSpace-0.21.3.zip](https://data.openspaceproject.com/release/0.21.3/OpenSpace-0.21.3.zip) zip file from the Windows download and copy the sync folder into the sync folder inside your MacOS OpenSpace install. You can also set the `OPENSPACE_SYNC` environment variable to point to the large `sync` directory (which would be the `user/sync` directory inside the downloaded unzipped directory). But OpenSpace will not read the environment variable set in the terminal if it is launched by double-clicking, so you need to launch from the terminal, like
```
export OPENSPACE_SYNC=/Users/user/Downloads/OpenSpace-0.21.3/sync
cd OpenSpace-minimal-mac
cd bin
./OpenSpace.app/Contents/MacOS/OpenSpace
```

