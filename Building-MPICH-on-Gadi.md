This is needed to fully overlap communication and computation, since OpenMPI does not have software progress threads needed to make asynchronous progress on shared memory transports (e.g., xpmem).

MPICH performance with `MPICH_ASYNC_PROGRESS=1` is usually 1-5% faster than OpenMPI (both built with UCX). If `MPICH_ASYNC_PROGRESS=0` (the default value), then performance with MPICH is about 10% slower than OpenMPI. **Remember to add `export MPICH_ASYNC_PROGRESS=1` to your PBS script!**

This has been tested with MPICH 4.0.2 (available [here](https://www.mpich.org/static/downloads/4.0.2/mpich-4.0.2.tar.gz)).

**Patch:**
Change `torque` to `pbs` on line [src/pm/hydra/configure.ac:256](https://github.com/pmodels/mpich/blob/dad7946b2df04f26f7edcb01e1da1bb01f4bfa2e/src/pm/hydra/configure.ac#L256).

**Run autoconf:**
`./autogen.sh`

**Configure:**
`FFLAGS=-fallow-argument-mismatch FCFLAGS=-fallow-argument-mismatch ./configure --with-device=ch4:ucx --with-ucx=/apps/ucx/1.12.0 --without-cuda --with-pbs=/opt/pbs/default --prefix=/g/data/jh2/bw0729/mpich_ucx`

**Build:**
`make -j8`

**Install:**
`make install`