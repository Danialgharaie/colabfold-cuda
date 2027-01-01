# OpenBind-0 in Nsight Compute's default text format

* [FP8 details](openbind0-8bit-stages.txt)
* [16-bit details](openbind0-16bit-stages.txt)
* [Separate detailed CSVs and workload description](../README.md)

These are two fresh captures of the same full staged predictions on Batch 66 `32f55d8e4c`, cpp `caf2f68b62`, H100 SXM, CUDA 13.2.86 and Nsight Compute 2026.1. Each used the default basic set, details page, kernel naming, replay, cache and clock settings. The only profiler arguments select one sample per launch configuration, as requested, and direct the text to a file. Each sample retains all four sections and Nsight's guidance. Session headers, process details, context, stream, device and partition identifiers, progress output and trailing whitespace were removed.

## Reproduction

Use the same 1,000-token tiled 5CAJ-A synthetic input, the first 1,024 alignment records and native MSA draws. Substitute `--no-fp8` for the second run.

```sh
ncu --filter-mode per-launch-config --launch-count 1 --log-file details.txt \
    ./cf-af3 --model=openbind0 --job=job.json --weights=weights --recycles=10 \
    --steps=200 --samples=5 --seeds=1 --fp8 --approx=2 --stages --out=fold.cif
```

Both predictions completed 11 trunk passes, five samples and zero retries. Sample 4 ranked first for each. Each matched all 19 file hashes, including the rankings, against its own staged CUPTI control. All 19 files per precision differ from the corresponding normal graph control. The stage path changes dispatch. Use these files for counter analysis only.

## Coverage

|Precision|NCU samples|Sections|CUPTI grid and block shapes matched|CUPTI kernel plus shape keys matched|CUPTI launches with matched keys|
|---|---:|---:|---:|---:|---:|
|FP8|209|836|98/98|185/200|44,756/57,376|
|16-bit|182|728|93/93|158/165|47,349/54,147|

The default function-name filter groups some template variants. In each capture 24 visible keys fell outside the corresponding control inventory. All shapes are represented, but the text captures cover fewer distinct kernel variants than the [demangled detailed CSVs](../README.md). The same name normalization was used in both cross-checks. CUPTI lacks the dynamic shared memory field needed to independently check that part of the launch configuration. These are sampled counters. Neither wall time under the profiler nor the optimization estimates printed by Nsight establish a speedup.

## SHA-256

```
671b2ac4df3f5b5cbf710438c0aaeb96149dd79868bc5c42da942b949b2ec6f0  openbind0-8bit-stages.txt
6ae0a5851384ac0bc1417d909f6dda1cf7e52c39703ceb2b10a8784744b4f8f6  openbind0-16bit-stages.txt
```
