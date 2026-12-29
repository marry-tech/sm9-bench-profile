# Experiment setup

- Machine: Linux VM, 2 vCPU, 4 GB RAM
- JDK: OpenJDK 17.0.2, JFR `settings=profile`
- Libraries: JPBC 2.0.0, Bouncy Castle 1.70

## Commands

```bash
java -XX:StartFlightRecording=filename=single.jfr,settings=profile \
     -cp lib/jpbc-api-2.0.0.jar:lib/jpbc-plaf-2.0.0.jar:bcprov-jdk15on-1.70.jar:target/classes \
     com.sm9.batch.Sm9Benchmark

java -XX:StartFlightRecording=filename=par.jfr,settings=profile \
     -cp ... com.sm9.batch.Sm9ParallelBenchmark

jfr print --stack-depth 64 --events jdk.ExecutionSample single.jfr > single_samples.txt
jfr print --events jdk.ObjectAllocationSample par.jfr > par_alloc.txt
