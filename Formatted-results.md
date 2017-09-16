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
- The Custom collector approach seems to suffer less than the others from the rise in input size.

### List size shrinking

Another interesting metric was to mix two of the sizes. Here, we start with a large number of items, and only want to select a small number of them. 

ComparatorHack2|complexLargeAllPears|8665699|8344
ComparatorHack|complexLargeAllPears|9693628|4742
CustomCollector|complexLargeAllPears|7725070|49872
IndexedRemoval|complexLargeAllPears|7671531|4176
StatefulPredicate|complexLargeAllPears|7659838|3054
Straightforward|complexLargeAllPears|8671268|5131
ComparatorHack2|complexLargeMixed|8844637|7121
ComparatorHack|complexLargeMixed|12702874|4642
CustomCollector|complexLargeMixed|10950833|7099
IndexedRemoval|complexLargeMixed|7704038|4382
StatefulPredicate|complexLargeMixed|7690234|4176
Straightforward|complexLargeMixed|8172279|3640
ComparatorHack2|complexLargeNoPear|8697382|1724
ComparatorHack|complexLargeNoPear|9709099|7928
CustomCollector|complexLargeNoPear|7735823|6515
IndexedRemoval|complexLargeNoPear|7680276|5103
StatefulPredicate|complexLargeNoPear|7664530|4898
Straightforward|complexLargeNoPear|7690432|1257
ComparatorHack2|complexMediumAllPears|525293|436
ComparatorHack|complexMediumAllPears|623708|746
CustomCollector|complexMediumAllPears|455157|209
IndexedRemoval|complexMediumAllPears|427170|717
StatefulPredicate|complexMediumAllPears|431205|346
Straightforward|complexMediumAllPears|521313|485
ComparatorHack2|complexMediumMixed|545509|751
ComparatorHack|complexMediumMixed|838357|1150
CustomCollector|complexMediumMixed|609814|831
IndexedRemoval|complexMediumMixed|435214|308
StatefulPredicate|complexMediumMixed|429097|248
Straightforward|complexMediumMixed|467217|354
ComparatorHack2|complexMediumNoPear|531315|354
ComparatorHack|complexMediumNoPear|617723|1042
CustomCollector|complexMediumNoPear|413154|336
IndexedRemoval|complexMediumNoPear|421093|365
StatefulPredicate|complexMediumNoPear|433153|470
Straightforward|complexMediumNoPear|431222|348
ComparatorHack2|complexSmallAllPears|50147|71
ComparatorHack|complexSmallAllPears|70168|49
CustomCollector|complexSmallAllPears|48131|76
IndexedRemoval|complexSmallAllPears|40096|21
StatefulPredicate|complexSmallAllPears|40106|48
Straightforward|complexSmallAllPears|52141|77
ComparatorHack2|complexSmallMixed|56141|49
ComparatorHack|complexSmallMixed|96259|77
CustomCollector|complexSmallMixed|60162|60
IndexedRemoval|complexSmallMixed|38104|56
StatefulPredicate|complexSmallMixed|38097|22
Straightforward|complexSmallMixed|42109|44
ComparatorHack2|complexSmallNoPear|52145|15
ComparatorHack|complexSmallNoPear|70195|174
CustomCollector|complexSmallNoPear|40117|111
IndexedRemoval|complexSmallNoPear|36100|11
StatefulPredicate|complexSmallNoPear|40107|47
Straightforward|complexSmallNoPear|40100|44
ComparatorHack2|simpleDownsizeMixed|8940065|4165
ComparatorHack|simpleDownsizeMixed|7734661|3786
CustomCollector|simpleDownsizeMixed|11188646|2632
IndexedRemoval|simpleDownsizeMixed|7670645|3297
StatefulPredicate|simpleDownsizeMixed|7709992|13051
Straightforward|simpleDownsizeMixed|8149723|4001
ComparatorHack2|simpleLargeAllPears|8700881|4524
ComparatorHack|simpleLargeAllPears|9666894|4844
CustomCollector|simpleLargeAllPears|7744778|2338
IndexedRemoval|simpleLargeAllPears|7630363|5505
StatefulPredicate|simpleLargeAllPears|7676272|4736
Straightforward|simpleLargeAllPears|8632149|8832
ComparatorHack2|simpleLargeMixed|8831496|1916
ComparatorHack|simpleLargeMixed|12731533|9734
CustomCollector|simpleLargeMixed|10926256|3463
IndexedRemoval|simpleLargeMixed|7678455|6041
StatefulPredicate|simpleLargeMixed|7676350|5073
Straightforward|simpleLargeMixed|8153201|8026
ComparatorHack2|simpleLargeNoPear|8677644|6443
ComparatorHack|simpleLargeNoPear|9700877|7018
CustomCollector|simpleLargeNoPear|7797124|5928
IndexedRemoval|simpleLargeNoPear|7703436|6127
StatefulPredicate|simpleLargeNoPear|7658348|4506
Straightforward|simpleLargeNoPear|7714025|2197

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

Raw data from my most recent run can be accessed here.