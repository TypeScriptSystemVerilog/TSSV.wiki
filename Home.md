Welcome to the TSSV wiki!


## SRAM Summary

|SRAM |readBehavior|readBehavior|
|-----|------------|------------|
|     |undefOnWrite|readBeforeWrite|
|1rw  |out is X when read/write simultaneously|out is old value when read/write simultaneously|
|1r_1w|A out is X when A read and B write at the same address|A out is old value when A read and B write at the same address|
|2rw  |Port A/B out is X when A/B read/write simultaneously|Port A/B out is old value when A/B read/write simultaneously|
|2rw  |Port A/B out is X when A and B write at the same address|Port A/B out is old value when A and B write at the same address|