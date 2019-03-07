## **ECE222 - Digital Computers**

RISC-V is a free and open source ISA enabling open standard collaboration [1]. Due to the RISC-V
ecosystem and opportunity for experts to collectively work on the ISA’s future, RISC-V is expected
to support the next era of computing innovation and design. 

Implemented using ORCA RISC-V Soft Core, tested using Venus Simulator (http://www.kvakil.me/venus/) and ran on Logical Step Board (Altera/Intel MAX 10 FPGA)

## LAB 1: 
_Objective:_ Complete, assemble and download a simple assembly language
program. 
*  Write some RISC-V assembly language instructions.
*  Interface with memory mapped input/output (IO).
*  Run and test the code on the board.
*  flash an LED (Light Emitting Diode) at an approximate 1 Hz frequency. 

## LAB 2: 
_Objective:_ Practice subroutine calling and parameter passing by implementing a Morse code system.
* Turn one LED into a Morse code transmitter that blinks in Morse code for a five character word
Implement subroutines LED_ON (turn LED on), LED_OFF (turn LED off), DELAY (takes parameter Rn and delays for Rn*500 ms), CHAR2MORSE (converts characters to Morse by using a Morse LUT)















[1] The RISC-V instruction set manual, specification v2.2, 2017 https://content.riscv.org/wpcontent/uploads/2017/05/riscv-spec-v2.2.pdf
