<div align="center">RISC-V WORKSHOP
DAY 01 · INTRODUCTION TO RISC-V ISA AND GNU COMPILER TOOLCHAIN
<p>
  <img src="https://img.shields.io/badge/ISA-RV64I-2563eb?style=for-the-badge" alt="RV64I" />
  <img src="https://img.shields.io/badge/ABI-LP64-0f766e?style=for-the-badge" alt="LP64 ABI" />
  <img src="https://img.shields.io/badge/Language-C-7c3aed?style=for-the-badge" alt="C Programming" />
  <img src="https://img.shields.io/badge/Toolchain-GNU-f59e0b?style=for-the-badge" alt="GNU Toolchain" />
  <img src="https://img.shields.io/badge/Simulation-Spike-0891b2?style=for-the-badge" alt="Spike Debugging" />
</p></div><table>
  <tr>
    <th align="center">LAB ENVIRONMENT</th>
    <th align="center">TARGET ISA</th>
    <th align="center">GCC RESULT</th>
    <th align="center">STACK ALLOCATION</th>
  </tr>
  <tr>
    <td align="center">Ubuntu · VirtualBox</td>
    <td align="center">RV64I / LP64</td>
    <td align="center">Sum 1–100 = 5050</td>
    <td align="center">32 bytes</td>
  </tr>
</table>Overview
This repository documents my learning and practical implementation during the RISC-V Workshop.

The objective is to understand how high-level programming languages are translated into machine instructions, how RISC-V processors execute these instructions and how simulation tools are used to analyze processor-level operations.
[!NOTE]
The practical sessions were performed using Ubuntu Linux in Oracle VirtualBox.

Tools & Development Environment
- Ubuntu Linux
- Oracle VM VirtualBox
- GNU GCC Compiler
- RISC-V GNU Compiler Toolchain
- Spike RISC-V ISA Simulator
- Proxy Kernel (PK)
- RISC-V Objdump
- Leafpad, Nano and Vim Editors
Contents
- RV-D1SK1 — RISC-V ISA Fundamentals
- RV-D1SK2 — GNU Toolchain: Compilation & Debugging
- RV-D1SK3 — Signed and Unsigned Integer Representation
- Learning Outcomes
- Experiment Results
- Conclusion
- Author
<div align="center">RV-D1SK1 — RISC-V ISA Fundamentals
</div>RV-D1SK1-L1 — Understanding the RISC-V Architecture
RISC-V is an open-standard Instruction Set Architecture (ISA) based on Reduced Instruction Set Computer (RISC) design principles.

An ISA acts as an interface between software and hardware. It defines the instructions, registers and operations supported by a processor.
Key Features
- Open-standard instruction set architecture.
- Simple and modular instruction design.
- Supports 32-bit and 64-bit architectures.
- Extensible instruction set.
- Suitable for embedded systems and general-purpose processors.
- Supports hardware and software development.
Basic Terminology
Term	Description
ISA	Instruction Set Architecture
RISC	Reduced Instruction Set Computer
RV32I	32-bit Base Integer Instruction Set
RV64I	64-bit Base Integer Instruction Set
ABI	Application Binary Interface
GCC	GNU Compiler Collection
RTL	Register Transfer Level
Spike	RISC-V ISA Simulator
RV-D1SK1-L2 — From Source Code to Hardware Execution
Applications written in high-level programming languages must be translated into machine instructions before execution by a processor.
The Software-to-Hardware Pipeline
```mermaid
flowchart TD

    subgraph APP["Application Software / Apps"]
        A["Firefox · Acrobat Reader · VirtualBox<br/>Word · PowerPoint · Excel"]
    end

    subgraph SYS["System Software"]

        OS["Operating System<br/>Windows · Linux · macOS"]

        LANG["High-Level Languages<br/>C · C++ · VB · Java"]

        COMP["Compiler"]

        ASM["Assembly Instructions<br/>Instruction 1, Instruction 2, ..."]

        ASSEMBLER["Assembler"]

        BIN["Binary Machine Code<br/>101000110101"]

        LINK["Linker"]

        EXE["Executable File"]

        LANG --> COMP
        COMP --> ASM
        ASM --> ASSEMBLER
        ASSEMBLER --> BIN
        BIN --> LINK
        LINK --> EXE

        OS --- SERVICES["Handle I/O Operations<br/>Allocate Memory<br/>Low-level System Functions"]

    end

    subgraph HW["Hardware"]
        CPU["RISC-V Processor / Chip"]
    end

    A --> OS
    A --> LANG
    EXE -->|Loaded by OS| CPU
    OS -->|Manages Hardware| CPU

    style APP fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#0c4a6e
    style SYS fill:#e2e8f0,stroke:#475569,stroke-width:2px,color:#0f172a
    style HW fill:#ccfbf1,stroke:#0d9488,stroke-width:2px,color:#134e4a

    classDef software fill:#172554,stroke:#38bdf8,stroke-width:2px,color:#ffffff
    classDef machine fill:#134e4a,stroke:#2dd4bf,stroke-width:2px,color:#ffffff

    class A,OS,LANG,COMP,ASM,ASSEMBLER,LINK,EXE,SERVICES software
    class BIN,CPU machine
```
Application Software, System Software and Hardware
<img width="1670" height="922" alt="Screenshot 2026-12-16 230019" src="https://github.com/user-attachments/assets/f8a0076a-ed99-4e46-b016-9c1f4938d074" />
omponents of the Flow
Component	Function
Application Software	Performs user-specific tasks
System Software	Provides services required by applications
Compiler	Converts high-level source code into assembly
Assembler	Converts assembly into machine code
Linker	Combines object files and libraries
Operating System	Manages memory, I/O and system resources
Hardware	Executes machine instructions
Example — Stopwatch Application
A stopwatch application written in C can be compiled into RISC-V assembly instructions.

