## General

MACRO IIA is a two-pass assembler for the TX-0 allowing you to define your own symbols and macros. On each pass, it reads one or more source tapes. It punches out one binary tape in read-in mode or checksum mode.

Besides the source tape, you can load a tape of symbols and macros in binary format. (Not tested yet.)

With a separate program, you can punch your symbols and macros out in binary format. (Not tested yet.)

With a separate program, you can print your symbol names and values in alphabetical or numerical order. (Not tested yet.)

## Tape formats

The TX-0 uses paper tape with 7 bits per line. The tape reader hardware only reads lines with the 7th bit set, then passes the other 6 bits to the computer. Programs can read 1 line at a time (typically used for text) or 3 lines at a time (typically used for full 18-bit words).

The tape punch can punch readable lines (with the 7th bit set) or lines the reader will ignore (with the 7th bit clear).

MACRO source code tapes contain a series of [Flexowriter characters](http://bitsavers.org/pdf/mit/tx-0/memos/M-5001-03_flexowrCode_Nov58.pdf). The first line of each tape is a title for the tape. The assembly source follows. The tape must end with a `start` pseudo-instruction, then a carriage return, then a stop code.

Readin mode tapes contain an optional human-readable copy of the title which the computer ignores, then a series of instructions:
1. Store a given word at a given address.
2. Jump to a given address.
3. Halt and continue at a given address.

The TX-0 hardware can read this format directly, but it's inefficient and vulnerable to read errors.

Checksum mode tapes contain an optional human-readable copy of the title which the computer ignores, then a small loader program in readin format. This program starts automatically and reads a series of instructions:
1. Store a block of words starting at a given address. Keep a checksum. Halt if the checksum doesn't match the one on tape.
2. Jump to a given address.
3. Halt at continue at a given address.

This format uses less tape and detects read errors. MACRO can leave out the loader program if desired.

## Controlling MACRO

To assemble a program, you start MACRO and attach the tape punch to a file. Then you run pass 1 on all of your source tapes. Then you run pass 2 on all your source tapes. Finally you punch the "jump block" on your output tape, which will start your program when you load it.

MACRO does not use keyboard input. It types messages, and halts when you need to do something. You have two basic actions after a halt:
1. Continue, by typing the command `continue`.
2. Start over, by typing the commands `deposit pc 20` and `continue`.

To control MACRO at a finer level, you can optionally change the test accumulator (TAC) by typing the command `deposit tac NNNNNN` where NNNNNN is an octal number. (Not tested yet.)

## Detailed procedure

All PC values are in octal, as SIMH prints them (so they are one greater than the address that halted).

### Load MACRO

Use these SIMH commands to load MACRO. It starts, then stops ready for pass 1.
```
set cpu 8k,tx0ext,readin
attach petr [bin_macroIIA_5-29-61.bin](http://bitsavers.org/bits/MIT/tx-0/macroIIA/bin_macroIIA_5-29-61.bin)
continue
```

### Ready for pass 1 (PC=1527)

Attach your first source code tape and output file and start pass 1.
```
attach petr sourcecode1.bin
attach ptp output.bin
continue
```

(At this point one would read in binary symbol or macro tapes. Not tested yet.)

(Start over not tested yet.)

### Errors during pass 1 (PC=????)

See the "Error format" and "Error types" sections for details.

### After pass 1 (PC=1477)

To run pass 1 on the next source tape:
```
attach petr sourcecode2.bin
deposit pc 20
continue
```
Repeat this step for all source tapes after the first one.

To run pass 2 on the first source tape:
```
attach petr sourcecode1.bin
continue
```

If you're only assembling one source tape, you can rewind it and run pass 2:
```
deposit petr pos 0
continue
```

### Errors during pass 2 (PC=????)

See the "Error format" and "Error types" sections for details.

### After pass 2 (PC=1445)

To run pass 2 on the next source tape:
```
attach petr sourcecode2.bin
deposit pc 20
continue
```
Repeat this step for all source tapes after the first one.

To punch the jump block on the output tape:
```
continue
```

### After punching the jump block (PC=1472)

To finish:
```
detach ptp
quit
```

To erase all symbol and macro definitions and start pass 1 on new sources:
```
attach petr moresourcecode1.bin
attach ptp moreoutput.bin
continue
```

To start pass 1 on new sources without erasing symbols and macro definitions:
```
attach petr moresourcecode1.bin
attach ptp moreoutput.bin
deposit pc 20
continue
```

## Error format

MACRO error messages contain four or five columns:
1. Three letters giving the type of error.
2. The octal address within your program.
3. The symbol+offset address within your program.
4. The last pseudo-instruction read from your source code.
5. If a symbol caused the error, the symbol.

## Error messages

TO DO

## Predefined symbols

Name | Value
:--- | :----
sto | 0
slr | 100000
add | 200000
llr | 300000
trn | 400000
tra | 500000
opr | 600000
cry | 600012
lpd | 600022
cyl | 600031
lad | 600032
com | 600040
amz | 600051
lcd | 600072
pen | 600100
orl | 600105
ora | 600125
lro | 600200
alr | 600201
ala | 600221
alc | 600261
anl | 600305
ana | 600325
shr | 600400
cyr | 600600
bsr | 604000
rds | 604004
rew | 604010
wrs | 604014
cpf | 607000
spf | 607001
cpy | 620000
dis | 622000
dsa | 622021
dsc | 622061
prt | 624000
pna | 624021
pnc | 624061
pnt | 624600
p6a | 626021
p6h | 626600
p7a | 627021
p7h | 627600
hlt | 630000
clr | 640000
cll | 700000
cla | 740000
tac | 740004
lal | 740012
lac | 740022
tbr | 740023
clc | 740040
lcc | 740062
laz | 740072
cal | 740200
rpf | 746020
ios | 760000
r1c | 761000
r1r | 761600
r3c | 763000
p6s | 766000

## Documentation

Bitsavers.org does not have the main MACRO II documentation (M-5001-5 and M-5001-13), but these documents cover MACRO II for the TX-0, MACRO III for the TX-0, and MACRO III for the PDP-1:

  - [Introduction to MACRO II](http://bitsavers.org/pdf/mit/tx-0/memos/M-5001-14_MACRO_II_Nov59.pdf)
  - [MACRO IIA source code and binary tape](http://bitsavers.org/bits/MIT/tx-0/macroIIA/)
  - The standard TX-0 macros from [1960](http://bitsavers.org/pdf/mit/tx-0/memos/M-5001-19_macros_Apr60.pdf) and [1961](http://bitsavers.org/pdf/mit/tx-0/memos/M-5001-19-1_macros_Aug61.pdf)
  - [Preliminary Operating Instructions for MACRO III](http://bitsavers.org/pdf/mit/tx-0/memos/M-5001-35_MACROIII_Jul61.pdf)
  - [MACRO Assembly Program for PDP-1](http://bitsavers.org/pdf/dec/pdp1/PDP-1_Macro.pdf)
  - [MACRO Assembly Program Internal Operations Manual](http://bitsavers.org/pdf/dec/pdp1/F36P_PDP1_Macro_Internals.pdf)
