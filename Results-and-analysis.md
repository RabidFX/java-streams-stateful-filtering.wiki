# Results and analysis

## Conclusions

* In the case of serial processing of individually simple items, both the Indexed Removal and Stateful Predicate methods have shown a better performance overall.
* The Straightforward approach is right next, with a treatment time rising with the proportion of matching items. 
* The Custom Collector and Comparator Hack second variant have shown average performance in all cases, with the Custom Collector performance rising when all or no item match. 
* The first variant of the Comparator Hack was relatively less performant in most of the tested situations, except when there was a significant shrinkage between the input and output.

## Methodology and processed results

In order to test all the possible implementations, I implemented them in a benchmarking harness that ran the same JMH benchmarks for all implementations.

3 warm-up runs were used to allow for JVM optimizations, then 5 measures were taken for each "implementation / test suite" couple. All processing happened in a serial way, on a single thread.

For the following results calculation, when a test required a "small number" of items, I took 10, when it was a "medium number", it was 50, and a "large number" was 500.

The data was obtained by rounding the mean value of the tests according to the precision showed by the deviation from the mean. I am aware that this data is not very well managed, but sadly, time was of the essence when working on this.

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

#### Medium set, complex items, mixed
Implementation|Result (ms)|Rank
------------ | ------------- | ----------
StatefulPredicate|429|1
IndexedRemoval|435|1
Straightforward|467|1
ComparatorHack2|545|2
CustomCollector|610|2
ComparatorHack|838|3

#### Medium set, complex items, all match
Implementation|Result (ms)|Rank
------------ | ------------- | ----------
IndexedRemoval|427|1
StatefulPredicate|431|1
CustomCollector|455|1
Straightforward|521|2
ComparatorHack2|525|2
ComparatorHack|623|3

#### Medium set, complex items, no match
Implementation|Result (ms)|Rank
------------ | ------------- | ----------
CustomCollector|413|1
IndexedRemoval|421|1
Straightforward|431|1
StatefulPredicate|433|1
ComparatorHack2|531|2
ComparatorHack|617|3

#### Large set, complex items, mixed
Implementation|Result (ms)|Rank
------------ | ------------- | ----------
StatefulPredicate|7690|1
IndexedRemoval|7700|1
Straightforward|8170|1
ComparatorHack2|8845|1
CustomCollector|10950|2
ComparatorHack|12700|3

#### Large set, complex items, all match
Implementation|Result (ms)|Rank
------------ | ------------- | ----------
StatefulPredicate|7660|1
IndexedRemoval|7670|1
CustomCollector|7700|1
ComparatorHack2|8660|2
Straightforward|8670|2
ComparatorHack|9690|3

#### Large set, complex items, no match
Implementation|Result (ms)|Rank
------------ | ------------- | ----------
StatefulPredicate|7660|1
IndexedRemoval|7680|1
Straightforward|7690|1
CustomCollector|7740|1
ComparatorHack2|8700|2
ComparatorHack|9710|3

Adding a sleep of 100 ns to getters and equals methods did not generate a significant increase in the computation times, even with 500 elements, as they were expected to be shorter. It would be interesting to raise the delay to 100 µs and see what happens.

### List size shrinking

Another interesting metric was to mix two of the sizes. Here, we start with a large number of items, and only want to select a small number of them. 

#### Large input to small selection
Implementation|Result (ms)|Rank
------------ | ------------- | ----------
IndexedRemoval|7670|1
StatefulPredicate|7700|1
ComparatorHack|7735|1
Straightforward|8150|1
ComparatorHack2|8940|2
CustomCollector|11190|3

The most notable evolution is the performance of the comparator hack rising to best levels.

## Raw data

Raw data from my most recent run can be accessed [[here|raw-results]].