The recommended build procedure on Setonix is:

```
source scripts/setonix-rocm5.4.3.profile
mkdir build; cd build
cmake -C ../cmake/setonix.profile ..
make -j16
```

Then a single-node test job can be run with:

```
cd ..
sbatch scripts/setonix-1node.submit
```

### [OBSOLETE] Workaround for interconnect issues
*Note: This should no longer be necessary.*

In some cases, we are *still* (August 2023) seeing intermittent issues with the Slingshot network. Hopefully these will be fixed with the next Slingshot software upgrade, but for now, it is recommended to add
```
export FI_CXI_RX_MATCH_MODE=software
```
in all job scripts.