# Performance issues with ARM64 barriers

This is a reproduction case for strange performance issues on Apple Silicon observed with OCaml-generated ARM64 code: https://github.com/ocaml/ocaml/issues/13262

To measure: `sh runtest.sh`

- `plain`: normal store `str`, no barrier
- `rel`: `dmb ishld` barrier, release store `stlr`
- `dmb`: `dmb ishld` barrier, plain store `str`
- `dmb2`: same, unrolled twice
- `dmb4`: same, unrolled 4 times
- `dmb5`: same, unrolled 5 times
- `stlr`: release store `stlr`, no barrier
- `stlur`: release store `stlur` (unscaled offset, FEAT_LRCPC2 / ARMv8.4), no barrier

The `stlr` and `stlur` variants use a release store on its own, without a
preceding `dmb ishld`. A store-release already enforces the load-before-store
ordering that the barrier provides, so a separate barrier is not needed; this is
the sequence emitted by the OCaml Apple Silicon fix and the Linux/arm64 port.
`stlur` is the same as `stlr` but its unscaled immediate offset removes the extra
address computation that `stlr` requires.

## Mac M1

`dmb ishld; str` (plain store) is much slower (like, 50 times slower) than `dmb ishld; stlr` (release store), except if we unroll the loop with the plain store 5 times.

```
Benchmark 1: ./testblit plain
  Time (mean ± σ):      66.3 ms ±   0.1 ms    [User: 65.2 ms, System: 0.7 ms]
  Range (min … max):    66.0 ms …  66.5 ms    43 runs
 
Benchmark 2: ./testblit rel
  Time (mean ± σ):      70.8 ms ±   0.1 ms    [User: 69.7 ms, System: 0.7 ms]
  Range (min … max):    70.6 ms …  71.1 ms    41 runs
 
Benchmark 3: ./testblit dmb
  Time (mean ± σ):      3.089 s ±  0.311 s    [User: 3.077 s, System: 0.011 s]
  Range (min … max):    2.738 s …  3.659 s    10 runs
 
Benchmark 4: ./testblit dmb2
  Time (mean ± σ):      3.269 s ±  0.546 s    [User: 3.257 s, System: 0.011 s]
  Range (min … max):    2.620 s …  4.171 s    10 runs
 
Benchmark 5: ./testblit dmb4
  Time (mean ± σ):      3.633 s ±  0.916 s    [User: 3.619 s, System: 0.014 s]
  Range (min … max):    2.782 s …  4.930 s    10 runs
 
Benchmark 6: ./testblit dmb5
  Time (mean ± σ):      69.7 ms ±   0.3 ms    [User: 68.4 ms, System: 0.8 ms]
  Range (min … max):    69.2 ms …  70.3 ms    41 runs
 
Summary
  ./testblit plain ran
    1.05 ± 0.00 times faster than ./testblit dmb5
    1.07 ± 0.00 times faster than ./testblit rel
   46.62 ± 4.69 times faster than ./testblit dmb
   49.34 ± 8.25 times faster than ./testblit dmb2
   54.84 ± 13.82 times faster than ./testblit dmb4
```

## Raspberry Pi 4

All versions involving barriers are slow: 4 to 12 times slower than the no-barrier code, but not 50 times slower either.  `str` is better than `stlr`.  A bit of unrolling helps.

