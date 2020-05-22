# Background
My implementation of the RISC-V ISA was for the ECE 289 (Computer Organization/Architecture) course at Miami University. I implemented all of the RV32I instructions, except for the ECALL and CSR instructions. 

# Design Process and Implementation
The project was started by first designing the purely combinational ALU due to its importance and ease of design (due to being purely combinational). Within my ALU, I implemented the ability to both integer operations, as well as calculate the conditionals needed for branching. After the ALU I created a 2-output/1-input register file module. Then, to complete the set of components needed for many processors, I used on-chip RAM within the IP Catalog tools in Quartus and instantiated the RAM. The RAM takes two clock cycles to generate an output based on a given address and one clock cycle to write new data into it. After setting up the three needed components, I then designed the finite state machine necessary to implement the instructions and set the control signals accordingly, based on the instructions themselves.

# Testing and Benchmarks
To test my completed processor I wrote a series of programs in assembly within the RISC-V simulator [Ripes](https://github.com/mortbopet/Ripes). I decided writing a series of micro-benchmarks concerning groups of instructions or specific instructions would be easier to manage, write, and move to my processor. I will describe the results of each test program below. I also made sure to test the components themselves, including testing reading and writing from and to all 32 registers. Aside from the benchmark programs, each instruction was tested individually.

## Integer Instructions
One program was written to test all of the integer instructions, including integer-immediate, and integer-register instructions. The [program](https://github.com/EricSchonauer/RISC-V-Processor/blob/master/TestAssembly/intBench.s) can be seen within the TestAssembly directory. In the program I used every integer instruction in such a way as to produce the number 13 (this was tested to be the correct result in Ripes) in the t6 (x31) register. The way I constructed the DONE state on my processor was such that the bottom 16 bits of the t6 register is displayed on the red LED's. The bottom byte of t5 is also displayed on the green LED's. The result of running the program on the FPGA can be seen below.

![Imgur](https://i.imgur.com/OVppsv8.jpg)

The number 13 in binary representation can clearly be seen on the first 4 bits of the t6 register output. Thus, I concluded that the integer instructions worked as expected.

## Branch Instructions
To test the branch instructions I made sure to test each one so that there was one case of a taken branch and one case of a taken branch. To ensure branches were being taken as is expected I used a series of addi instructions to add numbers to the t5 and t6 registers. If the correct addi instructions were being skipped then the result of t6 was to be 2, and t5 was to be 1. The correct output can be seen from my test run below. The test program can be found [here](https://github.com/EricSchonauer/RISC-V-Processor/blob/master/TestAssembly/branchMark.as).

![Imgur](https://i.imgur.com/T3birbd.jpg)

## Load and Store Instructions
For the testing of the store instructions I saved 3 different values to 3 different places within memory, each number differing in sign and magnitude. I then loaded all each number using a different load instruction to get load byte, half and word (both the signed and unsigned versions). Retrieving the 3 signed numbers (-42, -43, 90), I put them in 3 different registers then added each register to t6, so the red LED's should show a binary 5. I then loaded the two negative values unsigned and then added them. However, due to the ignoring of their sign, this created a very large number which I shifted right (divided by 2) 9 times to produce 128 which is shown in the t5 output. Each of these results was checked within Ripes and the test code can be found [here](https://github.com/EricSchonauer/RISC-V-Processor/blob/master/TestAssembly/loadSaveBench.s).

![Imgur](https://i.imgur.com/jxreTIk.jpg)

Above you can see the correct results returned by my processor.

## Jump Instructions
### Jump and Link
For this instruction I simply had a jal instruction skip an addi (adding -1 to the t6 register) to get to an addi where 2 is added to the t6 register. As the -1 addition is skipped, the correct output would be a 2 in the t6 output and then a 1 in the t5 register as this is the address of the instruction that was skipped. These correct results can be seen below.

![Imgur](https://i.imgur.com/PbqTGkq.jpg)

### Jump and Link Register
To test this instruction I added one to the t0 register then used that instruction as well as 1 as an immediate to have the jump move 2 instructions ahead. The instruction skipped is an addi instruction of -1 to the t6 register as above. So, much like above, the t6 register should read 2, but the t5 register should read 2 as well as that is the address of the instruction skipped. The correct result is displayed below.

![Imgur](https://i.imgur.com/celliRR.jpg)

## LUI and AUIPC
### Load Upper Immediate
To test the load upper immediate instruction I simply used just that instruction and used the upper immediate of 3. Therefore, you should see a light lit up on both LEDR12 and LEDR13. This can be seen in the result.

![Imgur](https://i.imgur.com/hLriAsR.jpg)

### Add Upper Immediate to PC
For the test of the AUIPC instruction I first had two nop instructions so that the PC would be incremented to 2 before then adding 5 to the upper bits of the PC (starting at bit 12). This sum was saved to the t6 register and is displayed in binary on the red LED's in the image below.

![Imgur](https://i.imgur.com/6fQTwWx.jpg)

# Parallel Processor System
To extend my project I chose to implement a system of parallel processors with a shared RAM. To allow each CPU to access the RAM without having them write to the same address simultaneously I created a lock and unlock instruction. If a CPU gets a lock instruction it sends a signal to a circuit sitting outside each processor. This serves as an mediator between the CPU's and the RAM. When this signal is received, it locks the RAM to the processor that claimed it, and should the other CPU wish to lock the RAM for itself during that time it will wait until it is unlocked again by the other CPU.

### Testing of Parallel Processors
Having tested one processor alone I knew each instruction worked as intended. So, all that needed to be tested was the mediator between both CPU's and the RAM. To do this I wrote two small programs, again in Ripes, and uploaded them to the board that the results were as expected. For the first I simply had each processor run the same program at the same time, with processor 1 writing the number 31 to address 200 and processor 2 writing the number 45. 

The output of this program was as expected as processor 2 waited to write 45 until processor 1 was finished. Therefore, when processor 1 loaded the word back into t6 (the output register) it loaded back its own value as processor 2 had yet to reach the store instruction. You can see the output below where the first 8 red LED's indicate the first byte of the t6 register for processor 1, and the green LED's representing the same for processor 2. (The assembly for this program can be seen in the TestAssembly folder; it is called parallel1.as)

![Imgur](https://i.imgur.com/mzg1HdL.jpg)

I wrote one more program after this to make sure that the lock truly does lock the RAM. To do this I again had processor 1 lock the RAM however, while it had the RAM locked I had processor 2 attempt to write the number 45 to address 200. The output came as expected with that store instruction being ignored while processor 1 had locked the RAM. So, the value 31 (which processor 1 had written to address 200) is displayed on processor 1's output on the red LED's. (The assembly for this test program is parallel2.as) A picture of the output is shown below.

![](https://i.imgur.com/UezttCN.jpg)

Two video explanations of the parallel processor system's tests can be viewed on Youtube:

-[Here](https://youtu.be/6oTA9Qj4zgM) is the explanation for parallel1.as

-[The explanation](https://youtu.be/iLiD27zcWiY) for parallel2.as

# Citations
-The Verilog code for my register file module was made referencing [a University of Washington page](https://courses.cs.washington.edu/courses/cse370/10sp/pdfs/lectures/regfile.txt) webpage with some additional changes made to the code before I used it myself. 

-The RISC-V simulator, [Ripes](https://github.com/mortbopet/Ripes), made by Morten Borup Petersen, proved invaluable. It helped not only for testing that the benchmark programs I wrote myself worked, but also for easy conversion to machine code (to be inserted directly into my processor's memory).

-Thank you to my professor, Dr. Peter Jamieson and peer, Tyler McGrew, who both offered me quite a bit of help and advice throughout the project.