The compiler translates the source program into assembly instructions, which are subsequently converted into machine code.
<img width="1525" height="923" alt="Screenshot 2026-12-16 230056" src="https://github.com/user-attachments/assets/ef75d692-8529-4c6c-9d9e-733aed20f335" />
ISA: The Interface Between Software and Hardware
The ISA provides a standard interface between software and processor hardware.

It allows software developers to write programs without requiring knowledge of the internal hardware implementation.
<img width="1653" height="920" alt="Screenshot 2026-12-16 230113" src="https://github.com/user-attachments/assets/28b569cc-7ab3-4486-89a6-da416cd2b03b" />
RTL and Hardware Implementation
RISC-V processors can be implemented using hardware description languages such as Verilog.

The RTL design describes how instructions are decoded and executed.

RTL synthesis converts this description into a gate-level netlist, which can subsequently be physically implemented.
```mermaid
flowchart LR
    A["RISC-V ISA"] --> B["Verilog RTL"]
    B --> C["Synthesis"]
    C --> D["Gate-Level Netlist"]
    D --> E["Physical Design"]
    E --> F["Chip Layout"]

    style A fill:#172554,color:#ffffff
    style B fill:#1e3a8a,color:#ffffff
    style C fill:#0369a1,color:#ffffff
    style D fill:#0e7490,color:#ffffff
    style E fill:#0f766e,color:#ffffff
    style F fill:#065f46,color:#ffffff
```
<img width="1566" height="911" alt="Screenshot 2026-12-16 230139" src="https://github.com/user-attachments/assets/e526a78f-5948-4b6c-8a02-2563b06eec71" />
RV-D1SK1-L3 — Exploring RISC-V Instruction Set Extensions
1. Pseudo Instructions
Pseudo instructions are simplified assembly mnemonics translated into actual RISC-V instructions by the assembler.

They improve code readability and simplify assembly programming.
Pseudo Instruction	Actual Instruction
mv a0, s0	addi a0, s0, 0
li a0, 10	addi a0, x0, 10
ret	jalr x0, 0(ra)
nop	addi x0, x0, 0
<img width="1372" height="897" alt="Screenshot 2026-12-16 230202" src="https://github.com/user-attachments/assets/0e7999d8-0c94-40f2-9566-f9927639ea7d" />
2. RV64I — Base Integer Instructions
RV64I is the 64-bit base integer instruction set architecture.

It contains 32 general-purpose registers, each having a width of 64 bits.
[!IMPORTANT]
Register x0 is permanently hardwired to zero.

