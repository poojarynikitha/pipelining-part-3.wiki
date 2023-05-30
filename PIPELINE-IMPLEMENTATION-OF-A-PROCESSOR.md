## Basic requirements for pipelining the MIPS32 data path:

* We should be able to start a new instruction every clock cycle.	
* Each of the five steps mentioned before(IF,	ID,	EX,	MEM	and	WB) becomes a pipeline stage.	
* Each	stage must finish its execution	within	one clock cycle.
![image](https://github.com/poojarynikitha/pipelining-part-3/assets/126642704/1e4c59c6-4bdc-42d4-8b7b-c578818f5a0c)

* Pipelining concept will have 5 stages and pipeline latches for seperating the stages.
* For isolation we use these latches.
* When first instruction is moved from IF to ID its temporary data will be stored in latch 2 so the ID can very peacefully do the instruction decoding 
  because these data are stored in the latch and mean time the second instruction can be fetched in IF.
* If we do not have the latch data will be keep changing and the process of decoding might get disturbed.

![image](https://github.com/poojarynikitha/pipelining-part-3/assets/126642704/7c4ff8d7-f345-4a45-9a72-c78ba0ba349b)

* consider instruction number i is coming and in the clock cycle 1 it is fetched,decoded,excecuted,mem and WB it is finished.
* In pipelining when 1st instruction is moved from IF to ID the next instruction in the sequence can start IF,so in the time step 2 the 1st instruction 
  is ID and the next instruction is IF.
* In the 3rd step 1st instruction is moved to EX,second in ID and the third in IF.
* In this way 4th will havd MEM,EX,ID and IF.
* Fifth will have WB,MEM.EX, ID and IF.
* So after the 5th cycle first instruction i will finish.
* After 6th cycle instruction (i+1) will finish,and after 7th cycle instruction (i+2) will finish and so on.

![image](https://github.com/poojarynikitha/pipelining-part-3/assets/126642704/ddbb1e73-1c74-4632-9958-4be2636851bc)

## Micro-operations for Pipelined MIPS32
* Convention used:
   * Most	of	the	temporary	registers	required	in	the	data	path	are	included	as	part	 
       of the	inter-stage	latches.	
  * IF_ID:	denotes	the	latch	stage	between	the	IF	and	ID	stages.	
  * ID_EX:	denotes	the	latch	stage	between	the	ID	and	EX	stages.	
  * EX_MEM:	denotes	the	latch	stage	between	the	EX	and	MEM	stages.	
  * MEM_WB:	denotes	the	latch	stage	between	the	MEM	and	WB	stages.

## Example:
  * ID_EX_A	means	register	A	that	is	implemented	as	part	of	the	ID_EX	latch	stage.

## (a)Micro-operations for	Pipeline Stage	IF
* IF_ID_IR <--- Mem[PC];
* IF_ID_NPC,PC <---(if((EX_MEM_IR[opcode]==branch)&EX_MEM_cond)
* {EX_MEM_ALUOut}
* else{PC+1});
* In this we are fetching the next instruction (MEM[PC]) and storing it in the IF_ID_IR (IR is the part of the IF_ID latch).
* Then we check If EX_MEM opcode is a branch and the branch condition is true.
* If the codition is true whatever is there in branch target address is calculated in ALUout will be assigned to both IF_ID_NPC and to PC.
* else if it is not a branch and the branch condition is not true then PC+1 will be assigned to IF_ID_NPC and to PC.

**Instruction Fetch Stage Interms of Hardware**

![image](https://github.com/poojarynikitha/pipelining-part-3/assets/126642704/ddf2efca-cc38-43a6-9371-151778530b59)

* Two signals are coming from the EX_MEM stage based on those signals NPC will be calculated.
* After calculating NPC same value will be get into PC.
* If branch condition is not true then lower input will be selected from multiplexer i.e, PC+1.
* PC is getting updated in every cycle.



