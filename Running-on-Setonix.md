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