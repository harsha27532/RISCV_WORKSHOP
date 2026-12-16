<div align="center">RISC-V WORKSHOP
DAY 02 · APPLICATION BINARY INTERFACE & HARDWARE VERIFICATION
<p>
  <img src="https://img.shields.io/badge/Architecture-RISC--V-2563eb?style=for-the-badge" alt="RISC-V" />
  <img src="https://img.shields.io/badge/ABI-LP64%20%2F%20ILP32-0f766e?style=for-the-badge" alt="ABI" />
  <img src="https://img.shields.io/badge/Language-C%20%2B%20Assembly-7c3aed?style=for-the-badge" alt="C and Assembly" />
  <img src="https://img.shields.io/badge/Simulation-Spike-0891b2?style=for-the-badge" alt="Spike" />
  <img src="https://img.shields.io/badge/Verification-PicoRV32%20%2B%20Verilog-f59e0b?style=for-the-badge" alt="PicoRV32 and Verilog" />
</p></div><table>
  <tr>
    <th align="center">WORKSHOP ENVIRONMENT</th>
    <th align="center">SOFTWARE INTERFACE</th>
    <th align="center">PROCESSOR / SIMULATOR</th>
    <th align="center">VERIFICATION RESULT</th>
  </tr>
  <tr>
    <td align="center">Ubuntu · VirtualBox</td>
    <td align="center">RISC-V ABI</td>
    <td align="center">PicoRV32 · Spike</td>
    <td align="center">Summation = 45</td>
  </tr>
</table>Overview
Day 2 focuses on understanding the Application Binary Interface
(ABI), RISC-V register conventions, memory organisation, assembly
programming and hardware verification using the PicoRV32 processor.

The practical exercises demonstrate communication between C and
assembly programs and the process of executing firmware on a
RISC-V processor using RTL simulation.
Tools & Development Environment
- Ubuntu Linux
- Oracle VM VirtualBox
- RISC-V GNU Compiler Toolchain
- Spike ISA Simulator
- Proxy Kernel (PK)
- RISC-V Objdump
- PicoRV32 Processor
- Icarus Verilog
- Vim Editor
- Python 3
Contents
- RV-D2SK1 — ABI Fundamentals & Memory Organisation
- RV-D2SK2 — C and Assembly Integration: Practical Lab
- RV-D2SK3 — Hardware Verification with PicoRV32
- Results & Practical Observations
- Author
<a id="sk1"></a>
RV-D2SK1 — ABI Fundamentals & Memory Organisation
RV-D2SK1-L1 — Understanding the Application Binary Interface
An Application Binary Interface (ABI) defines the conventions
that allow independently compiled software components to
communicate at the binary level.

