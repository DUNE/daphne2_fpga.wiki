# Introduction

This firmware design is for the DAPHNE board, hardware revision 2A. It is designed to be built using Vivado 2022.x software from Xilinx.

Whenever possible the binary output files will be attached as a ZIP file to each commit in the comments section.

# Firmware Features

* Automatic front end AFE data alignment, 40 channels.
* Updated timing endpoint
* Gigabit Ethernet port for slow controls and accessing the microcontroller
* Four output links to DAQ
* Streaming mode and self-triggered mode senders
* Spy buffers to capture input and output data
* Dynamic realtime input channel remapping

# Simulation

Throughout the sources there are various testbench files which are used to simulate firmware modules. There is no "top level" testbench that covers the entire design. Instead, subsections of the design are simulated and tested separately. For example, there is a testbench for a four input streaming sender, and another testbench for a single self triggered sender, and yet another for a group of ten self-triggered senderes.