```
Benchmark 1: ./testblit plain
  Time (mean ± σ):     282.4 ms ±   3.4 ms    [User: 278.0 ms, System: 3.8 ms]
  Range (min … max):   276.4 ms … 287.8 ms    10 runs
 
Benchmark 2: ./testblit rel
  Time (mean ± σ):      3.271 s ±  0.014 s    [User: 3.256 s, System: 0.008 s]
  Range (min … max):    3.254 s …  3.293 s    10 runs
 
Benchmark 3: ./testblit dmb
  Time (mean ± σ):      2.085 s ±  0.017 s    [User: 2.076 s, System: 0.006 s]
  Range (min … max):    2.060 s …  2.108 s    10 runs
 
Benchmark 4: ./testblit dmb2
  Time (mean ± σ):      1.211 s ±  0.039 s    [User: 1.204 s, System: 0.004 s]
  Range (min … max):    1.153 s …  1.245 s    10 runs
 
  Warning: Statistical outliers were detected. Consider re-running this benchmark on a quiet PC without any interferences from other programs. It might help to use the '--warmup' or '--prepare' options.
 
Benchmark 5: ./testblit dmb4
  Time (mean ± σ):      1.227 s ±  0.040 s    [User: 1.217 s, System: 0.007 s]
  Range (min … max):    1.175 s …  1.264 s    10 runs
 
Benchmark 6: ./testblit dmb5
  Time (mean ± σ):      1.280 s ±  0.027 s    [User: 1.274 s, System: 0.004 s]
  Range (min … max):    1.263 s …  1.357 s    10 runs
 
  Warning: Statistical outliers were detected. Consider re-running this benchmark on a quiet PC without any interferences from other programs. It might help to use the '--warmup' or '--prepare' options.
 
Summary
  './testblit plain' ran
    4.29 ± 0.15 times faster than './testblit dmb2'
    4.34 ± 0.15 times faster than './testblit dmb4'
    4.53 ± 0.11 times faster than './testblit dmb5'
    7.39 ± 0.11 times faster than './testblit dmb'
   11.58 ± 0.15 times faster than './testblit rel'
```

## Ampere eMAG

cfarm185 from gcc compile farm https://portal.cfarm.net/machines/list/

All versions involving barriers are slow: 10 to 13 times slower than the no-barrier code. `strl` is a bit worse.

```
Benchmark 1: ./testblit plain
  Time (mean ± σ):     113.5 ms ±   0.2 ms    [User: 112.3 ms, System: 1.1 ms]
  Range (min … max):   113.2 ms … 113.8 ms    25 runs
 
Benchmark 2: ./testblit rel
  Time (mean ± σ):      1.586 s ±  0.047 s    [User: 1.584 s, System: 0.002 s]
  Range (min … max):    1.541 s …  1.631 s    10 runs
 
Benchmark 3: ./testblit dmb
  Time (mean ± σ):      1.151 s ±  0.047 s    [User: 1.150 s, System: 0.001 s]
  Range (min … max):    1.106 s …  1.197 s    10 runs
 
Benchmark 4: ./testblit dmb2
  Time (mean ± σ):      1.151 s ±  0.047 s    [User: 1.149 s, System: 0.002 s]
  Range (min … max):    1.106 s …  1.197 s    10 runs
 
Benchmark 5: ./testblit dmb4
  Time (mean ± σ):      1.158 s ±  0.047 s    [User: 1.156 s, System: 0.002 s]
  Range (min … max):    1.114 s …  1.204 s    10 runs
 
Benchmark 6: ./testblit dmb5
  Time (mean ± σ):      1.159 s ±  0.047 s    [User: 1.155 s, System: 0.004 s]
  Range (min … max):    1.114 s …  1.204 s    10 runs
 
Summary
  ./testblit plain ran
   10.14 ± 0.42 times faster than ./testblit dmb
   10.14 ± 0.42 times faster than ./testblit dmb2
   10.21 ± 0.41 times faster than ./testblit dmb4
   10.21 ± 0.42 times faster than ./testblit dmb5
   13.97 ± 0.41 times faster than ./testblit rel
```

## Apple M3 Pro

`stlr` and `stlur` (release store, no barrier) run at the speed of the no-barrier
`plain` store, and about 50 times faster than `dmb ishld; str`. Adding the release
store on top of the barrier (`rel` = `dmb ishld; stlr`) is a bit slower than the
release store alone.

