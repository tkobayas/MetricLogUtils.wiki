This benchmark is to check if/how PerfLogUtils introduce performance downgrade. Rules use lots of join.

https://github.com/tkobayas/PerfLogUtils/tree/master/benchmark/kie-benchmarks/drools-benchmarks

## 7.40.0-SNAPSHOT vs 7.40.0-SNAPSHOT-perf (after merging PerfLogUtils PR)
If you don't enable PerfLogUtils (default), you wouldn't see performance difference. In other words, PerfLogUtils commit shouldn't introduce performance downgrade.

result

## disabled vs enabled
If you enable PerfLogUtils, there would be some performance downgrade. It depends on your rules but with the benchmark, it's less than 3%. It wouldn't likely interfere your performance analysis. Of course, you shouldn't enable PerfLogUtils in production.

result