It specifies how arguments are passed, return values are
received, registers are preserved and memory is organised.
Core Responsibilities of the ABI
- Register allocation conventions
- Function calling conventions
- Argument passing
- Return value handling
- Stack management
- Data representation
- Memory alignment
How Software Reaches the Processor
```mermaid
flowchart TD
    A[Application Program] --> B[C Language]
    B --> C[Compiler]
    C --> D[Assembly Language]
    D --> E[Assembler]
    E --> F[Machine Code]
    F --> G[RISC-V Processor]
    H[Application Binary Interface] -.-> C
    H -.-> D
    I[Instruction Set Architecture] -.-> F
    I -.-> G

    style A fill:#0F172A,color:#FFFFFF
    style B fill:#1E3A8A,color:#FFFFFF
    style C fill:#0369A1,color:#FFFFFF
    style D fill:#0F766E,color:#FFFFFF
    style E fill:#0369A1,color:#FFFFFF
    style F fill:#0F766E,color:#FFFFFF
    style G fill:#14532D,color:#FFFFFF
    style H fill:#7C3AED,color:#FFFFFF
    style I fill:#B45309,color:#FFFFFF
```
ISA vs ABI: Key Differences
Parameter	ISA	ABI
Full Form	Instruction Set Architecture	Application Binary Interface
Purpose	Defines processor instructions	Defines binary-level software conventions
Focus	Instruction execution	Software compatibility
Includes	Opcodes, registers and instruction formats	Calling conventions and data layout
Examples	RV32I, RV64I	ILP32, LP64
RV-D2SK1-L2 — Memory Layout & Double-Word Allocation
RISC-V uses byte-addressable memory, where each memory
address identifies a single byte.
Data Type Sizes
Data Type	Size in Bits	Size in Bytes
Byte	8	1
Half Word	16	2
Word	32	4
Double Word	64	8
Double-Word Memory Layout
A double word occupies eight consecutive memory locations.
Memory Address	Data
0x1000	Byte 0
0x1001	Byte 1
0x1002	Byte 2
0x1003	Byte 3
0x1004	Byte 4
0x1005	Byte 5
0x1006	Byte 6
0x1007	Byte 7
Understanding Little-Endian Byte Order
Consider the 32-bit hexadecimal value 0x12345678.
Address	Stored Value
0x1000	0x78
0x1001	0x56
0x1002	0x34
0x1003	0x12
In little-endian representation, the least significant
byte is stored at the lowest memory address.
RV-D2SK1-L3 — Working with Load, Arithmetic & Store Instructions
RISC-V follows a load-store architecture in which arithmetic
operations are performed using registers.
Memory Load Operations
Instruction	Description
LB	Load Byte
LH	Load Half Word
LW	Load Word
LD	Load Double Word on RV64
LBU	Load Byte Unsigned
LHU	Load Half Word Unsigned
LWU	Load Word Unsigned on RV64
Memory Store Operations
Instruction	Description
SB	Store Byte
SH	Store Half Word
SW	Store Word
SD	Store Double Word on RV64
Worked Example: Adding Two Numbers
ld x5, 0(x10)
ld x6, 8(x10)
add x7, x5, x6
sd x7, 16(x10)
Instruction Breakdown
Instruction	Operation
ld x5, 0(x10)	Loads the first double word
ld x6, 8(x10)	Loads the second double word
add x7, x5, x6	Adds both register values
sd x7, 16(x10)	Stores the result in memory
Visualising the Load–Add–Store Cycle
```mermaid
flowchart TD
    A[Memory] --> B[Load First Operand]
    A --> C[Load Second Operand]
    B --> D[Register x5]
    C --> E[Register x6]
    D --> F[ALU Addition]
    E --> F
    F --> G[Register x7]
    G --> H[Store Result]
    H --> I[Memory]

    style A fill:#0F172A,color:#FFFFFF
    style B fill:#0369A1,color:#FFFFFF
    style C fill:#0369A1,color:#FFFFFF
    style D fill:#0F766E,color:#FFFFFF
    style E fill:#0F766E,color:#FFFFFF
    style F fill:#7C3AED,color:#FFFFFF
    style G fill:#0F766E,color:#FFFFFF
    style H fill:#0369A1,color:#FFFFFF
    style I fill:#14532D,color:#FFFFFF
```
RV-D2SK1-L4 — RISC-V Register Map & ABI Conventions
The standard RV32I and RV64I architectures contain 32
general-purpose integer registers.

Each register has an architectural name and an ABI name.
Register Reference
Register	ABI Name	Description
x0	zero	Hardwired Zero
x1	ra	Return Address
x2	sp	Stack Pointer
x3	gp	Global Pointer
x4	tp	Thread Pointer
x5	t0	Temporary Register
x6	t1	Temporary Register
x7	t2	Temporary Register
x8	s0/fp	Saved Register / Frame Pointer
x9	s1	Saved Register
x10	a0	Argument / Return Value
x11	a1	Argument / Return Value
x12	a2	Argument Register
x13	a3	Argument Register
x14	a4	Argument Register
x15	a5	Argument Register
x16	a6	Argument Register
x17	a7	Argument Register
x18	s2	Saved Register
x19	s3	Saved Register
x20	s4	Saved Register
x21	s5	Saved Register
x22	s6	Saved Register
x23	s7	Saved Register
x24	s8	Saved Register
x25	s9	Saved Register
x26	s10	Saved Register
x27	s11	Saved Register
x28	t3	Temporary Register
x29	t4	Temporary Register
x30	t5	Temporary Register
x31	t6	Temporary Register
Caller-Saved Register Set
- ra
- t0–t6
- a0–a7
The calling function must preserve any values in these
registers that it needs after a function call.
Callee-Saved Register Set
- s0–s11
- sp
A called function must restore these registers before returning
if it modifies them.
<a id="sk2"></a>
RV-D2SK2 — C and Assembly Integration: Practical Lab
RV-D2SK2-L1 — Building a Custom Sum-from-1-to-N Program
Objective
To calculate the sum of integers from 1 to 9 using a C program
and a custom RISC-V assembly function.
Verifying the Expected Sum Mathematically
\[
Sum = \frac{N(N+1)}{2}
\]
For N = 9,
\[
Sum = \frac{9(9+1)}{2}
\]
\[
Sum = 45
\]
C Source File — 1to9_custom.c
#include <stdio.h>

