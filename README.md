# Simple-assembler-ISA-emulato

A 16-bit custom Instruction Set Architecture (RISC-16) built from scratch in Python. The project implements a two-pass assembler (assembler.py) that compiles human-readable .asm code into 16-bit binary machine words, paired with a cycle-accurate CPU emulator (emulator.py) featuring full register and memory state inspection.


Prerequisites

• Python 3.10+ (no external libraries required)

1. Assemble an .asm File into Binary as follows 

bash
# Windows
py assembler.py test1.asm

# macOS / Linux
python3 assembler.py test1.asm

This outputs the resolved symbol table, prints a binary/hex instruction breakdown, and saves test1.bin.

2. Run the Binary in the Emulator as follows 


# Windows
py emulator.py test1.bin

# macOS / Linux
python3 emulator.py test1.bin
Use code with caution.
(Tip: To trace register changes after every clock cycle, set trace=True inside emulator.py.)

Sample Emulator Output

text
================================================================
Cycle: 18   | PC: 11  (0x000B) | Z: 0 | Halted: True
----------------------------------------------------------------
Registers:
 R0: 0x0000 | dec: 0     | signed: 0       R1: 0x0009 | dec: 9     | signed: 9     
 R2: 0x0000 | dec: 0     | signed: 0       R3: 0x000F | dec: 15    | signed: 15    
 R4: 0x000F | dec: 15    | signed: 15      R5: 0x0005 | dec: 5     | signed: 5     
 R6: 0x0000 | dec: 0     | signed: 0       R7: 0x0001 | dec: 1     | signed: 1     
----------------------------------------------------------------
Memory (first 32 words, 8 per row):
  0x00 (0  ): 4800 4A05 4C03 4E01 06C0 0928 1D87 A1FB
  0x08 (8  ): 6020 5600 B000 0000 0000 0000 0000 0000
  0x10 (16 ): 000F 0000 0000 0000 0000 0000 0000 0000
  0x18 (24 ): 0000 0000 0000 0000 0000 0000 0000 0000
================================================================


RISC-16 Architecture Specification

• Word Size: 16-bit fixed-width instructions and 16-bit data words (0x0000–0xFFFF).
• Memory Model: 256 words of unified RAM (0x00–0xFF).
• Registers: 8 general-purpose 16-bit registers (R0–R7), with R0 hardwired to 0 (writes to R0 are ignored).
• Status Flag: 1-bit Zero flag (Z), set to 1 when a register write stores 0 (excluding JAL).
• Safety Guard: Built-in cycle limiter (max_cycles) prevents infinite loops from hanging execution.

1. Instruction Encoding Formats (6 Types)


Format	Bit Layout ([15:0])	Description
R-Type
	[Opcode:4][Rd:3][Rs1:3][Rs2:3][000:3]	Register-to-register ALU operations
I-Type
	[Opcode:4][Rd:3][Rs1:3][Imm6:6]	Immediate arithmetic & memory load
S-Type
	[Opcode:4][Imm6[5:3]:3][Rs1:3][Rs2:3][Imm6[2:0]:3]	Memory store (split 6-bit signed offset)
B-Type
	[Opcode:4][Imm6[5:3]:3][Rs1:3][Rs2:3][Imm6[2:0]:3]	Conditional branch (PC-relative offset)
U-Type
	[Opcode:4][Rd:3][Imm9:9]	Load upper 9-bit immediate
J-Type
	[Opcode:4][Rd:3][Imm9:9]	Unconditional jump-and-link & halt



2. Instruction Set / Opcode Table (0000–1011)


Opcode	Mnemonic	Format	Syntax	RTL Operation
0000
	ADD	R-Type	ADD Rd, Rs1, Rs2	Rd = (Rs1 + Rs2) & 0xFFFF
0001
	SUB	R-Type	SUB Rd, Rs1, Rs2	Rd = (Rs1 - Rs2) & 0xFFFF
0010
	AND	R-Type	AND Rd, Rs1, Rs2	Rd = Rs1 & Rs2
0011
	OR	R-Type	OR Rd, Rs1, Rs2	Rd = Rs1 | Rs2
0100
	ADDI	I-Type	ADDI Rd, Rs1, Imm6	Rd = (Rs1 + sext(Imm6)) & 0xFFFF
0101
	LW	I-Type	LW Rd, Imm6(Rs1)	Rd = MEM[Rs1 + sext(Imm6)]
0110
	SW	S-Type	SW Rs2, Imm6(Rs1)	MEM[Rs1 + sext(Imm6)] = Rs2
0111
	BEQ	B-Type	BEQ Rs1, Rs2, Label	If (Rs1 == Rs2) PC = (PC + 1) + sext(Imm6)
1000
	BNE	B-Type	BNE Rs1, Rs2, Label	If (Rs1 != Rs2) PC = (PC + 1) + sext(Imm6)
1001
	LUI	U-Type	LUI Rd, Imm9	Rd = (Imm9 << 7) & 0xFFFF
1010
	JAL	J-Type	JAL Rd, Label	Rd = PC + 1; PC = (PC + 1) + sext(Imm9)
1011
	HLT	J-Type	HLT	Halt CPU execution



3. Register Encoding Table (R0–R7)


#Register	Binary	Alias	Role / Convention
R0
	000	zero	Hardwired to 0 (reads as 0; writes ignored)
R1
	001	ra	Return address (default target for JAL)
R2
	010	sp	Base memory / stack pointer
R3–R4
	011–100	a0–a1	Function arguments / return values
R5–R7
	101–111	t0–s0	Temporary and loop counter registers



Contributors

• Anesu Ziduche: ISA Design & Two-Pass Assembler (assembler.py, test programs)
• Idris Mohammed: CPU Emulator & State Visualizer (emulator.py)
