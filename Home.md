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

Test cases can be found [here](../tree/main/ts/test/test_addSubmodule.ts).

## addRegister

|Parameter|Sub Parameters|Optional|Type|Description|
|---------|--------------|--------|----|-----------|
|io|d|no|string/Sig/Expr|The d signal of a register, also known as the input to be delayed.|
||clk|no|string/Sig|The clock input of the register.|
||reset|yes|string/Sig|The reset input of the register.|
||resetVal|yes|bigint|The value the register holds until the reset is high.|
||en|yes|string/Sig/Expr|The enable input of the register.|
||q|yes|string/Sig|The q or output of the register. If not declared a q will be created.|

Test cases can be found [here](../tree/main/ts/test/test_addRegister.ts).

## addRound

|Parameter|Sub Parameters|Type|Description|
|---------|--------------|----|-----------|
|io|in|string/Sig|Input to be rounded.|
||out|string/Sig|Output that is the rounded input|
||rShift|string/Sig/number|Either a signal or constant to determine how much the input is to be shifted to the right bitwise.|
|roundMode||string|Specific mantissa rounding modes. Modes will be explained below.|

#### Rounding Modes

|Mode|Default|Description|
|----|-------|-----------|
|rp|yes|Round toward positive infinity.|
|rm||Round toward negative infinity.|
|rz||Round toward zero.|
|rn||Round toward nearest even.|
|rna||Round toward nearest and tie away from zero.|

Test cases can be found [here](../tree/main/ts/test/test_addRound.ts).

## addSaturate

|Parameter|Sub Parameters|Type|Description|
|---------|--------------|----|-----------|
|io|in|string/Sig|Input to be saturated.|
||out|string/Sig|Output that is the saturated input|
|satMode||string|Saturation mode to be used. Modes will be explained below.|

#### Saturation Modes

|Mode|Default|Description|
|----|-------|-----------|
|simple|yes|Leave the highest value available for lower amount of bits.|
|balanced||Have the same maximum and minimum magnitude for the values.|
|none||No saturation, bits will be cut off.|

Test cases can be found [here](../tree/main/ts/test/test_addSaturate.ts).

## addOperation

Call either addMultiplier, addAdder, and addSubtractor.

|Parameter|Type|Sub Parameters|Sub Type|Description|
|---------|----|--------------|--------|-----------|
|io|OperationIO|a|string/Sig/bigint|The first input for an operation.|
|||b|string/Sig/bigint|The second input for an operation.|
|||result|string/Sig|The result of doing an operation on the two inputs, if not provided one will be created.|

Add test cases can be found [here](../tree/main/ts/test/test_addAdder.ts).

Subtract test cases can be found [here](../tree/main/ts/test/test_addSubtractor.ts).

Multiply test cases can be found [here](../tree/main/ts/test/test_addMultiplier.ts).

## addSequentialAlways

|Parameter|Sub Parameters|Type|Description|
|---------|--------------|----|-----------|
|io|clk|string/Sig|The clock input of the always block.|
||reset|string/Sig|The rest input of the always block.|
||outputs|Array of string or Sig|A list of the outputs of the always block.|
|body||string|Verilog body of the always block.|

Test cases can be found [here](../tree/main/ts/test/test_addSequentialAlways.ts).

## addCombAlways

|Parameter|Sub Parameters|Type|Description|
|---------|--------------|----|-----------|
|io|inputs|Array of string or Sig|The sensitivity list, if not declared will have * for any signal changing.|
||outputs|Array of string or Sig|A list of the outputs of the always block.|
|body||string|Verilog body of the always block.|

Test cases can be found [here](../tree/main/ts/test/test_addCombAlways.ts).

## addAssign

|Parameter|Sub Parameters|Type|Description|
|---------|--------------|----|-----------|
|io|in|Expr|Input expression to be assigned to a variable.|
||out|string/Sig|Signal to be assigned to.|

Test cases can be found [here](../tree/main/ts/test/test_addAssign.ts).

## addMux

|Parameter|Sub Parameters|Type|Description|
|---------|--------------|----|-----------|
|io|in|Array of string/Sig/Expr|Inputs for the multiplexer, signals to be used or selected.|
||sel|string/Sig/Expr|The signal to be used to select cases in the multiplexer.|
|default||string/Sig/Expr|default signal or expression to be selected if a case isn't met.|

Test cases can be found [here](../tree/main/ts/test/test_addMux.ts).

## XML interface Build Tool

Called by this chain of commands:

```
npx tsc
node out/src/tools/xml_interface_build.js  <xml path> <output path>
```

Converts XML AMBA interface into a TSSV interface class.

Various interfaces can be found at [this directory](../tree/main/ts/src/interfaces/AMBA) These were generated using this tool.

## IpXactComponent

Way to instantiate IpXact Components in TSSV.

Example use and more information can be found [here](../tree/main/ts/test/modules/IpxactComponent/README.md).

## Control Registers Block

The pages description can be found [here](https://typescriptsystemverilog.github.io/TSSV/classes/core_Registers.RegisterBlock.html). This has two wavedrom diagrams to show some example output.

This file has the functionality of instantiating a register block with memory and register modules which are either read only (RO), write only (WO), read/write (RW), RAM, or ROM. These registers receive input from an address decoder and write out to a read multiplexer. Read and write operations will be called on this control register.

Test cases can be found [here](../tree/main/ts/test/testRegisters.ts)

## CPU Convert Tool

This tool converts third party sram instantiations into TSSV sram libraries, along with producing json and csv files describing the srams found in various types of files.

A more thorough explanation can be found [here](../tree/main/ts/src/tools/convert/README.md).