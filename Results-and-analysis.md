# Results

## Methodology and processed results

In order to test all the possible implementations, I implemented them in a benchmarking harness that ran the same JMH benchmarks for all implementations.

3 warm-up runs were used to allow for JVM optimizations, then 5 measures were taken for each "implementation / test suite" couple. All processing happened in a serial way, on a single thread.

For the following results calculation, when a test required a "small number" of items, I took 10, when it was a "medium number", it was 50, and a "large number" was 500.

The data was obtained by rounding the mean value of the tests according to the precision showed by the deviation from the mean. I am aware that this data is not very well managed, and plan to do something about it in the weeks to come.

### First test

The first idea was to take a relatively small number of simple items, and run them through the various implementations, to get an initial sort on small, simple lists.

#### Basic test
Implementation|Result (µs)|Rank
------------ | ------------- | ----------
Straightforward|38100|1
IndexedRemoval|38100|1
StatefulPredicate|42100|1
ComparatorHack2|58100|2
CustomCollector|58100|2
ComparatorHack|96200|3

The Straightforward approach is the most performant here, on par with the Indexed removal method and the Stateful predicate. Error margins did not place them significantly apart. The Comparator hack with dummy is a bit behind, along with the Custom collector solution. The first Comparator Hack is dead last, significantly behind other implementations.

### Variations in list composition

The next idea was to introduce variations in the list composition. In this second test, all items matched the predicate. In the third one, none of them did.

#### All match
Implementation|Result (µs)|Rank
------------ | ------------- | ----------
IndexedRemoval|36050|1
StatefulPredicate|38100|1
Straightforward|50150|2
ComparatorHack2|52100|2
CustomCollector|52100|2
ComparatorHack|72100|3

#### No match
Implementation|Result (µs)|Rank
------------ | ------------- | ----------
IndexedRemoval|36080|1
CustomCollector|38100|1
StatefulPredicate|38100|1
Straightforward|42100|1
ComparatorHack2|56150|2
ComparatorHack|72150|3

The results are improving overall, with some specific effects: 
- The performance of the Straightforward approach is significantly reduced when all the items match the predicate. This is expected as no items will be filtered out in the first pass.
- The Custom collector approach performance rises when is no item or all items matching the predicate, as one of the TreeSets will be empty. This rise in performance is even more noticeable when no item match, probably because the removal operation is skipped entirely. 

### First increase in list size

Due to the different number of sorting operations on the items in each algorithm, it was interesting to see how they would perform when the small input set was raised to a more important number.

#### Medium set, mixed
Implementation|Result (ms)|Rank
------------ | ------------- | ----------
StatefulPredicate|429|1
IndexedRemoval|431|1
Straightforward|471|1
ComparatorHack2|549|2
CustomCollector|585|2
ComparatorHack|848|3

#### Medium set, all match
Implementation|Result (ms)|Rank
------------ | ------------- | ----------
IndexedRemoval|425|1
StatefulPredicate|441|1
CustomCollector|449|1
Straightforward|521|2
ComparatorHack2|521|2
ComparatorHack|627|3

#### Medium set, no match
Implementation|Result (ms)|Rank
------------ | ------------- | ----------
StatefulPredicate|423|1
IndexedRemoval|425|1
CustomCollector|433|1
Straightforward|443|1
ComparatorHack2|527|2
ComparatorHack|620|3

The results are roughtly the same in terms of relative performance, with the same problems. 
- The Custom collector approach seems to suffer less than the others from the rise in input size, but this isn't very significant.

### Second increase in list size

In order to confirm observations when the input size increases, I raised the input size again, to a large number of items.

#### Large set, mixed
Implementation|Result (ms)|Rank
------------ | ------------- | ----------
StatefulPredicate|7675|1
IndexedRemoval|7678|1
Straightforward|8150|1
ComparatorHack2|8830|1
CustomCollector|10926|2
ComparatorHack|12730|3

#### Large set, all match
Implementation|Result (ms)|Rank
------------ | ------------- | ----------
IndexedRemoval|7630|1
StatefulPredicate|7675|1
CustomCollector|7745|1
Straightforward|8630|2
ComparatorHack2|8700|2
ComparatorHack|9665|3

#### Large set, no match
Implementation|Result (ms)|Rank
------------ | ------------- | ----------
StatefulPredicate|7655|1
IndexedRemoval|7705|1
Straightforward|7715|1
CustomCollector|7795|1
ComparatorHack2|8680|2
ComparatorHack|9700|3