```
Benchmark 1: ./testblit plain
  Time (mean ± σ):      44.2 ms ±   7.5 ms    [User: 40.6 ms, System: 1.3 ms]
  Range (min … max):    39.6 ms …  71.5 ms    55 runs
 
Benchmark 2: ./testblit dmb
  Time (mean ± σ):      2.683 s ±  1.586 s    [User: 2.638 s, System: 0.024 s]
  Range (min … max):    0.328 s …  4.147 s    10 runs
 
Benchmark 3: ./testblit rel
  Time (mean ± σ):      56.4 ms ±   0.5 ms    [User: 53.8 ms, System: 0.8 ms]
  Range (min … max):    55.0 ms …  57.4 ms    46 runs
 
Benchmark 4: ./testblit stlr
  Time (mean ± σ):      42.4 ms ±   0.7 ms    [User: 39.8 ms, System: 0.8 ms]
  Range (min … max):    40.6 ms …  45.2 ms    60 runs
 
Benchmark 5: ./testblit stlur
  Time (mean ± σ):      41.8 ms ±   0.6 ms    [User: 39.2 ms, System: 0.7 ms]
  Range (min … max):    40.7 ms …  43.8 ms    60 runs
 
Benchmark 6: ./testblit dmb2
  Time (mean ± σ):      3.714 s ±  0.627 s    [User: 3.677 s, System: 0.030 s]
  Range (min … max):    2.190 s …  4.173 s    10 runs
 
Benchmark 7: ./testblit dmb4
  Time (mean ± σ):      3.766 s ±  0.427 s    [User: 3.736 s, System: 0.026 s]
  Range (min … max):    2.609 s …  4.009 s    10 runs
 
Benchmark 8: ./testblit dmb5
  Time (mean ± σ):      57.3 ms ±   1.1 ms    [User: 54.8 ms, System: 1.0 ms]
  Range (min … max):    55.6 ms …  60.5 ms    47 runs
 
Summary
  ./testblit stlur ran
    1.01 ± 0.02 times faster than ./testblit stlr
    1.06 ± 0.18 times faster than ./testblit plain
    1.35 ± 0.02 times faster than ./testblit rel
    1.37 ± 0.03 times faster than ./testblit dmb5
   64.20 ± 37.96 times faster than ./testblit dmb
   88.89 ± 15.06 times faster than ./testblit dmb2
   90.12 ± 10.29 times faster than ./testblit dmb4
```

## NVIDIA Vera

Run pinned to a single core with `taskset -c 11`. `stlr` (no barrier) is about 5
times faster than `dmb ishld; str`, and `stlur` about 8 times faster, close to
the no-barrier `plain` store. On this core, unrolling `dmb ishld; str` does not
help. As on the Raspberry Pi 4, `rel` (`dmb ishld; stlr`) is a little slower than
`dmb` (`dmb ishld; str`); dropping the redundant barrier (`stlr` / `stlur`) is
what recovers the speed.

```
Benchmark 1: taskset -c 11 ./testblit plain
  Time (mean ± σ):      31.7 ms ±   0.3 ms    [User: 30.7 ms, System: 0.6 ms]
  Range (min … max):    31.1 ms …  32.7 ms    93 runs
 
Benchmark 2: taskset -c 11 ./testblit dmb
  Time (mean ± σ):     301.6 ms ±   0.1 ms    [User: 299.8 ms, System: 0.7 ms]
  Range (min … max):   301.4 ms … 301.7 ms    10 runs
 
Benchmark 3: taskset -c 11 ./testblit rel
  Time (mean ± σ):     335.8 ms ±   0.4 ms    [User: 334.0 ms, System: 0.7 ms]
  Range (min … max):   335.3 ms … 336.2 ms    10 runs
 
Benchmark 4: taskset -c 11 ./testblit stlr
  Time (mean ± σ):      56.1 ms ±   0.5 ms    [User: 54.9 ms, System: 0.7 ms]
  Range (min … max):    55.5 ms …  57.8 ms    53 runs
 
Benchmark 5: taskset -c 11 ./testblit stlur
  Time (mean ± σ):      36.4 ms ±   3.6 ms    [User: 35.5 ms, System: 0.6 ms]
  Range (min … max):    32.8 ms …  44.8 ms    66 runs
 
Benchmark 6: taskset -c 11 ./testblit dmb2
  Time (mean ± σ):     301.5 ms ±   0.1 ms    [User: 299.8 ms, System: 0.6 ms]
  Range (min … max):   301.3 ms … 301.6 ms    10 runs
 
Benchmark 7: taskset -c 11 ./testblit dmb4
  Time (mean ± σ):     301.3 ms ±   0.2 ms    [User: 299.3 ms, System: 0.9 ms]
  Range (min … max):   300.9 ms … 301.6 ms    10 runs
 
Benchmark 8: taskset -c 11 ./testblit dmb5
  Time (mean ± σ):     301.3 ms ±   0.1 ms    [User: 299.8 ms, System: 0.5 ms]
  Range (min … max):   301.0 ms … 301.4 ms    10 runs
 
Summary
  taskset -c 11 ./testblit plain ran
    1.15 ± 0.11 times faster than taskset -c 11 ./testblit stlur
    1.77 ± 0.02 times faster than taskset -c 11 ./testblit stlr
    9.51 ± 0.10 times faster than taskset -c 11 ./testblit dmb5
    9.51 ± 0.10 times faster than taskset -c 11 ./testblit dmb4
    9.52 ± 0.10 times faster than taskset -c 11 ./testblit dmb2
    9.52 ± 0.10 times faster than taskset -c 11 ./testblit dmb
   10.60 ± 0.11 times faster than taskset -c 11 ./testblit rel
```

