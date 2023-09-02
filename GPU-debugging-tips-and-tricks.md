### How to debug on GPUs

The best way to debug on GPUs is to... not debug on GPUs. That is, it is always easier to instead debug the problem on a CPU-only run. GPU debugging is very painful and itself quite buggy. This is unfortunately true for all GPU vendors.

* Try to shrink the problem to a size that can run on a single node, or (even better) a single MPI rank / CPU core.
* Build Quokka without GPU support but with `-DCMAKE_BUILD_TYPE=Debug` and re-run. If there are any array out-of-bounds errors, it will stop and report exactly which array is being accessed out-of-bounds and what the indices are.
* Build Quokka without GPU support but with `-DCMAKE_BUILD_TYPE=Release -DENABLE_ASAN=ON`. This turns on the AddressSanitizer, which checks for out-of-bounds array accesses and other memory bugs, but is slightly faster than the previous method.

