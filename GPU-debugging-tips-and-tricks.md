### How to debug on GPUs

The best way to debug on GPUs is to... not debug on GPUs. That is, it is always easier to instead debug the problem on a CPU-only run. GPU debugging is very painful and itself quite buggy. This is unfortunately true for all GPU vendors.

* Try to shrink the problem to a size that can run on a single node, or (even better) a single MPI rank / CPU core, but where it still exhibits the error that you are trying to debug.
* Build Quokka without GPU support but with `-DCMAKE_BUILD_TYPE=Debug` and re-run. If there are any array out-of-bounds errors, it will stop and report exactly which array is being accessed out-of-bounds and what the indices are. The only downside is that Quokka will run very slowly in this mode.
  * For more details, see: https://amrex-codes.github.io/amrex/docs_html/Debugging.html
* Build Quokka without GPU support but with `-DCMAKE_BUILD_TYPE=Release -DENABLE_ASAN=ON`. This turns on the AddressSanitizer, which checks for out-of-bounds array accesses and other memory bugs. This is faster than the previous method, but it produces less informative error messages (e.g., no array indices).
  * This method may produce a lot of messages about memory leaks, [which are not *necessarily* bugs](https://stackoverflow.com/a/654766), and should not cause GPU crashes. These messages [can be disabled](https://stackoverflow.com/questions/51060801/how-to-suppress-leaksanitizer-report-when-running-under-fsanitize-address) if you are looking for, e.g., out-of-bounds array accesses, which is a class of bug that can cause a GPU crash.
  * The CI tests run with AddressSanitizer and set various environment variables that change its behavior. You may want to set these environment variables when you run it: `ASAN_OPTIONS=abort_on_error=1:fast_unwind_on_malloc=1:detect_leaks=0 UBSAN_OPTIONS=print_stacktrace=0`
  * For more information, see: https://www.osc.edu/resources/getting_started/howto/howto_use_address_sanitizer

### How to actually debug on GPUs

As an _absolute last resort_ if it is impossible to reproduce the error you are seeing on a CPU-only run, then the best option is to:
* downsize the simulation to fit on a single GPU
* start the simulation on an NVIDIA GPU from within CUDA-GDB (see the documentation here: https://docs.nvidia.com/cuda/cuda-gdb/index.html)
* hope CUDA-GDB does not itself crash
* hope CUDA-GDB produces a useful error message that you can analyze

NVIDIA also provides the `compute-sanitizer` tool that is essentially the equivalent of AddressSanitizer for NVIDIA GPUs: https://docs.nvidia.com/compute-sanitizer/ComputeSanitizer/index.html. Unfortunately, it does not work as reliably as AddressSanitizer, and may itself crash while attempting to debug a GPU program.

For more details, see: https://amrex-codes.github.io/amrex/docs_html/Debugging.html#basic-gpu-debugging