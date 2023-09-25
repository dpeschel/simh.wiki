We have a large collection of TX-0 documents, source code paper tapes, and executable paper tapes. The TX-0 hardware evolved over several years and each program requires a specific version of the hardware.

The TX-0 simulator has been tested with a few demonstration programs. I am testing it with the [MACRO IIA](http://bitsavers.org/bits/MIT/tx-0/macroIIA/) and [MACRO III](http://bitsavers.org/bits/MIT/tx-0/macroIII/) assemblers and the [MicroFlit](http://bitsavers.org/bits/MIT/tx-0/microFlit/), [MicroFlit II](http://bitsavers.org/bits/MIT/tx-0/microFlitII/), and [MicroFlit 2S](http://bitsavers.org/bits/MIT/tx-0/microflit_2S/) debuggers, fixing obvious simulator bugs, and trying to determine the exact hardware behavior that each program requires.

## Instruction set

### As documented in [6M-4789-1](http://bitsavers.org/pdf/mit/tx-0/6M-4789-1_TX0_funcDescr.pdf)

The original instruction set at Lincoln Laboratory and then at MIT. Memo dated October 3, 1958. I have not found whether any programs use this.

The simulator can use this version of the instruction set.

### As documented in [M-5001-27](http://bitsavers.org/pdf/mit/tx-0/memos/M-5001-27_Jul60.pdf)

By July 1, 1960, MIT had added `slr`, `llr`, and `tra` opcodes. They extended the operate bits by adding `ex0` through `ex7` and `anl` and `orl` bit combinations.

The original instruction set allowed one to start an I/O operation without the `ios` bit, continuing one's program while the I/O happened. The bit that caused `ios` now selects `ex0` through `ex7`. I believe this version of the instruction set, and all later versions, automatically waited for I/O -- except for the magnetic tape operations which are not currently emulated.

The simulator can't yet use this version of the instruction set.

### As documented in [M-5001-27-4](http://bitsavers.org/pdf/mit/tx-0/memos/M-5001-27-4_TX-0_Inst_Sep66.pdf)

The documentation includes a few proposals for hardware extensions. By September 1960, the proposals stabilized in [Programming for the Magnetic Tape System](http://bitsavers.org/pdf/mit/tx-0/memos/M-5001-28_MagtapePgmg_Jul60.pdf), [The Future TX-0 Instruction Code](http://bitsavers.org/pdf/mit/tx-0/memos/M-5001-29_future_TX0_instr.pdf), and [a letter to programmers about the changes](http://bitsavers.org/pdf/mit/tx-0/memos/M-5001-29_NewInstrs_Sep60.pdf).

However those memos describe the proposed changes. It's probably safer to use the M-5001-27 series describing the actual state of the hardware. M-5001-27-4 dated September 13, 1966 is the final description of the instruction set.

The simulator can use roughly this version of the instruction set, except for certain I/O operations.

## Memory

At Lincoln Laboratory, the TX-0 had 64K words of memory.

At MIT, the TX-0 had 4K of memory and then 8K. The programs I am looking at require 8K.

## Keyboard input

[6M-4789-1](http://bitsavers.org/pdf/mit/tx-0/6M-4789-1_TX0_funcDescr.pdf) says keyboard input sets bit 0 of the live register (to 1) and bits 2, 5, 8, 11, 14, and 17 (to the character code). But MicroFlit's list of characters clearly uses bits 0 through 6. I am not sure when this changed. Note that TX-0 bits are numbered from most significant to least significant.

The user could type at any time, changing the contents of the live register. When the program was not waiting for a character, typing could corrupt a program's computation. MIT proposed a `typ` instruction to get keyboard input in a totally different way. I have not found any details, or programs that use it. Possibly it was never implemented.