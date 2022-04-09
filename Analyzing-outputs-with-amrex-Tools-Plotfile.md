These are self-contained C++ programs that will output a 2D slice (axis-aligned), a 1D slice (axis-aligned), or compute a volume integral given an AMReX plotfile. For these tasks, it is almost always easier to use the Plotfile tools rather than, e.g., yt or VisIt.

* To compute a volume integral, use [`fvolumesum`](https://github.com/AMReX-Codes/amrex/blob/development/Tools/Plotfile/fvolumesum.cpp).
* To compute a 2D slice plot, use [`fsnapshot`](https://github.com/AMReX-Codes/amrex/blob/development/Tools/Plotfile/fsnapshot.cpp).
* To compute a 1D slice (output as ASCII), use [`fextract`](https://github.com/AMReX-Codes/amrex/blob/development/Tools/Plotfile/fextract.cpp).