Category	Instructions	Purpose
Arithmetic	ADD, SUB, ADDI	Integer arithmetic
Logical	AND, OR, XOR	Logical operations
Shift	SLL, SRL, SRA	Bit shifting
Load	LW, LD	Load data from memory
Store	SW, SD	Store data into memory
Branch	BEQ, BNE	Conditional branching
Jump	JAL, JALR	Control transfer
Immediate	LUI, AUIPC	Constant and address calculation
<img width="1310" height="915" alt="Screenshot 2026-12-16 230216" src="https://github.com/user-attachments/assets/55cb4bb8-74e3-4405-a22b-f685ea0630a2" />
3. RV64M — Multiplication and Division Extension
The M extension provides additional instructions for integer multiplication, division and remainder operations.
Instruction	Description
MUL	Integer multiplication
MULH	Signed high-half multiplication
MULHU	Unsigned high-half multiplication
DIV	Signed division
DIVU	Unsigned division
REM	Signed remainder
REMU	Unsigned remainder
MULW	32-bit word multiplication
DIVW	32-bit signed word division
<img width="1350" height="407" alt="Screenshot 2026-12-16 230230" src="https://github.com/user-attachments/assets/df1a176b-82ef-4c8d-9e3e-753be0f52bae" />
4. RV64F and RV64D — Floating-Point Extensions
The F and D extensions support floating-point arithmetic.
Extension	Description
F	Single-precision floating-point operations
D	Double-precision floating-point operations
C	Compressed 16-bit instruction encodings
Examples:
- flw — Floating-point word load.
- fld — Floating-point doubleword load.
- fadd.s — Single-precision addition.
- fmul.s — Single-precision multiplication.
- fadd.d — Double-precision addition.
<img width="1545" height="916" alt="Screenshot 2026-12-16 230247" src="https://github.com/user-attachments/assets/c4dfc802-a548-4aae-a65c-47939c0a7d93" />
5. Application Binary Interface (ABI)
The Application Binary Interface defines conventions between compiled programs and other binary software components.

It specifies:
- Register usage.
- Function calling conventions.
- Argument passing.
- Return values.
- Stack management.
- Data representation.
RISC-V Register ABI Names
Register	ABI Name	Purpose
x0	zero	Constant zero
x1	ra	Return address
x2	sp	Stack pointer
x3	gp	Global pointer
x4	tp	Thread pointer
x5–x7	t0–t2	Temporary registers
x8–x9	s0–s1	Saved registers
x10–x17	a0–a7	Argument registers
x18–x27	s2–s11	Saved registers
x28–x31	t3–t6	Temporary registers
<img width="810" height="481" alt="Screenshot 2026-12-16 230312" src="https://github.com/user-attachments/assets/35e1c449-8947-48d0-ade3-042d35c09321" />

	
6. Memory Allocation and Stack Pointer
The stack is a memory region used for storing temporary data during function execution.

The stack pointer is represented by register sp, also known as x2.

Functions of the stack pointer include:
- Allocating memory for local variables.
- Saving and restoring registers.
- Managing function calls.
- Allocating and releasing stack frames.
Example:
addi sp, sp, -32
sd   ra, 24(sp)

# Function body

ld   ra, 24(sp)
addi sp, sp, 32
ret
<img width="923" height="610" alt="Screenshot 2026-12-16 230325" src="https://github.com/user-attachments/assets/f33987b9-497f-4d4a-939c-36d419a051d2" />
<div align="center">RV-D1SK2 — GNU Toolchain: Compilation & Debugging
</div>RV-D1SK2-L1 — Native C Compilation: Sum of Natural Numbers
Aim
To write a C program that calculates the sum of natural numbers from 1 to N and execute it using the native GCC compiler.
Development Environment
Ubuntu Linux was used through Oracle VirtualBox for compilation and simulation.
C Program
File name: sum1ton.c
#include <stdio.h>