extern int load(int x, int y);

int main()
{
    int result = 0;
    int count = 9;

    result = load(0x0, count + 1);

    printf("Sum of number from 1 to %d is %d\n",
           count, result);

    return 0;
}
Instruction Breakdown
- extern declares an externally defined assembly function.
- count stores the upper limit of the summation.
- load() calls the assembly function.
- a0 receives the first argument.
- a1 receives the second argument.
- The calculated result is returned through a0.
RV-D2SK2-L2 — Implementing the Summation Routine in Assembly
Assembly Source File — load.S
.section .text
.global load

load:
    add a4, a0, zero
    add a2, a0, a1
    add a3, a0, zero

loop:
    add a4, a3, a4
    addi a3, a3, 1
    blt a3, a2, loop

    add a0, a4, zero
    ret
Instruction Breakdown of Assembly Instructions
Instruction	Description
add a4, a0, zero	Initialises the accumulator
add a2, a0, a1	Determines the loop limit
add a3, a0, zero	Initialises the counter
add a4, a3, a4	Adds the counter to the accumulator
addi a3, a3, 1	Increments the counter
blt a3, a2, loop	Repeats while the counter is below the limit
add a0, a4, zero	Transfers the result to a0
ret	Returns control to the calling function
Summation Algorithm Flow
```mermaid
flowchart TD
    A([Start]) --> B[Initialise Count = 9]
    B --> C["Call load with 0 and 10"]
    C --> D[Initialise Sum = 0]
    D --> E[Initialise Counter = 0]
    E --> F[Sum = Sum + Counter]
    F --> G[Counter = Counter + 1]
    G --> H{Counter less than 10?}
    H -->|Yes| F
    H -->|No| I[Return Sum through a0]
    I --> J[Display Result = 45]
    J --> K([End])

    style A fill:#14532D,color:#FFFFFF
    style B fill:#1E3A8A,color:#FFFFFF
    style C fill:#0369A1,color:#FFFFFF
    style D fill:#0F766E,color:#FFFFFF
    style E fill:#0F766E,color:#FFFFFF
    style F fill:#7C3AED,color:#FFFFFF
    style G fill:#0369A1,color:#FFFFFF
    style H fill:#B45309,color:#FFFFFF
    style I fill:#0F766E,color:#FFFFFF
    style J fill:#14532D,color:#FFFFFF
    style K fill:#14532D,color:#FFFFFF
```
Step-by-Step Iteration Results
Iteration	Counter	Accumulated Sum
1	0	0
2	1	1
3	2	3
4	3	6
5	4	10
6	5	15
7	6	21
8	7	28
9	8	36
10	9	45
RV-D2SK2-L3 — Analysing the C-to-Assembly Function Call
The C program communicates with the assembly function using
RISC-V ABI conventions.
result = load(0x0, count + 1);
Register Usage During the Function Call
Register	Initial Value	Purpose
a0	0	First argument
a1	10	Second argument
a2	10	Loop limit after initialisation
a3	0	Loop counter
a4	0	Accumulator
Visualising the Function Call Sequence
```mermaid
flowchart TD
    A[C Main Function] --> B[Pass Arguments]
    B --> C[a0 = 0]
    B --> D[a1 = 10]
    C --> E[Assembly Function load]
    D --> E
    E --> F[Execute Addition Loop]
    F --> G[a0 = 45]
    G --> H[Return to Main]
    H --> I[Print Result]

    style A fill:#0F172A,color:#FFFFFF
    style B fill:#0369A1,color:#FFFFFF
    style C fill:#0F766E,color:#FFFFFF
    style D fill:#0F766E,color:#FFFFFF
    style E fill:#7C3AED,color:#FFFFFF
    style F fill:#0369A1,color:#FFFFFF
    style G fill:#14532D,color:#FFFFFF
    style H fill:#1E3A8A,color:#FFFFFF
    style I fill:#14532D,color:#FFFFFF
```
RV-D2SK2-L4 — Building the Program with the RISC-V GNU Toolchain
Cross-Compilation Command
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o 1to9_custom.o 1to9_custom.c load.S
Understanding the Compiler Flags
Option	Description
-Ofast	Enables aggressive compiler optimisation
-mabi=lp64	Specifies the 64-bit ABI
-march=rv64i	Selects the RV64I architecture
-o	Specifies the output filename
1to9_custom.c	C source file
load.S	Assembly source file
Inspecting the Generated Files
ls -ltr
RV-D2SK2-L5 — Running the Program in Spike
Spike is a RISC-V Instruction Set Simulator used to execute
and debug RISC-V programs.
Spike Execution Command
spike pk 1to9_custom.o
Program Output
Sum of number from 1 to 9 is 45
RV-D2SK2-L6 — Inspecting Machine Code with Objdump
Command
riscv64-unknown-elf-objdump -d 1to9_custom.o | less
Main Function: Disassembled Instructions
00000000000100b0 <main>:

