If you enable PerfLogUtils, it will log constraint evaluation count and elapsed time on Phreak Nodes. It will help you find a bottle-neck in your rules.

## Example use case.

https://github.com/tkobayas/PerfLogUtils/tree/master/use-cases/use-case-join

You may quickly notice that this rule is badly written. But imagine that you have thousands of rules and they are more complex. It would be difficult to find a **suspicious** rule just by reviewing.
```
rule "Collect expensive orders combination"
  when
    $c : Customer()
    $o1 : Order(customer == $c)
    $o2 : Order(customer == $c, id > $o1.id, price > $o1.price)
    $maxPrice : Integer() from accumulate (Order(customer == $c, $price : price), max($price))
    eval($o1.getPrice() > ($maxPrice - 50))
  then
    ...
end
```
### ReteDumper
Firstly, this example dumps Rete nodes for later reference.

```
        ReteDumper reteDumper = new ReteDumper();
        reteDumper.dump(kbase);
```
```
[EntryPointNode(1) EntryPoint::DEFAULT ] on Partition(MAIN)
  [ObjectTypeNode(3)::EntryPoint::DEFAULT objectType=[ClassObjectType class=com.sample.Customer] expiration=-1ms ] on Partition(MAIN)
    [LeftInputAdapterNode(4)] on Partition(1) Ld 0 Li 0
      [ AccumulateNode(6) ] <contraints=[customer == $c], resultConstraints=[], resultBinder=[]>  on Partition(1) Ld 0 Li 0 Rd 18 Ri 18
        [JoinNode(7) - [ClassObjectType class=com.sample.Order]] <contraints=[customer == $c, price > ($maxPrice - 50)]>  on Partition(1) Ld -1 Li -1 Rd 22 Ri 22
          [JoinNode(8) - [ClassObjectType class=com.sample.Order]] <contraints=[customer == $c, id > $o1.id, price > $o1.price]>  on Partition(1) Ld -1 Li -1 Rd 22 Ri 22
            [RuleTerminalNode(9): rule=Collect expensive orders combination] on Partition(1) d -1 i -1
  [ObjectTypeNode(5)::EntryPoint::DEFAULT objectType=[ClassObjectType class=com.sample.Order] expiration=-1ms ] on Partition(MAIN)
    [ AccumulateNode(6) ] <contraints=[customer == $c], resultConstraints=[], resultBinder=[]>  on Partition(1) Ld 0 Li 0 Rd 18 Ri 18
    [JoinNode(7) - [ClassObjectType class=com.sample.Order]] <contraints=[customer == $c, price > ($maxPrice - 50)]>  on Partition(1) Ld -1 Li -1 Rd 22 Ri 22
    [JoinNode(8) - [ClassObjectType class=com.sample.Order]] <contraints=[customer == $c, id > $o1.id, price > $o1.price]>  on Partition(1) Ld -1 Li -1 Rd 22 Ri 22
  [ObjectTypeNode(2)::EntryPoint::DEFAULT objectType=[ClassObjectType class=org.drools.core.reteoo.InitialFactImpl] expiration=-1ms ] on Partition(MAIN)
```

also dumpAssociatedRules() dumps a list of constraints with associated rules. It will help you to find related rules from a problematic constraint/node.

```
        reteDumper.dumpAssociatedRules(kbase);
```
```
[LeftInputAdapterNode(4)] : [Collect expensive orders combination]
[ObjectTypeNode(3)::EntryPoint::DEFAULT objectType=[ClassObjectType class=com.sample.Customer] expiration=-1ms ] : [Collect expensive orders combination]
[JoinNode(7) - [ClassObjectType class=com.sample.Order]] : [Collect expensive orders combination]
[EntryPointNode(1) EntryPoint::DEFAULT ] : []
[ObjectTypeNode(2)::EntryPoint::DEFAULT objectType=[ClassObjectType class=org.drools.core.reteoo.InitialFactImpl] expiration=-1ms ] : []
[RuleTerminalNode(10): rule=Collect expensive orders combination] : [Collect expensive orders combination]
[EvalConditionNode(9)]: cond=com.sample.Rule_Collect_expensive_orders_combination930932360Eval1Invoker@ee2a6922] : [Collect expensive orders combination]
[ObjectTypeNode(5)::EntryPoint::DEFAULT objectType=[ClassObjectType class=com.sample.Order] expiration=-1ms ] : [Collect expensive orders combination]
[ AccumulateNode(8) ] : [Collect expensive orders combination]
[JoinNode(6) - [ClassObjectType class=com.sample.Order]] : [Collect expensive orders combination]
```

### performance log
You can enable PerfLogUtils by system property ("drools.performance.logger.enabled") or static method PerfLogUtils.setEnabled(true). Note that you should also enable trace level logging for "org.drools.core.util.PerfLogUtils".
```
  <logger name="org.drools.core.util.PerfLogUtils" level="trace"/>
```
When you run JoinTest, you will see log like this:
```
2020-06-16 14:26:21,596 [main] TRACE [JoinNode(6) - [ClassObjectType class=com.sample.Order]], evalCount:1000, elapsedMicro:5962
2020-06-16 14:26:21,693 [main] TRACE [JoinNode(7) - [ClassObjectType class=com.sample.Order]], evalCount:100000, elapsedMicro:95553
2020-06-16 14:26:23,866 [main] TRACE [ AccumulateNode(8) ], evalCount:4999500, elapsedMicro:2172836
2020-06-16 14:26:23,885 [main] TRACE [EvalConditionNode(9)]: cond=com.sample.Rule_Collect_expensive_orders_combination930932360Eval1Invoker@ee2a6922], evalCount:49500, elapsedMicro:18787
  -> elapsed time (ms) : 2337
result.size() = 100
```

**NOTE: This example test doesn't do "warm-up" so the measured time (= first-run) is quite slower than long-run average time (Drools engine does lots of optimization during long-run). This procedure is still valid to improve ineffective rules but you may also analyze performance log of long-run test.**