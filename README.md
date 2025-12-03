# CompileIOBench

CompileIOBench is a filesystem I/O benchmark tool that simulates a Linux kernel compilation workload. It is designed to age the filesystem and measure performance under realistic access patterns including file creation, compilation, patching, and deletion.

**Note:** This tool is a Python 3 port of the original **[CompileBench](https://web.archive.org/web/20160811193656/https://oss.oracle.com/~mason/compilebench/)** written by Chris Mason (Btrfs author). The original tool is no longer maintained. This fork modernizes the codebase for Python 3, fixes some bugs and maybe introduce new features.

## Usage examples

```
# Run a standard benchmark on /path/to/bench_working_dir
./compileiobench -D /path/to/bench_working_dir
# Simulate make -j workload with 10 initial directories (shorter run)
./compileiobench -D /path/to/bench_working_dir -i 10 --makej
# Simulate make -j workload with blktrace I/O tracing enabled on device /dev/xxx
./copmileiobench -D some_working_dir -i 10 --makej -d /dev/xxx -t trace_file
# Check help for more
./compileiobench --help
```

## Overview

Compileiobench tries to age a filesystem by simulating some of the disk IO common in creating, compiling, patching, stating and reading kernel trees. It indirectly measures how well filesystems can maintain directory locality as the disk fills up and directories age. Thanks to Matt Mackall for the idea of simulating kernel compiles to achieve this.

In `--makej` mode, it does a shorter run that simulates the files created by running `make -j` in a kernel tree, and then reading and deleting the kernel trees. This results in the object files being spread out all over the kernel directories, and it tests the filesystem's ability to maintain metadata and data locality while writing to a large number of directories at once.

compileiobench can start seekwatcher at the start of each phase. Running `compileiobench -d /dev/xxx -t trace_file` will start `seekwatcher` and `blkparse` automatically at the start of each phase.

compileiobench includes dataset files that record the names and sizes of files in a kernel tree in 4 different states:

- clean, unpatched (v2.6.20 after untar)
- compiled, unpatched (v2.6.20 after compile)
- clean, patched (v2.6.21)
- compiled, patched (v2.6.21 after compile)


compileiobench starts by putting these lists of file names into an order native to the filesystem it is working on. The files are created in sorted order based on the filename, and then readdir is used to find the order the filesystem uses for storing the names. After this initial phase, the filesystem native order is used for creates, patches and compile. Deleting, reading and stating the trees are done in readdir order.

Next, a number of trees in the clean/unpatched state are created. This is controlled by -i, and defaults to 30. Then compileiobench randomly selects from a list of operations similar to:

- compile
- patch
- make clean
- rm -rf kernel tree
- create a new kernel tree
- read an entire kernel tree
- stat each file in a kernel tree


Average throughput for each operation is recorded and printed when the run is over. The number of random operations is controlled by `-r`. The same random seed is used for each run, so repeated runs with identical command line options will do the same operations in the same order each time.
By default, once all of the trees are created a call to sync is included in the timings for each random operation, and `/proc/sys/vm/drop_caches` is used to drop all filesystem cache. This can be turned of with `--no-sync --no-drop-caches`, but the results will be less reliable because the cache can artificially slow down (due to writeback in progress) or speed up operations based on what came before them. compileiobench is trying to measure the decisions made by the allocator, so it is best to remove caching from the equation.

Sample output: (trimmed a little)

```
run complete:
==========================================================================
initial create total runs 30 avg 850.99 MB/s (user 0.05s sys 0.19s)
create total runs 19 avg 690.77 MB/s (user 0.05s sys 0.19s)
patch total runs 11 avg 520.06 MB/s (user 0.03s sys 0.13s)
compile total runs 11 avg 1827.15 MB/s (user 0.01s sys 0.17s)
clean total runs 7 avg 6432.37 MB/s (user 0.00s sys 0.03s)
read tree total runs 12 avg 197.50 MB/s (user 0.06s sys 0.20s)
read compiled tree total runs 6 avg 529.31 MB/s (user 0.06s sys 0.40s)
delete tree total runs 12 avg 0.33 seconds (user 0.01s sys 0.18s)
delete compiled tree total runs 4 avg 0.38 seconds (user 0.01s sys 0.22s)
stat tree total runs 17 avg 0.17 seconds (user 0.01s sys 0.05s)
stat compiled tree total runs 1 avg 0.20 seconds (user 0.00s sys 0.08s)
```

## References

- [Phoronix Test Suite CompileBench Profile](https://openbenchmarking.org/test/pts/compilebench)
- Original Compilebench: [https://oss.oracle.com/~mason/compilebench/](https://web.archive.org/web/20160811193656/https://oss.oracle.com/~mason/compilebench/)