100b0: addi sp,sp,-16
100b4: li   a1,10
100b8: li   a0,0
100bc: sd   ra,8(sp)
100c0: jal  ra,101bc <load>
100c4: mv   a2,a0
100c8: lui  a0,0x21
100cc: li   a1,9
100d0: addi a0,a0,416
100d4: jal  ra,10434 <printf>
100d8: ld   ra,8(sp)
100dc: li   a0,0
100e0: addi sp,sp,16
100e4: ret
Figure 1 — Main Function Disassembly
<img width="1366" height="655" alt="image" src="https://github.com/user-attachments/assets/c5486d77-0d98-4aab-a5f9-ee39f0bb723f" />
<img width="1366" height="655" alt="image" src="https://github.com/user-attachments/assets/93877195-f0d6-407b-a46b-676d4897a916" />

Key Instructions Identified

Instruction	Operation
ADDI	Add Immediate
LI	Load Immediate
SD	Store Double Word
JAL	Jump and Link
MV	Move Register Value
LUI	Load Upper Immediate
LD	Load Double Word
RET	Return from Function
Observation
The disassembled program demonstrates argument passing,
stack allocation, function calls and return value handling.

The instruction jal ra,101bc <load> transfers control
to the custom assembly function.

After the function returns, mv a2,a0 transfers the
calculated sum into the argument register used by printf.
RV-D2SK2-L7 — Examining Register Values During Execution
Launching Spike Debug Mode
spike -d pk 1to9_custom.o
Useful Debugger Commands
until pc 0 0x100c0
reg 0 a0
reg 0 a1
until pc 0 0x100c4
reg 0 a0
Register Values Before and After the Function Call
Register	Decimal	Hexadecimal
a0 before function call	0	0x00
a1 before function call	10	0x0A
a0 after function return	45	0x2D
The instruction addresses correspond to the executable
shown in the disassembly screenshot.
<a id="sk3"></a>
RV-D2SK3 — Hardware Verification with PicoRV32
RV-D2SK3-L1 — Fundamentals of Hardware Verification
Hardware verification ensures that a processor implementation
behaves according to its intended functionality.

In this lab, the PicoRV32 processor is used to study the
execution of a RISC-V program through RTL simulation.
End-to-End RTL Verification Flow
```mermaid
flowchart TD
    A[C Program] --> C[RISC-V GCC Compiler]
    B[Assembly Program] --> C
    C --> D[Object Files]
    D --> E[Linker]
    F[Linker Script] --> E
    E --> G[ELF Executable]
    G --> H[Verilog HEX Conversion]
    H --> I[32-bit Firmware]
    I --> J[Memory Initialisation]
    K[PicoRV32 RTL] --> L[Icarus Verilog]
    M[Verilog Testbench] --> L
    J --> N[VVP Simulation]
    L --> N
    N --> O[Output Verification]

    style A fill:#1E3A8A,color:#FFFFFF
    style B fill:#1E3A8A,color:#FFFFFF
    style C fill:#0369A1,color:#FFFFFF
    style D fill:#0F766E,color:#FFFFFF
    style E fill:#7C3AED,color:#FFFFFF
    style F fill:#7C3AED,color:#FFFFFF
    style G fill:#0369A1,color:#FFFFFF
    style H fill:#0F766E,color:#FFFFFF
    style I fill:#0F766E,color:#FFFFFF
    style J fill:#B45309,color:#FFFFFF
    style K fill:#1E3A8A,color:#FFFFFF
    style L fill:#0369A1,color:#FFFFFF
    style M fill:#1E3A8A,color:#FFFFFF
    style N fill:#7C3AED,color:#FFFFFF
    style O fill:#14532D,color:#FFFFFF
```
RV-D2SK3-L2 — Navigating the Workshop Lab Files
Commands
cd ~/riscv_workshop_collaterals/labs
ls -ltr
Files in the Verification Workflow
File Name	Description
1to9_custom.c	Main C program
load.S	Custom assembly function
picorv32.v	RISC-V processor RTL
testbench.v	Verilog testbench
rv32im.sh	Compilation and simulation script
syscalls.c	System call implementations
start.S	Startup assembly code
riscv.ld	Firmware linker script
start.ld	Startup linker script
hex8tohex32.py	Hexadecimal conversion script
firmware.hex	Byte-oriented firmware
firmware32.hex	Word-oriented firmware
RV-D2SK3-L3 — Exploring the PicoRV32 Processor Core
PicoRV32 is a compact and configurable RISC-V processor
core implemented in Verilog.

