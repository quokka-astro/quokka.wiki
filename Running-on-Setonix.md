The recommended build procedure on Setonix is:

```
source scripts/setonix.profile
mkdir build; cd build
export Ascent_DIR=/software/projects/pawsey0807/bwibking/ascent_06082023/install/ascent-develop/lib/cmake/ascent/
cmake .. -C ../cmake/setonix.cmake -DAMReX_CONDUIT=ON -DAMReX_ASCENT=ON
make -j16
```

Then a single-node test job can be run with:

```
cd ..
sbatch scripts/setonix-1node.submit
```

### Workaround for interconnect issues

If interconnect issues are observed, it is recommended to add
```
export FI_CXI_RX_MATCH_MODE=software
```
to your job scripts.

### Customizing the Ascent visualization
Add an [`ascent_actions.yaml` file](https://ascent.readthedocs.io/en/latest/Actions/Actions.html) to the simulation working directory. This file can even be edited while the simulation is running!