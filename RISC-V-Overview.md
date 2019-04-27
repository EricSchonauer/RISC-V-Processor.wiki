## Background
My implementation of the RISC-V ISA was for the ECE 289 (Computer Organization/Architecture) course at Miami University. I implemented all of the RV32I instructions, except for the ECALL and CSR instructions. 

## Design Process and Implementation
The project was started by first designing the purely combinational ALU due to its importance and ease (due to being purely combinational). Within my ALU I implemented the ability to both integer operations as well as calculate the conditionals needed for branching. After the ALU I created a 2-output/1-input register file module. Then to complete the set of components needed for many processors, I used on-chip RAM within the IP Catalog tools in Quartus and instantiated the RAM. The RAM takes two clock cycles to generate an output based on a given address and one clock cycle to write new data into it. After setting up the three needed components I then designed the finite state machine necessary to implement the instructions and set the control signals accordingly based on the instructions themselves.

## Testing and Benchmarks
To test my completed processor I wrote a series of programs in assembly within the RISC-V simulator [Ripes](https://github.com/mortbopet/Ripes). I decided writing a series of micro-benchmarks concerning groups of instructions or specific instructions would be easier to manage, write, and move to my processor. I will describe the results of each test program below.

### Integer Instructions
yo yo yo

## Citations
-The Verilog code for my register file module was made referencing [a University of Washington page](https://courses.cs.washington.edu/courses/cse370/10sp/pdfs/lectures/regfile.txt) webpage with some additional changes made to the code before I used it myself. 

-The RISC-V simulator, [Ripes](https://github.com/mortbopet/Ripes), made by Morten Borup Petersen proved invaluable. It helped not only for testing that the benchmark programs I wrote myself worked, but also for easy conversion to byte code (to be inserted directly into my processor's memory).

-Thank you to my professor, Dr. Peter Jamieson and peer, Tyler McGrew, who both offered me quite a bit of help and advice throughout the project.