It supports different processor configurations and is
suitable for embedded systems and hardware implementation
experiments.
Features
- 32-bit RISC-V architecture
- Configurable processor parameters
- Optional compressed instruction support
- Optional multiplication and division support
- Configurable interrupt handling
- Native memory interface
Viewing the Processor RTL
vim picorv32.v
Figure 2 — PicoRV32 RTL Source
<img width="1366" height="655" alt="image" src="https://github.com/user-attachments/assets/ab94def2-59f3-49ba-b129-a11ac4ee2bed" />
Processor Configuration
parameter [0:0] ENABLE_FAST_MUL = 0,
parameter [0:0] ENABLE_DIV = 0,
parameter [0:0] ENABLE_IRQ = 0,
parameter [0:0] ENABLE_IRQ_QREGS = 1,
parameter [0:0] ENABLE_IRQ_TIMER = 1,
parameter [0:0] ENABLE_TRACE = 0,
parameter [0:0] REGS_INIT_ZERO = 0,
parameter [31:0] MASKED_IRQ = 32'h0000_0000,
parameter [31:0] LATCHED_IRQ = 32'hffff_ffff,
parameter [31:0] PROGADDR_RESET = 32'h0000_0000,
parameter [31:0] PROGADDR_IRQ = 32'h0000_0010,
parameter [31:0] STACKADDR = 32'hffff_ffff
Configuration Parameter Reference
Parameter	Function
ENABLE_FAST_MUL	Enables fast multiplication
ENABLE_DIV	Enables division support
ENABLE_IRQ	Enables interrupt handling
ENABLE_TRACE	Enables execution tracing
REGS_INIT_ZERO	Controls register initialisation
PROGADDR_RESET	Specifies the reset address
PROGADDR_IRQ	Specifies the interrupt handler address
STACKADDR	Configures stack pointer initialisation
Figure 3 — PicoRV32 Configuration
<img width="1366" height="655" alt="image" src="https://github.com/user-attachments/assets/00b5a765-5f41-441f-a715-f77ac6b28143" />
RV-D2SK3-L4 — Inspecting Internal Processor Registers
The internal register file stores operands, intermediate
results and function return values during program execution.

The following RTL statements expose internal registers
for debugging.
wire [31:0] dbg_reg_x8  = cpuregs[8];
wire [31:0] dbg_reg_x9  = cpuregs[9];
wire [31:0] dbg_reg_x10 = cpuregs[10];
wire [31:0] dbg_reg_x11 = cpuregs[11];
wire [31:0] dbg_reg_x12 = cpuregs[12];
wire [31:0] dbg_reg_x13 = cpuregs[13];
wire [31:0] dbg_reg_x14 = cpuregs[14];
wire [31:0] dbg_reg_x15 = cpuregs[15];
wire [31:0] dbg_reg_x16 = cpuregs[16];
wire [31:0] dbg_reg_x17 = cpuregs[17];
Figure 4 — Internal Debug Register Signals
<img width="1366" height="655" alt="image" src="https://github.com/user-attachments/assets/b131ba91-77e5-49d1-b457-6948c9221ddf" />
Register Signals Used by the Summation Program
Debug Signal	ABI Name	Purpose
dbg_reg_x10	a0	First argument and return value
dbg_reg_x11	a1	Second argument
dbg_reg_x12	a2	Loop limit
dbg_reg_x13	a3	Loop counter
dbg_reg_x14	a4	Accumulator
Observation
Monitoring these registers during simulation helps in
understanding the relationship between assembly instructions
and the internal hardware implementation.
RV-D2SK3-L5 — Exploring the Verilog Testbench
A testbench provides a simulation environment for verifying
the processor by generating clock and reset signals and
modelling memory interactions.
Viewing the Testbench Source
vim testbench.v
Clock and Reset Signal Generation
`timescale 1 ns / 1 ps
`undef VERBOSE_MEM
`undef WRITE_VCD
`undef MEM8BIT

