Ascent allows you to generate visualizations (as PNG images) of each plotfile while the simulation is running, without any extra effort.
Ascent is not installed on any clusters we use by default, so you have to compile it yourself.

**On Setonix, Ascent is already built.** Just set `export Ascent_DIR=/software/projects/pawsey0807/bwibking/ascent_06082023/install/ascent-develop/lib/cmake/ascent/`.

## Compiling Ascent
1. Run `spack external find`.
2. Make sure there are entries listed for `hdf5`, `cuda`, and `openmpi` in your `~/.spack/packages.yaml` file. [Add `buildable: False`](https://spack.readthedocs.io/en/latest/build_settings.html#external-packages) to each entry.
3. Run `spack fetch --dependencies ascent@develop+cuda+vtkh~fortran~shared cuda_arch=70 ^conduit~parmetis~fortran`
3. On a dedicated compute node, run `spack install ascent@develop+cuda+vtkh~fortran~shared cuda_arch=70 ^conduit~parmetis~fortran`

(For A100 GPUs, change the above lines to `cuda_arch=80`. Currently, it's not possible to [build for both GPU models](https://github.com/Alpine-DAV/ascent/issues/950#issuecomment-1153243232) at the same time.)

## Compiling Quokka
1. Load Ascent: `spack load ascent`
2. Add `-DAMReX_ASCENT=ON -DAMReX_CONDUIT=ON` to your CMake options.
3. Compile your problem, e.g.: `ninja -j4 test_hydro3d_blast`

## Customizing the visualization
Add an [`ascent_actions.yaml` file](https://ascent.readthedocs.io/en/latest/Actions/Actions.html) to the simulation working directory. This file can even be edited while the simulation is running!

## Caveats
There is currently a bug when visualizing AMR simulations (https://github.com/Alpine-DAV/ascent/issues/955).