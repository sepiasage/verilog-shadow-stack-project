## Words to Note:

vocab i've taken down on my hour long commutes

# FSM/State Machines:

*state* - the status of a FSM, comprised of its input and output 

*state register* - register storing current FSM state

*next_state* - variable storing next state for FSM to transition to on next clkedge

*Moore machine* - machine comprised of both combinational and sequential logic; combinational logic block decides on the next state, while the sequential block manages the actual transition (and any resets)

*transition* - word to describe when FSM changes from current state to the next state

*one-hot encoding* - encoding schema where states are described via sequential changes in a binary sequence (eg: 4 states = 4'b0001, 4'b0010, 4'b0100, 4'b1000); used for simplicity

# Verilog

*reg* - value that may be reassigned at any time

*wire* - serves as link between an input and an output

*flip-flop* - 

*blocking vs non-blocking (= vs <=)* - blocking assignments are used for combinational logic, while non-blocking is used for sequential logic

*posedge* - rising edge of a waveform (0 -> 1)

*sensitivity list* - list in a always @() block that determines when the logic inside the always block is carried out; checks for changes in whatevers in the sens list

*synchronous vs asynchronous reset* - synchronous reset is synced with the code's clkedge sensitivity (only can activate on posedge clk, always @(posedge clk) for ex); asynchronous acts on its own, separate from the set clkedge (may be used via always @(posedge clk or posedge rst), for ex)

*parameter / localparam* - variables you set (eg: parameter A=0, B=1; A and B may be used to refer to values 0 and 1 respectively)

*latch (the accidental kind)* - occurs when an input scenario isn't accounted for in a block of logic, causes unpredictable behavior; mitigate via including default logic

# Testbench / simulation

*testbench* - code written to test a certain part (or all parts) of Verilog code

*DUT* - Device Under Test; tested module

*delay* - period of time between actions, set by #

*timescale* - ``timescale 1ns/1ps` -> sets definition of # numbers (eg: #5 = 5 nanosecs)

*clock generator* - block of logic that defines a clock ([always #5 clk = ~clk;]), always runs in parallel, forever; clk must be initialized to 0, periods are twice the number defined in always

*$dumpfile / $dumpvars* - creates a waveform (.vcd) file; $dumpfile names the file (`$dumpfile("tb.vcd")`), $dumpvars says what to record (`$dumpvars(0, tb)`)

*$monitor / $display* - prints signal values to console while simulation is active; $monitor prints automatically when a marked signal changes, while $display prints only once; good for troubleshooting

*$finish* - ends simulation 

# picorv32 / CPU

*PC (program counter)* - register holding address of current instruction

*latched (the latched_* registers)* - registers holding info needed for later (eg: 

*latched_rd* - register that the result of an instruction will go to)

*ld_rs1 / rs* -  CPU state that indicates to read the source register (eg: addi x1, x2, 50 -> read x2 value)

*immediate* - operand held within the instruction itself, not any register (eg: the 50 in addi x1, x2, 50)

*decoded_imm* - decoded immediate, stored on wire for usage, extracted via combinational logic 

*jal* - instruction to jump the PC to a certain function's address & save the return address

*jalr* - return instruct, will set PC to a saved return address

*irq* - interrupt

*decoder_trigger* - flag that's active once an instruction is decoded from memory

*exec* - state to keep the output of the ALU, not to do the computation itself; sets latched_store to indicate a result is present

*ALU* - arithemetic logic unit, handles computations

*register file / cpuregs*- array of flip-flops; 32 general registers (reg[31:0], cpuregs[31:0]); operands and results live there

*0x* - register that always reads zero (0)

# Steps of Execution for RISCV

**1. PC points to instruction**
**2. Fetching and decoding of instruction**
**3. Operands are extracted from instruction**
**4. Computation in ALU occurs in parallel**
**5. exec keeps the answer**
**6. Answer is written into the defined destination register, then loop repeats**

(appropriate diagrams can be found in /docs/diagrams)