Ascent allows you to generate visualizations (as PNG images) of each plotfile while the simulation is running, without any extra effort.
Ascent is not installed on any clusters we use by default, so you have to compile it yourself.

## Compiling Ascent
1. Run `spack external find`.
2. Make sure there are entries listed for `hdf5`, `cuda`, and `openmpi` in your `~/.spack/packages.yaml` file. [Add `buildable: False`](https://spack.readthedocs.io/en/latest/build_settings.html#external-packages) to each entry.
3. Run `spack fetch --dependencies ascent+cuda+vtkh~fortran cuda_arch=70,80 ^conduit~parmetis~fortran`
3. On a dedicated compute node, run `spack install ascent+cuda+vtkh~fortran cuda_arch=70,80 ^conduit~parmetis~fortran`

## Compiling Quokka
1. Load Ascent: `spack load ascent`
2. Add `-DAMReX_ASCENT=ON -DAMReX_CONDUIT=ON` to your CMake options.

## Customizing the visualization
Add an [`ascent_actions.yaml` file](https://ascent.readthedocs.io/en/latest/Actions/Actions.html) to the simulation working directory. This file can even be edited while the simulation is running!