The relative performance of the various algorithms seems to evolve as expected with the rise of the input size. 

### Introduction of complex objects

However, the rise of the input size might be of little significance as the comparisons are performed fast. I introduced more complex objects in the input, which would significantly slow the process when compared. I repeated all tests.

#### Basic test, small set, complex items
Implementation|Result (µs)|Rank
------------ | ------------- | ----------
IndexedRemoval|38100|1
StatefulPredicate|38100|1
Straightforward|42100|1
ComparatorHack2|56150|2
CustomCollector|60150|2
ComparatorHack|96300|3

#### Small set, complex items, all match
Implementation|Result (µs)|Rank
------------ | ------------- | ----------
IndexedRemoval|40000|1
StatefulPredicate|40100|1
CustomCollector|48100|2
ComparatorHack2|50100|2
Straightforward|52100|2
ComparatorHack|70150|3

#### Small set, complex items, no match
Implementation|Result (µs)|Rank
------------ | ------------- | ----------
IndexedRemoval|36100|1
CustomCollector|40100|1
StatefulPredicate|40100|1
Straightforward|40100|1
ComparatorHack2|52150|2
ComparatorHack|70100|3

#### Medium set, complex items, mixed items
Implementation|Result (µs)|Rank
------------ | ------------- | ----------
ComparatorHack2|complexMediumMixed|545509|751
ComparatorHack|complexMediumMixed|838357|1150
CustomCollector|complexMediumMixed|609814|831
IndexedRemoval|complexMediumMixed|435214|308
StatefulPredicate|complexMediumMixed|429097|248
Straightforward|complexMediumMixed|467217|354

ComparatorHack2|complexMediumAllPears|525293|436
ComparatorHack|complexMediumAllPears|623708|746
CustomCollector|complexMediumAllPears|455157|209
IndexedRemoval|complexMediumAllPears|427170|717
StatefulPredicate|complexMediumAllPears|431205|346
Straightforward|complexMediumAllPears|521313|485

ComparatorHack2|complexMediumNoPear|531315|354
ComparatorHack|complexMediumNoPear|617723|1042
CustomCollector|complexMediumNoPear|413154|336
IndexedRemoval|complexMediumNoPear|421093|365
StatefulPredicate|complexMediumNoPear|433153|470
Straightforward|complexMediumNoPear|431222|348

ComparatorHack2|complexLargeMixed|8844637|7121
ComparatorHack|complexLargeMixed|12702874|4642
CustomCollector|complexLargeMixed|10950833|7099
IndexedRemoval|complexLargeMixed|7704038|4382
StatefulPredicate|complexLargeMixed|7690234|4176
Straightforward|complexLargeMixed|8172279|3640

ComparatorHack2|complexLargeAllPears|8665699|8344
ComparatorHack|complexLargeAllPears|9693628|4742
CustomCollector|complexLargeAllPears|7725070|49872
IndexedRemoval|complexLargeAllPears|7671531|4176
StatefulPredicate|complexLargeAllPears|7659838|3054
Straightforward|complexLargeAllPears|8671268|5131

ComparatorHack2|complexLargeNoPear|8697382|1724
ComparatorHack|complexLargeNoPear|9709099|7928
CustomCollector|complexLargeNoPear|7735823|6515
IndexedRemoval|complexLargeNoPear|7680276|5103
StatefulPredicate|complexLargeNoPear|7664530|4898
Straightforward|complexLargeNoPear|7690432|1257

### List size shrinking

Another interesting metric was to mix two of the sizes. Here, we start with a large number of items, and only want to select a small number of them. 

ComparatorHack2|simpleDownsizeMixed|8940065|4165
ComparatorHack|simpleDownsizeMixed|7734661|3786
CustomCollector|simpleDownsizeMixed|11188646|2632
IndexedRemoval|simpleDownsizeMixed|7670645|3297
StatefulPredicate|simpleDownsizeMixed|7709992|13051
Straightforward|simpleDownsizeMixed|8149723|4001

#### With complex objects:

Implementation|Result (ms)|Rank
------------ | ------------- | ----------
IndexedRemoval|7640|1
StatefulPredicate|7660|1
ComparatorHack|7760|1
Straightforward|8170|2
ComparatorHack2|8870|2
CustomCollector|11080|3

## Conclusions

## Raw data

Raw data from my most recent run can be accessed [[here|raw-results]].