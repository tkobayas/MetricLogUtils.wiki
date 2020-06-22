This benchmark is to check if/how PerfLogUtils introduce performance downgrade. Rules use lots of join.

https://github.com/tkobayas/PerfLogUtils/tree/master/benchmark/kie-benchmarks/drools-benchmarks

## 7.40.0-SNAPSHOT vs 7.40.0-SNAPSHOT-perf (after merging PerfLogUtils PR)
If you don't enable PerfLogUtils (default), you wouldn't see performance difference. In other words, PerfLogUtils commit shouldn't introduce performance downgrade.

```
7.40.0-SNAPSHOT
Benchmark							Mode	Threads	Samples	Score		Score Error (99.9%)	Unit	Param: factsNr	Param: joinsNr	Param: perfLog	Param: rulesNr
org.drools.benchmarks.session.FireOnlyWithJoinsBenchmark.test	ss	1	2500	28.718416	0.175775		ms/op	15		3		false		32
7.40.0-SNAPSHOT-perf
Benchmark							Mode	Threads	Samples	Score		Score Error (99.9%)	Unit	Param: factsNr	Param: joinsNr	Param: perfLog	Param: rulesNr
org.drools.benchmarks.session.FireOnlyWithJoinsBenchmark.test	ss	1	2500	28.802107	0.189792		ms/op	15		3		false		32
```

## disabled vs enabled
If you enable PerfLogUtils, there would be a slight performance downgrade. It depends on your rules but with the benchmark, it's less than 3%. It wouldn't likely interfere your performance analysis. Of course, you shouldn't enable PerfLogUtils in production.

```
Benchmark							Mode	Threads	Samples	Score		Score Error (99.9%)	Unit	Param: factsNr	Param: joinsNr	Param: perfLog	Param: rulesNr
org.drools.benchmarks.session.FireOnlyWithJoinsBenchmark.test	ss	1	2500	29.908314	0.170919		ms/op	15		3		true		32
org.drools.benchmarks.session.FireOnlyWithJoinsBenchmark.test	ss	1	2500	28.802107	0.189792		ms/op	15		3		false		32
```