## Qualcomm Snapdragon X (Oryon)

Under WSL2, run pinned to a single core with `taskset -c 4`. `stlr` and `stlur`
(release store, no barrier) are about 3.8 times faster than `dmb ishld; str`, at
the speed of the no-barrier `plain` store. On this core `rel` (`dmb ishld; stlr`)
costs the same as `dmb` (`dmb ishld; str`) -- the release store on top of the
barrier is free -- and unrolling does not help.

```
Benchmark 1: taskset -c 4 ./testblit plain
  Time (mean ± σ):      71.3 ms ±   1.4 ms    [User: 70.3 ms, System: 1.1 ms]
  Range (min … max):    69.9 ms …  75.6 ms    39 runs
 
Benchmark 2: taskset -c 4 ./testblit dmb
  Time (mean ± σ):     252.6 ms ±   2.5 ms    [User: 251.4 ms, System: 1.4 ms]
  Range (min … max):   248.3 ms … 255.7 ms    11 runs
 
Benchmark 3: taskset -c 4 ./testblit rel
  Time (mean ± σ):     252.5 ms ±   2.4 ms    [User: 250.2 ms, System: 2.4 ms]
  Range (min … max):   248.9 ms … 255.4 ms    11 runs
 
Benchmark 4: taskset -c 4 ./testblit stlr
  Time (mean ± σ):      66.0 ms ±   1.5 ms    [User: 64.9 ms, System: 1.4 ms]
  Range (min … max):    64.4 ms …  70.3 ms    44 runs
 
Benchmark 5: taskset -c 4 ./testblit stlur
  Time (mean ± σ):      71.4 ms ±   1.4 ms    [User: 70.4 ms, System: 1.1 ms]
  Range (min … max):    69.9 ms …  76.6 ms    41 runs
 
Benchmark 6: taskset -c 4 ./testblit dmb2
  Time (mean ± σ):     251.3 ms ±   2.8 ms    [User: 249.5 ms, System: 1.9 ms]
  Range (min … max):   247.0 ms … 256.1 ms    11 runs
 
Benchmark 7: taskset -c 4 ./testblit dmb4
  Time (mean ± σ):     252.0 ms ±   2.4 ms    [User: 249.9 ms, System: 2.0 ms]
  Range (min … max):   248.9 ms … 256.5 ms    11 runs
 
Benchmark 8: taskset -c 4 ./testblit dmb5
  Time (mean ± σ):     253.4 ms ±   2.6 ms    [User: 252.3 ms, System: 1.4 ms]
  Range (min … max):   249.2 ms … 257.0 ms    11 runs
 
Summary
  taskset -c 4 ./testblit stlr ran
    1.08 ± 0.03 times faster than taskset -c 4 ./testblit plain
    1.08 ± 0.03 times faster than taskset -c 4 ./testblit stlur
    3.81 ± 0.10 times faster than taskset -c 4 ./testblit dmb2
    3.82 ± 0.09 times faster than taskset -c 4 ./testblit dmb4
    3.82 ± 0.09 times faster than taskset -c 4 ./testblit rel
    3.83 ± 0.10 times faster than taskset -c 4 ./testblit dmb
    3.84 ± 0.10 times faster than taskset -c 4 ./testblit dmb5
```

## ARM Cortex-A78AE (Jetson Orin Nano)

