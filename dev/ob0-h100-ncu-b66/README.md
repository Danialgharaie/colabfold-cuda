# OpenBind-0 on Hopper with stage instrumentation

These are two complete Nsight Compute captures with `--stages` enabled, each checked against its own CUPTI prediction. They cover the stage-instrumented path only. The normal graph path failed under the profiler in [both precisions](https://github.com/sokrypton/colabfold-agents/issues/106#issuecomment-8268438298). None of those incomplete counter samples appear here. No timing or accuracy result is implied.

## Workload

* Same binary, H100 SXM 80 GB, CUDA 13.2.86, sm_90a, driver 595.112.07, Nsight Compute 2026.1 build 37166530.
* [Batch 66](https://github.com/sokrypton/colabfold-cuda/tree/32f55d8e4c7808021ca31bc95428f4d3b1ec6efe), cpp `caf2f68b6205cf795cae884eb7ef9b3f41e72353`, built with `bash build.sh af3 --incremental`.
* Tiled 5CAJ-A from [the synthetic benchmark](https://github.com/sokrypton/colabfold-agents/blob/main/BENCHMARK.md). 1,000 tokens, first 1,024 alignment records, native draws of 1,024 MSA rows. One direct job per invocation.
* Dense `--model=openbind0 --approx=2 --recycles=10 --steps=200 --samples=5 --seeds=1 --stages`, with `--fp8` or `--no-fp8`. Each run finished 11 trunk passes and five samples without retries. Both NCU predictions ranked sample 4 first and matched all 19 files, including the rankings, against the corresponding separate `--profile-trace` control.
* The [sampler](https://github.com/sokrypton/colabfold-cuda/blob/32f55d8e4c7808021ca31bc95428f4d3b1ec6efe/af3/src/sampler.cuh#L1152-L1167) bypasses the conditional loop with `--stages`. Other dispatch can also change. All 19 files per precision differed from their normal graph controls.

## Coverage

|Precision|CUPTI launches|Distinct grid and block matches|Kernel with grid and block matches|NCU rows|Distinct NCU kernel, grid, block and dynamic shared memory|
|---|---:|---:|---:|---:|---:|
|8 bit|57,376|98/98|200/200|259|224|
|16 bit|54,147|93/93|165/165|221|189|

NCU sampled across the invocation, including initialization. Its filter was one sample per launch configuration. The CSVs retain every returned row, including 24 additional kernel and dimension combinations per precision outside the matched inventory. Some visible keys repeat. For one representative per visible configuration, keep the first ID for each kernel name, grid, block and dynamic shared memory size. Each row is a counter sample, not a frequency or a contribution to total time. Repeated calls were not profiled individually.

The cross-check used kernel names and all six grid and block dimensions. It normalized the two demanglers' spelling of booleans, negative integer template arguments, function parameters, const placement and the namespace prefixes on the atom FFN and GEMV kernels. No control key was missing. The CUPTI table lacks dynamic shared memory sizes, so the cross-check cannot independently certify that dimension.

## CSV format

```sh
ncu --clock-control none --cache-control none --graph-profiling node --replay-mode kernel \
    --filter-mode per-launch-config --kernel-name-base demangled --launch-count 1 \
    --set detailed --csv --page raw --log-file metrics.csv \
    ./cf-af3 --model=openbind0 --job=job.json --weights=weights --recycles=10 \
    --steps=200 --samples=5 --seeds=1 --fp8 --approx=2 --stages --out=fold.cif
```

Substitute `--no-fp8` for the second report. Each CSV has a header, units and all sample rows. There are four label columns plus 947 metric and launch columns. The ID is a zero-based row number. System and process metadata, device identifiers and addresses have been removed. Caches and clocks were uncontrolled, as requested by the flags above. Do not use profiled durations as ordinary timings.

```
9c81c122f753075925505d8ece6ae7660241fac494dcc3b453c22a7e0b6872e3  openbind0-8bit-stages.csv
8e363fa3d686010e143885e789e1ec2dc304c0a9667353ff22bd46677c5cb594  openbind0-16bit-stages.csv
```
