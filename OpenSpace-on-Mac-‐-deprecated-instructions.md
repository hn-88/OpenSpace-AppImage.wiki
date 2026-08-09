### _The instructions below are for the [earlier build](https://github.com/hn-88/OpenSpace-AppImage/releases/download/daily-MacOS-app-single-precision/OpenSpace-minimal-daily-mac.zip) which did not have dependencies bundled_.
_Please first install homebrew by seeing the instructions at https://brew.sh/_

_Then install the OpenSpace dependencies by going to the terminal and entering_
```
brew install glm glew boost freeimage mpv vulkan-headers vulkan-loader brotli qt@6
# We also need gdal 3.12.1, but the latest stable is > 3.13 so,
# a possible workaround - suggested by Gemini below.

If 3.12.1 was previously published as the primary gdal package
in Homebrew, the brew extract method is exactly what you should use.

Here is how brew extract works: it searches Homebrew’s Git commit history for
the exact point in time when gdal was at version 3.12.1. It then pulls that
historical configuration file and places it into your local tap as gdal@3.12.1.

How to do it:

Step 1: Force Homebrew to download the Git history Run this command. It might
take a minute or two because it has to download the history of all Homebrew
packages - more than 1 GB of data:

brew tap --force homebrew/core

Step 2: Verify the log works now Now that you have the history, try the log
command again just to be sure:

brew log --oneline gdal | grep "3.12.1"

(If it returns some commit hashes like 
brew log --oneline gdal | grep "3.12.1"
0f41b1b8e28 gdal: update 3.12.1_4 bottle.
e2326ef59af gdal: update 3.12.1_3 bottle.
f31c5f95ac2 gdal: update 3.12.1_2 bottle.
40dbc002033 gdal: update 3.12.1_1 bottle.
504549d9c6c gdal: update 3.12.1 bottle.
2d20d1f26fb gdal 3.12.1
you are good to go!)

Step 3: Create your tap and extract Now you can safely run the extraction
process:

brew tap-new $USER/local-tap
# this has to be done only once
brew extract --version=3.12.1 gdal $USER/local-tap
brew install gdal@3.12.1

Keep in mind: Extracted historical formulae do not have pre-compiled
    "bottles" (binaries) available for download anymore. Running brew install
    gdal@3.12.1 will compile GDAL from source on your machine, which will take a
    few minutes.

```


_Please download and unzip the  zip file. Run the OpenSpace.app which is located in the bin folder inside the OpenSpace folder, directly by double-clicking on it._

_You will then be asked to permit running this app from an unknown publisher - please see https://github.com/hn-88/OpenSpace-AppImage/wiki/How-to-run-unsigned-apps-on-Mac ._

_It is likely that immediately after allowing OpenSpace to run, double-clicking the app file may still not allow it to run. In that case, run it for the first time using the terminal. You can also run using the terminal if you wish to see diagnostic terminal messages. To run from the terminal, change the directory with cd into the bin directory, and then run `OpenSpace.app/Contents/MacOS/OpenSpace` from the terminal. For example,_
_```_
_cd Downloads_
_cd OpenSpace-minimal-daily-mac_
_cd bin_
_OpenSpace.app/Contents/MacOS/OpenSpace_
_``` _
_It is possible that building (compiling) the app on your own computer may be required to allow the "double-click to run" functionality. It may be also possible that you can create a script which can run OpenSpace for you on double-clicking the script._

An interactive script which allows you to build OpenSpace on your Mac is made available at https://github.com/hn-88/OpenSpace-AppImage/blob/main/MacOS-patches/download-patch-build-OpenSpace.sh (**This does not work any more in August 2026, since many of the references to external dependencies have been optimized away or rebased**.)
