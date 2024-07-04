Welcome to the TSSV wiki!

## TypeDoc API Documentation

API documentation auto-generated with TypeDoc: https://typescriptsystemverilog.github.io/TSSV/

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

## addSubmodule

|Parameter|Type|Description|
|---------|----|-----------|
|instanceName|string|The name that will be given to the submodule in the verilog output.|
|submodule|Module|The TSSV module which will converted to verilog code and inserted into the output program.|
|bindings|Record<string, string | Sig | bigint>|A list of each module parameter and what will be bound to that parameter.|
|autobind|boolean|Whether or not to automatically bind parameters instead of being manually binded in the bindings parameter.|
|createMissing|boolean|Whether or not to create missing variables that are not provided in bindings.|
|autoWidthExtension|boolean|Mode to automatically extend signal width to width parameter if the signal width is smaller.|


