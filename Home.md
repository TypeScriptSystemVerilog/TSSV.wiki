Welcome to the TSSV wiki!


## SRAM Summary

|SRAM |readBehavior|readBehavior|
|-----|------------|------------|
|     |undefOnWrite|readBeforeWrite|
|1rw  |out is X when read/write simultaneously|out is old value when read/write simultaneously|
|1r_1w|out is X when read/write at the same address|out is old value when at the same address|
|2rw  |Port A/B out is X when A/B read/write simultaneously|Port A/B out is old value when A/B read/write simultaneously|
|2rw  |Port A/B out is X when A and B write at the same address|Port A/B out is old value when A and B write at the same address|