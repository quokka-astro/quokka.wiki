These are self-contained C++ programs that will output a 2D slice (axis-aligned), a 1D slice (axis-aligned), or compute a volume integral given an AMReX plotfile. For these tasks, it is almost always easier to use the Plotfile tools rather than, e.g., yt or VisIt.

* To compute a volume integral, use [`fvolumesum`](https://github.com/AMReX-Codes/amrex/blob/development/Tools/Plotfile/fvolumesum.cpp).
* To compute a 2D slice plot (axis-aligned planes only), use [`fsnapshot`](https://github.com/AMReX-Codes/amrex/blob/development/Tools/Plotfile/fsnapshot.cpp).
* To compute a 1D slice (axis-aligned directions only, with output as ASCII), use [`fextract`](https://github.com/AMReX-Codes/amrex/blob/development/Tools/Plotfile/fextract.cpp).

Other tools:
* [`fboxinfo`](https://github.com/AMReX-Codes/amrex/blob/development/Tools/Plotfile/fboxinfo.cpp) prints out the indices of all the Boxes in a plotfile
* [`fcompare`](https://github.com/AMReX-Codes/amrex/blob/development/Tools/Plotfile/fcompare.cpp) calculates the absolute and relative errors between plotfiles in L-inf norm
* [`fextrema`](https://github.com/AMReX-Codes/amrex/blob/development/Tools/Plotfile/fextrema.cpp) calculates the minimum and maximum values of all variables in a plotfile
* [`fnan`](https://github.com/AMReX-Codes/amrex/blob/development/Tools/Plotfile/fextrema.cpp) determines whether there are any NaNs in a plotfile
* [`ftime`](https://github.com/AMReX-Codes/amrex/blob/development/Tools/Plotfile/ftime.cpp) prints the simulation time of each plotfile
* [`fvarnames`](https://github.com/AMReX-Codes/amrex/blob/development/Tools/Plotfile/fvarnames.cpp) prints the names of all the variables in a given plotfile