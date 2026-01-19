OpenSpace documentation is at https://docs.openspaceproject.com/

Some documentation for the Windows "single-precision" build is below. Currently this repository offers "minimal zip file" downloads for Windows x86_64 architecture (AMD64). 

Please note the points at https://github.com/hn-88/OpenSpace-single-precision/wiki/3.-Accuracy-loss-tests  .  

Please note all the issues at https://github.com/hn-88/OpenSpace-single-precision/issues

**Please note** - OpenSpace attempts to download many GB of data depending on the profile selected on launch. If you wish to download a large part of the data as a single zip file download, please download the [OpenSpace-0.21.3.zip](https://data.openspaceproject.com/release/0.21.3/OpenSpace-0.21.3.zip) zip file from the Windows download and copy the sync folder into the sync folder inside your single-precision install. You can also set the `OPENSPACE_SYNC` environment variable to point to the large `sync` directory (which would be the `user/sync` directory inside the downloaded unzipped directory).