int main()
{
    int i, sum = 0, n = 100;

    for(i = 1; i <= n; ++i)
    {
        sum += i;
    }

    printf("Sum of numbers from 1 to %d is %d\n", n, sum);

    return 0;
}
Experiment 1 — Sum From 1 to 5
Set the value of n to 5.
C Program Screenshot
<img width="965" height="621" alt="Screenshot 2026-12-16 230335" src="https://github.com/user-attachments/assets/49b4b8ad-07e5-4fbd-a765-0b32fa44751e" />
Compilation and Execution
gcc sum1ton.c
./a.out
Output
Sum of numbers from 1 to 5 is 15
<img width="956" height="426" alt="Screenshot 2026-12-16 230349" src="https://github.com/user-attachments/assets/011a58a0-6c08-44be-9c3b-63bd6cebe58a" />
Experiment 2 — Sum From 1 to 100
Modify the value of n to 100 and recompile the program.
Compilation and Execution
gcc sum1ton.c
./a.out
Output
Sum of numbers from 1 to 100 is 5050
<img width="933" height="635" alt="Screenshot 2026-12-16 230402" src="https://github.com/user-attachments/assets/ab46285c-d94a-4381-89b8-4e87f744364f" />
Mathematical Verification
The sum of the first N natural numbers is:
\[
S = \frac{N(N+1)}{2}
\]
For N = 100:
\[
S = \frac{100 \times 101}{2} = 5050
\]
N	Observed Output	Theoretical Output
5	15	15
100	5050	5050
[!TIP]
Both experimental outputs match the theoretical calculations.

RV-D1SK2-L2 — RISC-V Cross-Compilation and Assembly Analysis
Aim
To cross-compile the C program for the RISC-V architecture and analyze the generated assembly instructions.
RISC-V Compilation Using -O1
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c
RISC-V Compilation Using -Ofast
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c
Compiler Options
Option	Description
riscv64-unknown-elf-gcc	RISC-V Cross Compiler
-O1	Enables basic compiler optimization
-Ofast	Enables aggressive optimization
-mabi=lp64	Specifies the 64-bit integer ABI
-march=rv64i	Specifies the RV64I base integer ISA
-o	Specifies the output file name
Checking the Generated File
ls -ltr sum1ton.o
RISC-V Compilation Screenshot
<img width="953" height="515" alt="Screenshot 2026-12-16 230412" src="https://github.com/user-attachments/assets/684b6382-9184-43f5-a893-100838fbe725" />
[!IMPORTANT]
Although the output file has an .o extension, it is a linked executable because the compilation command does not use the -c option.

Disassembling the RISC-V Executable
The objdump utility converts machine instructions into human-readable assembly instructions.
riscv64-unknown-elf-objdump -d sum1ton.o
To inspect the main function:
riscv64-unknown-elf-objdump -d sum1ton.o | sed -n '/<main>:/,/^$/p'
Assembly Output Screenshot
<img width="958" height="637" alt="Screenshot 2026-12-16 230425" src="https://github.com/user-attachments/assets/03f7bab7-eb34-409f-b3e1-37293a3c6608" />
Observation
The compiler translates C code into RISC-V machine instructions.

The generated assembly may differ depending on the compiler version, source program, instruction set and optimization options.
RV-D1SK2-L3 — Program Execution and Register Debugging with Spike
Aim
To execute a RISC-V program using the Spike simulator and analyze instruction-level register operations.
Spike Simulator
Spike is a functional RISC-V ISA simulator that allows RISC-V programs to be executed without physical RISC-V hardware.
Executing the Program
spike pk sum1ton.o
Expected Output
Sum of numbers from 1 to 100 is 5050
Starting Interactive Debugging
spike -d pk sum1ton.o
Debugger Commands
Command	Description
until pc 0 10184	Run until specified PC address
reg 0 sp	Display stack pointer
reg 0 a2	Display register a2
reg 0 a0	Display register a0
Enter	Execute one instruction
r	Continue execution
q	Quit Spike
Inspecting Processor Registers in Spike
The following address and register values were observed in my executable.

Run until program counter 0x10184:
(spike) until pc 0 10184
Check the initial stack pointer:
(spike) reg 0 sp

0x0000003ffffffb50
Execute the next instruction by pressing Enter:
addi sp, sp, -32
Check the stack pointer again:
(spike) reg 0 sp

