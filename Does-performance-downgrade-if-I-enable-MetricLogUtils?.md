This benchmark is to check if/how MetricLogUtils introduce performance downgrade. Rules use lots of join.

https://github.com/tkobayas/MetricLogUtils/tree/master/benchmark/kie-benchmarks/drools-benchmarks

## disabled vs enabled
When you enable MetricLogUtils, there would be a slight performance downgrade. It depends on your rules but with the benchmark, it's around 1%. Note that this test runs without trace log output. If you write logs to file system, it would be slower depending on your file system. Anyway, it wouldn't likely interfere your performance analysis. Of course, you shouldn't enable MetricLogUtils in production.

```
Benchmark                        (factsNr)  (joinsNr)  (metric)  (rulesNr)  Mode   Cnt   Score   Error  Units
FireOnlyWithJoinsBenchmark.test         15          3      true         32    ss  2500  30.660 ± 0.251  ms/op
FireOnlyWithJoinsBenchmark.test         15          3     false         32    ss  2500  30.310 ± 0.306  ms/op
```
