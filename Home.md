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

# Debugging

The firmware MAY include a Xilinx "chipscope" Internal Logic Analyzer. See xilinx\output\probes.ltx for details.

# How do it build it?

This design is intended to be built in Vivado Non-Project mode. In a command line window cd to the src/xilinx directory and type: 

	vivado -mode tcl -source vivado_batch.tcl

After vivado completes the output reports and bit file should be located in the src/xilinx/output directory. It is recommended to NOT use the Vivado GUI ("project mode") to build this design; some settings in the tcl script will likely not be applied properly if that design flow is attempted.

## Does it meet timing?

The timing constraints for this design were carefully written to provide complete timing coverage and also address the many different clock domains present in this design. After building the firmware be sure to look at the file src/xilinx/output/post_route_timing_summary.rpt and look for the text "All user specified timing constraints are met". If the design does not meet timing there will be negative slack in the worst case timing paths that will need to be addressed.