Run pinned to a single core with `taskset -c 2`. FEAT_LRCPC2 is present on this
core (`ilrcpc` in `/proc/cpuinfo`). `stlr` is about 3.8 times and `stlur` about
4.5 times faster than `dmb ishld; str`, with `stlur` close to the no-barrier
`plain` store. As on the other cores, `rel` (`dmb ishld; stlr`) is a touch slower
than `dmb` (`dmb ishld; str`), and unrolling does not help.

```
Benchmark 1: taskset -c 2 ./testblit plain
  Time (mean ± σ):      99.6 ms ±   1.6 ms    [User: 96.2 ms, System: 2.9 ms]
  Range (min … max):    93.7 ms … 103.1 ms    29 runs
 
Benchmark 2: taskset -c 2 ./testblit dmb
  Time (mean ± σ):     479.1 ms ±   0.8 ms    [User: 474.3 ms, System: 4.0 ms]
  Range (min … max):   478.0 ms … 480.2 ms    10 runs
 
Benchmark 3: taskset -c 2 ./testblit rel
  Time (mean ± σ):     483.7 ms ±   0.7 ms    [User: 479.4 ms, System: 3.4 ms]
  Range (min … max):   483.0 ms … 485.5 ms    10 runs
 
Benchmark 4: taskset -c 2 ./testblit stlr
  Time (mean ± σ):     127.3 ms ±   2.4 ms    [User: 124.7 ms, System: 2.3 ms]
  Range (min … max):   119.9 ms … 131.1 ms    23 runs
 
Benchmark 5: taskset -c 2 ./testblit stlur
  Time (mean ± σ):     105.9 ms ±   2.5 ms    [User: 103.0 ms, System: 2.4 ms]
  Range (min … max):    98.9 ms … 111.5 ms    30 runs
 
Benchmark 6: taskset -c 2 ./testblit dmb2
  Time (mean ± σ):     475.5 ms ±   0.6 ms    [User: 473.2 ms, System: 1.7 ms]
  Range (min … max):   474.4 ms … 476.2 ms    10 runs
 
Benchmark 7: taskset -c 2 ./testblit dmb4
  Time (mean ± σ):     474.1 ms ±   3.6 ms    [User: 470.9 ms, System: 3.0 ms]
  Range (min … max):   466.8 ms … 476.6 ms    10 runs
 
Benchmark 8: taskset -c 2 ./testblit dmb5
  Time (mean ± σ):     475.6 ms ±   0.4 ms    [User: 473.9 ms, System: 1.4 ms]
  Range (min … max):   474.9 ms … 476.1 ms    10 runs
 
Summary
  taskset -c 2 ./testblit plain ran
    1.06 ± 0.03 times faster than taskset -c 2 ./testblit stlur
    1.28 ± 0.03 times faster than taskset -c 2 ./testblit stlr
    4.76 ± 0.08 times faster than taskset -c 2 ./testblit dmb4
    4.77 ± 0.08 times faster than taskset -c 2 ./testblit dmb2
    4.77 ± 0.08 times faster than taskset -c 2 ./testblit dmb5
    4.81 ± 0.08 times faster than taskset -c 2 ./testblit dmb
    4.86 ± 0.08 times faster than taskset -c 2 ./testblit rel
```

## NVIDIA Grace (Neoverse-V2)

Run pinned to a single core with `taskset -c 11`. `stlr` is about 3.6 times and
`stlur` about 3.8 times faster than `dmb ishld; str`, close to the no-barrier
`plain` store. `rel` (`dmb ishld; stlr`) is again a little slower than `dmb`
(`dmb ishld; str`), and unrolling does not help.