0x0000003ffffffb30
Spike Debugging Screenshot
<img width="1182" height="127" alt="Screenshot 2026-12-16 230436" src="https://github.com/user-attachments/assets/85a311b1-2973-4fc8-b019-5b43e1824ce7" />
Register Analysis
Parameter	Observed Value
Program Counter	0x10184
Machine Instruction	0xfe010113
Assembly Instruction	addi sp, sp, -32
Initial Stack Pointer	0x0000003ffffffb50
Final Stack Pointer	0x0000003ffffffb30
Stack Space Allocated	32 bytes
Instruction Encoding
111111100000 | 00010 | 000 | 00010 | 0010011
Immediate      rs1    funct3   rd      opcode
   -32          x2     ADDI    x2
The instruction is an I-type instruction.
- Opcode: 0010011
- Source register: x2
- Destination register: x2
- Immediate value: -32
Stack Pointer Calculation
\[
SP_{new} = SP_{old} - 32
\]
0x0000003ffffffb50
-             0x20
------------------
0x0000003ffffffb30
Observation
The instruction addi sp, sp, -32 successfully allocated 32 bytes of stack space.

The change in the stack pointer verifies the instruction's operation.
[!TIP]
Program counter addresses and register values may differ between separately compiled executables. Inspect the executable using objdump before selecting a stop address in Spike.

Additional Register Debugging — Worked Example
[!NOTE]
The following worked example demonstrates additional RISC-V register operations using a separately compiled executable.

1. Debugging Register a2
Run the simulator until the specified program counter address:
(spike) until pc 0 100b0
(spike) reg 0 a2

0x0000000000000000
Press Enter to execute the next instruction:
lui a2, 0x1
Read the updated register value:
(spike) reg 0 a2

0x0000000000001000
The LUI (Load Upper Immediate) instruction places the immediate value into the upper bits of a 32-bit result and sets the lower 12 bits to zero.
0x1 << 12 = 0x1000 = 4096
2. Debugging Register a0
Execute the following instruction:
lui a0, 0x21
Check the updated register:
(spike) reg 0 a0

0x0000000000021000
Register a0 is an ABI argument register that can also hold function return values.
3. Debugging Stack Pointer
Check the initial stack pointer:
(spike) reg 0 sp

0x0000003ffffffb50
Execute the next instruction:
addi sp, sp, -16
Check the updated stack pointer:
(spike) reg 0 sp

0x0000003ffffffb40
The instruction subtracts 16 bytes from the stack pointer and allocates a 16-byte stack frame.
Register Comparison
Register	Before Execution	After Execution
a2	0x0000000000000000	0x0000000000001000
a0	Not recorded	0x0000000000021000
sp	0x0000003ffffffb50	0x0000003ffffffb40
4. Understanding Compiler Optimization
The following instructions construct the value 5050 in register a2:
lui  a2, 0x1
addi a2, a2, 954
The first instruction places 4096 in register a2, and the second instruction adds 954.
0x1000 + 954 = 4096 + 954 = 5050
This illustrates how a compiler can precompute a constant expression and load its result into a register instead of executing the original loop.
Comparing the Worked Example with My Debugging Results
Parameter	Usha's Example	My Practical Result
Starting PC	0x100b0	0x10184
First Instruction	lui a2, 0x1	addi sp, sp, -32
Stack Instruction	addi sp, sp, -16	addi sp, sp, -32
Initial SP	0x0000003ffffffb50	0x0000003ffffffb50
Final SP	0x0000003ffffffb40	0x0000003ffffffb30
Stack Allocation	16 bytes	32 bytes
Differences in compilation options, source code and toolchain versions may produce different instruction addresses and stack frame sizes.
<div align="center">RV-D1SK3 — Signed and Unsigned Integer Representation
</div>RV-D1SK3-L1 — Understanding 64-bit Unsigned Integers
Unsigned integers represent zero and positive numbers.

For an N-bit unsigned integer:
\[
Minimum = 0
\]
\[
Maximum = 2^N - 1
\]
Unsigned Integer Ranges
Bits	Minimum	Maximum
8	0	255
16	0	65535
32	0	4294967295
64	0	18446744073709551615
Hexadecimal representation of the maximum unsigned 64-bit integer:
0xFFFFFFFFFFFFFFFF
RV-D1SK3-L2 — Understanding 64-bit Signed Integers
Signed integers represent positive and negative numbers.

RISC-V uses two's complement representation for signed integers.

