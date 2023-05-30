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
![image](https://github.com/poojarynikitha/pipelining-part-3/assets/126642704/f255bc18-f523-4491-b7da-f6341028cbfb)