```
Benchmark 1: taskset -c 11 ./testblit plain
  Time (mean ± σ):      62.7 ms ±   2.0 ms    [User: 41.5 ms, System: 0.8 ms]
  Range (min … max):    59.3 ms …  67.0 ms    48 runs
 
Benchmark 2: taskset -c 11 ./testblit dmb
  Time (mean ± σ):     267.1 ms ±   0.5 ms    [User: 245.7 ms, System: 0.8 ms]
  Range (min … max):   266.0 ms … 267.8 ms    11 runs
 
Benchmark 3: taskset -c 11 ./testblit rel
  Time (mean ± σ):     270.4 ms ±   1.0 ms    [User: 249.2 ms, System: 0.8 ms]
  Range (min … max):   269.5 ms … 273.0 ms    11 runs
 
Benchmark 4: taskset -c 11 ./testblit stlr
  Time (mean ± σ):      73.9 ms ±   0.5 ms    [User: 52.7 ms, System: 0.7 ms]
  Range (min … max):    73.1 ms …  75.8 ms    40 runs
 
Benchmark 5: taskset -c 11 ./testblit stlur
  Time (mean ± σ):      70.2 ms ±   0.6 ms    [User: 49.0 ms, System: 0.8 ms]
  Range (min … max):    69.0 ms …  72.5 ms    41 runs
 
Benchmark 6: taskset -c 11 ./testblit dmb2
  Time (mean ± σ):     265.9 ms ±   0.3 ms    [User: 244.7 ms, System: 0.8 ms]
  Range (min … max):   265.3 ms … 266.2 ms    11 runs
 
Benchmark 7: taskset -c 11 ./testblit dmb4
  Time (mean ± σ):     270.0 ms ±   7.3 ms    [User: 247.0 ms, System: 0.4 ms]
  Range (min … max):   266.6 ms … 291.6 ms    11 runs
 
Benchmark 8: taskset -c 11 ./testblit dmb5
  Time (mean ± σ):     271.7 ms ±  13.0 ms    [User: 246.7 ms, System: 0.5 ms]
  Range (min … max):   267.2 ms … 311.0 ms    11 runs
 
Summary
  taskset -c 11 ./testblit plain ran
    1.12 ± 0.04 times faster than taskset -c 11 ./testblit stlur
    1.18 ± 0.04 times faster than taskset -c 11 ./testblit stlr
    4.24 ± 0.14 times faster than taskset -c 11 ./testblit dmb2
    4.26 ± 0.14 times faster than taskset -c 11 ./testblit dmb
    4.31 ± 0.18 times faster than taskset -c 11 ./testblit dmb4
    4.31 ± 0.14 times faster than taskset -c 11 ./testblit rel
    4.33 ± 0.25 times faster than taskset -c 11 ./testblit dmb5
```

## ARM Cortex-A53 (Raspberry Pi 3)

Cortex-A53 is an ARMv8.0-A core: `stlr` (store-release) is available, but `stlur`
(FEAT_LRCPC2) is not and faults with SIGILL, so it is omitted here. On this core
`stlr` is *slower* than `dmb ishld; str` (about 1.4x), matching the behaviour
reported above on the Raspberry Pi 4 (Cortex-A72), and a little unrolling of
`dmb ishld; str` helps. Across all the machines here the split is not in-order
vs out-of-order (A72 is out-of-order and also loses); it tracks FEAT_LRCPC2: the
newer cores that implement it are much faster with the barrier-free release
store, while the older ARMv8.0 cores that lack it keep the plain store with a
barrier as the faster choice. Run pinned to a single core with `taskset -c 2`.

