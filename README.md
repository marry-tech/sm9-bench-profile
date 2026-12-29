# SM9 Performance Profiling

Companion to [sm9-signature-java](https://github.com/marry-tech/sm9-signature-java) and [sm9-diff-fuzz](https://github.com/marry-tech/sm9-diff-fuzz).

**Question:** Where does `SM9.verify` time actually go, and why did throughput stop scaling past 4 threads?
**Method:** JDK Flight Recorder execution/allocation/GC sampling on the existing benchmarks, plus Amdahl's-law estimate.
**Evidence:** Single-thread verify 602 ms/op on a 2-vCPU VM; 53.1% of execution samples inside `SM9RatePairingMap.pairing`, 45.7% inside `BigInteger.mod`; 1,246 young GCs over 64 s with ~2% total pause; throughput 1/3/3/3 ops/s at 1/2/4/8 threads on 2 vCPUs.
**What this does not claim:** No hardware performance counters, no memory-bandwidth measurement, no async-profiler flame graph; numbers are from a 2-vCPU cloud VM and differ from the 4-core laptop data in `docs/PERFORMANCE_NOTES.md`.

See [docs/PROFILE_REPORT.md](docs/PROFILE_REPORT.md) and [docs/EXPERIMENT.md](docs/EXPERIMENT.md).

## License
MIT — see LICENSE.