module testbench;

    reg clk = 1;
    reg resetn = 0;
    wire trap;

    always #5 clk = ~clk;

    initial begin
        repeat (100) @(posedge clk);
        resetn <= 1;
    end
Figure 5 — Clock and Reset Logic
<img width="1366" height="655" alt="image" src="https://github.com/user-attachments/assets/033df0c2-199e-4f75-854d-66becf1ead92" />
Deriving the Clock Frequency
The clock toggles every 5 ns.
\[
T = 5ns + 5ns = 10ns
\]
\[
f = \frac{1}{T}
\]
\[
f = \frac{1}{10 \times 10^{-9}}
\]
\[
f = 100MHz
\]
The processor remains in reset for 100 rising clock edges.
Memory Interface
wire mem_valid;
wire mem_instr;
reg mem_ready;

wire [31:0] mem_addr;
wire [31:0] mem_wdata;
wire [3:0] mem_wstrb;
reg [31:0] mem_rdata;
Connecting the PicoRV32 Core
picorv32 #(
    .COMPRESSED_ISA(1)
) uut (
    .clk(clk),
    .resetn(resetn),
    .trap(trap),
    .mem_valid(mem_valid),
    .mem_instr(mem_instr),
    .mem_ready(mem_ready),
    .mem_addr(mem_addr),
    .mem_wdata(mem_wdata),
    .mem_wstrb(mem_wstrb),
    .mem_rdata(mem_rdata)
);
Figure 6 — Testbench and Processor Connection
<img width="1366" height="655" alt="image" src="https://github.com/user-attachments/assets/87d07dc3-1040-49fd-8ea4-956b1b8267dd" />
Testbench Signal Reference
Signal	Description
clk	Clock signal
resetn	Active-low reset
trap	Processor trap indication
mem_valid	Valid memory request
mem_ready	Memory transaction acknowledgement
mem_instr	Instruction fetch indication
mem_addr	Memory address
mem_wdata	Write data
mem_rdata	Read data
mem_wstrb	Write byte enable signals
RV-D2SK3-L6 — Compiling and Simulating the RV32IM Firmware
The RV32IM build script automates compilation, linking,
firmware generation and RTL simulation.
Inspecting the Build Script
vim rv32im.sh
Step 1 — Compile the C Source
riscv64-unknown-elf-gcc -c -mabi=ilp32 -march=rv32im -o 1to9_custom.o 1to9_custom.c
Step 2 — Compile the Assembly Source
riscv64-unknown-elf-gcc -c -mabi=ilp32 -march=rv32im -o load.o load.S
Step 3 — Build the System Call Support
riscv64-unknown-elf-gcc -c -mabi=ilp32 -march=rv32im -o syscalls.o syscalls.c
Step 4 — Link the Firmware ELF
riscv64-unknown-elf-gcc -mabi=ilp32 -march=rv32im -Wl,--gc-sections -o firmware.elf load.o 1to9_custom.o syscalls.o -T riscv.ld -lstdc++
Step 5 — Build the Startup ELF
riscv64-unknown-elf-gcc -mabi=ilp32 -march=rv32im -nostdlib -o start.elf start.S -T start.ld -lstdc++
Step 6 — Convert ELF Files to Verilog HEX
riscv64-unknown-elf-objcopy -O verilog start.elf start.tmp