```
Benchmark 1: taskset -c 2 ./testblit plain
  Time (mean ± σ):     873.4 ms ±   1.9 ms    [User: 869.5 ms, System: 4.0 ms]
  Range (min … max):   870.6 ms … 876.1 ms    10 runs
 
Benchmark 2: taskset -c 2 ./testblit dmb
  Time (mean ± σ):      1.515 s ±  0.005 s    [User: 1.511 s, System: 0.004 s]
  Range (min … max):    1.509 s …  1.525 s    10 runs
 
Benchmark 3: taskset -c 2 ./testblit rel
  Time (mean ± σ):      2.235 s ±  0.007 s    [User: 2.229 s, System: 0.005 s]
  Range (min … max):    2.226 s …  2.245 s    10 runs
 
Benchmark 4: taskset -c 2 ./testblit stlr
  Time (mean ± σ):      2.149 s ±  0.004 s    [User: 2.142 s, System: 0.005 s]
  Range (min … max):    2.145 s …  2.156 s    10 runs
 
Benchmark 5: taskset -c 2 ./testblit dmb2
  Time (mean ± σ):      1.408 s ±  0.007 s    [User: 1.403 s, System: 0.005 s]
  Range (min … max):    1.394 s …  1.417 s    10 runs
 
Benchmark 6: taskset -c 2 ./testblit dmb4
  Time (mean ± σ):      1.355 s ±  0.005 s    [User: 1.350 s, System: 0.005 s]
  Range (min … max):    1.347 s …  1.365 s    10 runs
 
Benchmark 7: taskset -c 2 ./testblit dmb5
  Time (mean ± σ):      1.365 s ±  0.008 s    [User: 1.359 s, System: 0.006 s]
  Range (min … max):    1.351 s …  1.378 s    10 runs
 
Summary
  taskset -c 2 ./testblit plain ran
    1.55 ± 0.01 times faster than taskset -c 2 ./testblit dmb4
    1.56 ± 0.01 times faster than taskset -c 2 ./testblit dmb5
    1.61 ± 0.01 times faster than taskset -c 2 ./testblit dmb2
    1.73 ± 0.01 times faster than taskset -c 2 ./testblit dmb
    2.46 ± 0.01 times faster than taskset -c 2 ./testblit stlr
    2.56 ± 0.01 times faster than taskset -c 2 ./testblit rel
```

## AWS Graviton1 (Cortex-A72)

Same core as the Raspberry Pi 4 above, on a single-vCPU instance (pinned with
`taskset -c 0`). Cortex-A72 is ARMv8.0-A, so `stlur` (FEAT_LRCPC2) faults and is
omitted. `stlr` alone is slower than `dmb ishld; str` (about 1.6x), and `rel`
(`dmb ishld; stlr`) slower still -- this is the `stlr`-alone measurement that was
not in the Raspberry Pi 4 data above, and it agrees with it. Unrolling
`dmb ishld; str` helps.

```
Benchmark 1: taskset -c 0 ./testblit plain
  Time (mean ± σ):     165.3 ms ±   1.3 ms    [User: 161.5 ms, System: 3.6 ms]
  Range (min … max):   163.8 ms … 168.3 ms    18 runs
 
Benchmark 2: taskset -c 0 ./testblit dmb
  Time (mean ± σ):     850.1 ms ±  10.2 ms    [User: 845.9 ms, System: 3.3 ms]
  Range (min … max):   835.2 ms … 868.4 ms    10 runs
 
Benchmark 3: taskset -c 0 ./testblit rel
  Time (mean ± σ):      1.696 s ±  0.022 s    [User: 1.691 s, System: 0.003 s]
  Range (min … max):    1.646 s …  1.722 s    10 runs
 
Benchmark 4: taskset -c 0 ./testblit stlr
  Time (mean ± σ):      1.348 s ±  0.018 s    [User: 1.343 s, System: 0.004 s]
  Range (min … max):    1.322 s …  1.380 s    10 runs
 
Benchmark 5: taskset -c 0 ./testblit dmb2
  Time (mean ± σ):     696.4 ms ±   4.0 ms    [User: 692.1 ms, System: 3.7 ms]
  Range (min … max):   691.4 ms … 704.2 ms    10 runs
 
Benchmark 6: taskset -c 0 ./testblit dmb4
  Time (mean ± σ):     687.2 ms ±   3.0 ms    [User: 683.3 ms, System: 3.4 ms]
  Range (min … max):   682.2 ms … 690.8 ms    10 runs
 
Benchmark 7: taskset -c 0 ./testblit dmb5
  Time (mean ± σ):     711.7 ms ±   5.3 ms    [User: 707.4 ms, System: 3.8 ms]
  Range (min … max):   704.9 ms … 718.5 ms    10 runs
 
Summary
  taskset -c 0 ./testblit plain ran
    4.16 ± 0.04 times faster than taskset -c 0 ./testblit dmb4
    4.21 ± 0.04 times faster than taskset -c 0 ./testblit dmb2
    4.31 ± 0.05 times faster than taskset -c 0 ./testblit dmb5
    5.14 ± 0.07 times faster than taskset -c 0 ./testblit dmb
    8.15 ± 0.12 times faster than taskset -c 0 ./testblit stlr
   10.26 ± 0.16 times faster than taskset -c 0 ./testblit rel
```