For an N-bit signed integer:
\[
Minimum = -2^{N-1}
\]
\[
Maximum = 2^{N-1}-1
\]
Signed Integer Ranges
Bits	Minimum	Maximum
8	-128	127
16	-32768	32767
32	-2147483648	2147483647
64	-9223372036854775808	9223372036854775807
Hexadecimal Representation
Value	Hexadecimal Representation
Maximum Signed Value	0x7FFFFFFFFFFFFFFF
Minimum Signed Value	0x8000000000000000
Zero	0x0000000000000000
-1	0xFFFFFFFFFFFFFFFF
Data Sizes
Data Type	Size
Byte	8 bits
Halfword	16 bits
Word	32 bits
Doubleword	64 bits
RV-D1SK3-L3 — Practical Experiments with Integer Limits
Experiment 1 — Unsigned Highest Value
File name: unsignedHighest.c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>

int main(void)
{
    printf("Lowest unsigned 64-bit integer: %" PRIu64 "\n",
           UINT64_C(0));

    printf("Highest unsigned 64-bit integer: %" PRIu64 "\n",
           UINT64_MAX);

    return 0;
}
Compilation
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o unsignedHighest.elf unsignedHighest.c
Execution
spike pk unsignedHighest.elf
Expected Output
Lowest unsigned 64-bit integer: 0
Highest unsigned 64-bit integer: 18446744073709551615
<img width="768" height="508" alt="Screenshot 2026-12-16 200656" src="https://github.com/user-attachments/assets/3ec68531-aac0-4fa7-9ac5-5b53a12046c6" />Experiment 2 — Signed Highest and Lowest Values
File name: signedHighest.c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>

int main(void)
{
    printf("Highest signed 64-bit integer: %" PRId64 "\n",
           INT64_MAX);

    printf("Lowest signed 64-bit integer: %" PRId64 "\n",
           INT64_MIN);

    return 0;
}
Compilation
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o signedHighest.elf signedHighest.c
Execution
spike pk signedHighest.elf
Expected Output
Highest signed 64-bit integer: 2147483647
Lowest signed 64-bit integer: -2147483648
<img width="987" height="100" alt="image" src="https://github.com/user-attachments/assets/a488c4df-0018-4c7c-80f0-e7360dbb38b6" />Comparison of Signed and Unsigned Integers
Parameter	Signed Integer	Unsigned Integer
Size	64 bits	64 bits
Minimum	-2147483648	0
Maximum	2147483647	18446744073709551615
Negative Numbers	Supported	Not Supported
Maximum Limit Macro	INT64_MAX	UINT64_MAX
Ensuring Integer Precision
The pow() function returns a floating-point value, which may not accurately represent every 64-bit integer.

Therefore, standard fixed-width integer limit macros are used to obtain exact integer limits.
[!NOTE]
The supplementary integer programs were tested using native GCC. The Spike commands are provided for reproducing these exercises.

Learning Outcomes
After completing Day 1 of the RISC-V workshop, I gained an understanding of:
- RISC-V instruction set architecture.
- Software-to-hardware execution flow.
- Compiler, assembler and linker operations.
- RV64I base integer instructions.
- RV64M multiplication and division extension.
- Floating-point extensions.
- Pseudo instructions.
- Application Binary Interface.
- Memory allocation and stack pointer operations.
- Native GCC compilation.
- RISC-V cross-compilation.
- Assembly instruction analysis.
- Spike simulation and interactive debugging.
- Signed and unsigned integer representation.
- Two's complement number representation.
Experiment Results
Experiment	Result
Sum From 1 to 5	15
Sum From 1 to 100	5050
RISC-V Cross-Compilation	Executable generated
RISC-V Disassembly	Assembly instructions examined
Spike Debugging	Stack pointer decreased by 32 bytes
Integer Representation	Signed and unsigned limits studied
Conclusion
Day 1 of the RISC-V workshop provided a strong foundation in computer architecture, the RISC-V instruction set and the GNU compiler toolchain.

The practical experiments helped me understand how high-level C programs are compiled into machine instructions and how RISC-V instructions can be examined using Spike.

The interactive debugging session provided practical knowledge of register operations, program counters and stack pointer manipulation.

Theory screenshots are workshop lecture captures credited to their respective instructors. The practical screenshots are from my Ubuntu VirtualBox workshop sessions.
