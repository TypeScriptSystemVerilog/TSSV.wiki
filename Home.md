Welcome to the TSSV wiki!


## SRAM Summary

|SRAM |readBehavior|readBehavior|
|-----|------------|------------|
|     |undefOnWrite|readBeforeWrite|
|1rw  |out is X when read/write simultaneously|out is old value when read/write simultaneously|
|1rw with mask|out bit[n] is X when read/write simultaneously, other bits out are old value|out is always old value when read/write simultaneously regardless mask bit|
|1r_1w|A out is X when A read and B write at the same address|A out is old value when A read and B write at the same address|
|1r_1w with mask|Port A bit[n] out is X when A bit[n] read and write simultaneously|Port A bit[n] out is old value when A bit[n] read and write simultaneously|
|2rw|Port A/B out is X when A/B read and write simultaneously|Port A/B out is old value when A/B read and write simultaneously|
|2rw with mask|Port A bit[n] out is X when A bit[n] read and write simultaneously|Port A bit[n] out is old value when A bit[n] read and write simultaneously|

* dual port write conflict case:
Port A/B out is X when A and B write at the same address regardless read behavior
* dual port write conflict with mask case:
Port A/B bit[n] out is X when A bit[n] and B bit[n] write at the same address regardless read behavior
* WriteBeforeRead (Write Through) behavior is not supported as this behavior can be achieved outside SRAM macro



