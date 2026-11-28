### Devlog

1. mid October 

# Project Scoping

Synthesizing the knowledge I gained through pwn.college and HDLBits, I came up with the idea of this capstone project. 

- Initial idea: engineer a hardware security mitigation in Verilog
- Scoped to picorsv32 open source project
- Initially intended to version diff CVEs and their fixes for various GitHub projects, however I wanted to include a bit more of my hardware study
- Used Claude.ai to explore different project ideas tailored to my limited schedule and prior knowledge

2. late October - early November

# FSM & Testbench Foundations

- Refreshed my mind on Verilog combinational logic, and dove into sequential logic
- HDLBits -> taught myself FSMs and what a Moore machine was, reviewed sync vs async reset and blocking vs nonblocking assignments
- Learned basic testbench writing (clock generating, time delays, DUT instantiating, timescale, $dumpvars)
- Bug:
    - Timescale mismatch for HDLBit problem Tb/Clock
    !`"I give up." compiler error`(./docs/images/timescalebug.png)
    - Initially tried debugging with `$monitor("t=%0t clk=%b", $time, clk);` to view how the clk changes, but Icarus wouldn't even compile it at all
    - Issue was with ``timescale 1ps` declaration, line was missing time precision arguement
    - Fixed with new line ``timescale 1ps/1ps`, code ran successfully after


3. early November

# Toolchain Setup

- Used WSL Ubuntu env to set up Icarus Verilog, GTKWave, and RISC-V GCC cross-compiler on Windows laptop
- Cloned and ran picorv32 Github file
- Bug: 
    - Ran into issue w/ [make test]
    - file had `/opt/riscv32i/bin/riscv32-unknown-elf-gcc` hardcoded in, but when running apt-get, `riscv64-unknown-elf-gcc` was installed on PATH instead
    - fix: researched issue and discovered `TOOLCHAIN_PREFIX` variable override. executed `make test TOOLCHAIN_PREFIX=riscv64-unknown-elf-` in WSL and all tests ran successfully

4. 11/9/26

# Reading and Tracing picorv32

- grep cpu_state -> found 8-state one-hot encoded FSM that controlled entire CPU
- traced `addi`, noted what each state accomplished (fetch, ld_rs1, exec, fetch)
- insights: ALU always runs in parallel, `exec` doesn't handle computations

5. 11/10/26

# RISC-V ASM and Operand Review

- noted down purpose of [op dest, src1 and src2], immediate v. operands, and purpose of `x0` register

6. 11/12/26

# Scope Honing

- discussions of Internet of Things (IoT) devices at work inspired me to hone scope further
- picorsv32 CPU meant to be lightweight -> push for lightweight shadow stack implementation
- IoT devices are similiarly limited in compute power/memory
- investigated `jal`/`jalr` within CPU

7. 11/27/26

# Schedule Slip

- Time ran away from me, unfortunately; applications ate into my time
- Reviewed key vocab and diagrams

