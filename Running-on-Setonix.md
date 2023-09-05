The recommended build procedure on Setonix is:

```
source scripts/setonix.profile
mkdir build; cd build
cmake -C ../cmake/setonix.profile ..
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