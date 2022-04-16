## Running on Gadi (NCI Australia)

Use the `openmpi/4.1.3` module.

The provided HDF5 modules do not work. However, you can build it yourself:
1. Download [HDF5 v1.13.0 sources](https://portal.hdfgroup.org/display/support/HDF5+1.13.0#files) and extract
3. Build with `./configure --prefix=$HOME/hdf5 --enable-parallel --enable-parallel-tools`
4. Run `make -j` and `make install`
5. Add `$HOME/hdf5/bin` to `PATH` and add `$HOME/hdf5/lib` to `LD_LIBRARY_PATH`

### Using VisIt

You can use VisIt in client/server mode with the following server-side [patch for the launcher script](https://gist.github.com/BenWibking/15645ff90819f2808fdb7a04b50b4a1e).

A host file is provided [here](https://gist.github.com/BenWibking/5fa4d6d419dd0adf5da0435e5057b335). You must change the username, project code, and server-side VisIt path.