## In decode table

* In description of ADD and SUB flag OV should be AV
* In LD/STR(INDEX)32 and RM should be RN
* The UNIMPL instruction is marked as 16 bit but cannot fit into 16 bits
* The BITR instruction has a 5-bit immediate integer, according to the decode table on page 155, but on page 81, the instruction only takes operands from registers.
* FLOAT, FIX and FABS have some extra bits in the decode table for an "rm" operand
* BL instruction described on pp 80 does not appear in decode table

## Elsewhere

* pp 109: Too many right parentheses in "Operation" section.
* Instruction descriptions contain pseudo-code for each ISA instruction, but do not deal with incrementing COUNTER0 and COUNTER1
* In Appendix A the BITR instruction does not have a section heading, so does not appear in the TOC.
* The DMA transfer example on pp 72 fails to compile with this error: `dma_transfer.s:7: Error: unrecognised instruction `_1d_descr'`

