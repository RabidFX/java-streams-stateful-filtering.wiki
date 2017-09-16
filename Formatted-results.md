# Results

## Methodology

In order to test all the possible implementations, I implemented them in a benchmarking harness that ran the same JMH benchmarks for all implementations.
3 warm-up runs were used to allow for JVM optimizations, then 5 measures were taken for each "implementation / test suite" couple. All processing happened in a serial way, on a single thread.

## Conclusions

## Processed data

Here is the processed data from the tests. Raw data can be accessed at the bottom of the page.
This was obtained by rounding the mean value of the tests according to the precision showed by the deviation from the mean. I am aware that this data is not very well managed, and plan to do something about it in the weeks to come.

### List size shrinking

Another interesting metric was to mix two of the sizes. Here, we start with a large number of items, and only want to select a small number of them. 

#### With complex objects:

Implementation|Result (ms)
------------ | ------------- 
ComparatorHack2|8870
ComparatorHack|7760
CustomCollector|11080
IndexedRemoval|7640
StatefulPredicate|7660
Straightforward|8170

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
ComparatorHack2|simpleMediumAllPears|521469|699
ComparatorHack|simpleMediumAllPears|627675|434
CustomCollector|simpleMediumAllPears|449345|680
IndexedRemoval|simpleMediumAllPears|427190|620
StatefulPredicate|simpleMediumAllPears|441310|314
Straightforward|simpleMediumAllPears|521264|445
ComparatorHack2|simpleMediumMixed|549446|788
ComparatorHack|simpleMediumMixed|848206|800
CustomCollector|simpleMediumMixed|585678|924
IndexedRemoval|simpleMediumMixed|431283|471
StatefulPredicate|simpleMediumMixed|429127|294
Straightforward|simpleMediumMixed|471294|247
ComparatorHack2|simpleMediumNoPear|527513|820
ComparatorHack|simpleMediumNoPear|620153|4763
CustomCollector|simpleMediumNoPear|433170|558
IndexedRemoval|simpleMediumNoPear|425266|937
StatefulPredicate|simpleMediumNoPear|423118|245
Straightforward|simpleMediumNoPear|443250|730
ComparatorHack2|simpleSmallAllPears|52130|40
ComparatorHack|simpleSmallAllPears|72183|82
CustomCollector|simpleSmallAllPears|52131|35
IndexedRemoval|simpleSmallAllPears|36092|28
StatefulPredicate|simpleSmallAllPears|38099|25
Straightforward|simpleSmallAllPears|50142|92
ComparatorHack2|simpleSmallMixed|58156|63
ComparatorHack|simpleSmallMixed|96245|100
CustomCollector|simpleSmallMixed|58161|89
IndexedRemoval|simpleSmallMixed|38108|46
StatefulPredicate|simpleSmallMixed|42107|44
Straightforward|simpleSmallMixed|38104|52
ComparatorHack2|simpleSmallNoPear|56147|89
ComparatorHack|simpleSmallNoPear|72173|59
CustomCollector|simpleSmallNoPear|38103|45
IndexedRemoval|simpleSmallNoPear|36084|7
StatefulPredicate|simpleSmallNoPear|38107|101
Straightforward|simpleSmallNoPear|42114|58|