riscv64-unknown-elf-objcopy -O verilog firmware.elf firmware.tmp
Step 7 — Combine the Firmware Images
cat start.tmp firmware.tmp > firmware.hex
Step 8 — Reformat 8-bit HEX as 32-bit Words
python3 hex8tohex32.py firmware.hex > firmware32.hex
Step 9 — Compile the RTL Testbench
iverilog -o testbench.vvp testbench.v picorv32.v
Step 10 — Run the RTL Simulation
vvp -N testbench.vvp
Running the Complete Build and Simulation Script
chmod +x rv32im.sh
./rv32im.sh
Compiler and Linker Flag Reference
Flag	Description
-c	Compiles without linking
-mabi=ilp32	Uses the 32-bit ABI
-march=rv32im	Targets the RV32I architecture with the M extension
-nostdlib	Disables standard startup files and libraries
-T	Specifies the linker script
-O verilog	Generates Verilog-compatible hexadecimal data
-Wl,--gc-sections	Removes unused eligible sections during linking
RV-D2SK3-L7 — Inspecting the Generated Firmware HEX Images
Byte-Oriented Firmware: firmware.hex
The firmware.hex file contains machine instructions and
data represented as hexadecimal bytes.
Command
vim firmware.hex
Sample Firmware Data
@00000000
93 00 00 00 13 01 00 00 93 01 00 00 13 02 00 00
93 02 00 00 13 03 00 00 93 03 00 00 13 04 00 00
93 04 00 00 13 05 00 00 93 05 00 00 13 06 00 00
93 06 00 00 13 07 00 00 93 07 00 00 13 08 00 00
📸 Figure 7 – 8-bit Firmware HEX File
<img width="1366" height="655" alt="image" src="https://github.com/user-attachments/assets/7add5699-bc48-4ad2-90e4-a605e4b8a92a" />
Word-Oriented Firmware: firmware32.hex
The firmware32.hex file groups four consecutive bytes
into a single 32-bit word.
Command
vim firmware32.hex
Sample Firmware Data
@00000000
00000093
00000113
00000193
00000213
00000293
00000313
00000393
00000413
00000493
00000513
00000593
00000613
00000693
00000713
00000793
00000813
📸 Figure 8 – 32-bit Firmware HEX File
<img width="1366" height="655" alt="image" src="https://github.com/user-attachments/assets/5de976e0-cb38-453c-848e-5749f93f44b7" />
Comparing the Two Firmware Formats
Feature	firmware.hex	firmware32.hex
Data Width	8 bits	32 bits
Hexadecimal Digits per Value	2	8
Representation	Byte-oriented	Word-oriented
Generation	ObJcopy and concatenation	Python conversion script
Purpose	Initial firmware image	32-bit memory initialisation
From Firmware Bytes to RISC-V Instructions
8-bit Representation	32-bit Representation	Assembly Instruction
93 00 00 00	00000093	addi x1, x0, 0
13 01 00 00	00000113	addi x2, x0, 0
93 01 00 00	00000193	addi x3, x0, 0
13 02 00 00	00000213	addi x4, x0, 0
Observation
The conversion demonstrates how individual bytes are
combined into 32-bit instruction words using little-endian
byte ordering.

The initial instructions shown above initialise processor
registers to zero.
<a id="results"></a>
Results & Practical Observations
Experiment	Result
Mathematical Summation	45
Assembly Algorithm	Expected result of 45
Disassembly	Function calls and argument passing identified
ABI Register Mapping	Register conventions analysed
PicoRV32 RTL	Processor parameters examined
Testbench Analysis	Clock and reset logic examined
Clock Frequency	100 MHz
Firmware Generation	8-bit and 32-bit HEX files examined
Spike Simulation	Expected output is 45
RTL Simulation	Expected output is 45
Key Takeaways
- Understanding the Application Binary Interface.
- Identifying RISC-V register names and their functions.
- Understanding memory allocation and byte ordering.
- Implementing assembly functions within C programs.
- Analysing function calls using disassembly.
- Understanding register-level debugging.
- Exploring the PicoRV32 processor architecture.
- Understanding Verilog testbench design.
- Generating firmware for hardware simulation.
- Understanding the complete software-to-hardware verification flow.
Conclusion
Day 2 provided practical exposure to the interaction between
software and hardware through the RISC-V architecture.

The custom assembly program demonstrated how C functions
communicate with assembly routines through ABI conventions.

The analysis of PicoRV32 RTL, testbench signals and firmware
generation provided a deeper understanding of processor
implementation and hardware verification.

These experiments established a foundation for further
exploration of RISC-V processor design, RTL implementation
and VLSI verification.
