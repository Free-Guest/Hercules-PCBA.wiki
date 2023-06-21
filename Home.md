*Use a different page for a different functional area* 

Welcome to the Hercules-PCBA wiki!

Zynq 7000 based Machine Vision, Sensor Fusion, and Machine Learning Development Board 

Schedule

Theory: TBD

Requirements: TBD

Architecture: TBD

Design: TBD

Testing: TBD

Firmware: TBD

# Architecture

## Block Diagram

To determine ram and memory density requirements, it is necessary to approximate the worst case usage of the communication and data protocols including packet size, bit rates, serdes signaling standards, buffers, and maximum ram occupancy. The operating system will have a significant overhead including idle ram utilization, file storage size, etc. 

The system on chip combines a microprocessor and fpga fabric on the same package. This helps tightly couple firmware/vhdl development and minimizes board space and routing complexity. 

NOR flash is used for loading the system boot loader. There are 2 NOR flashes for redundancy. One stores the active flash program and the other is for standby and system upgrades. This is connected to the Quad SPI controller on the MP block of the Zynq 7000. Dual data rate is enabled for faster data transfers. 

NAND flash is used for file and image storage including an EMMC and SD Card. These are connected through SDIO. A SD Card connection is included for camera integration. This is used for the secondary boot device.

JTAG includes strapping resistors to select the board source, either through JTAG or from a flash device. Connected to the dedicated JTAG controller.

SATA is connected to the PL block of the zynq 7000 for connection with external hard drives used for mass storage applications.

Ethernet uses 10 gig QSGMII downlinks connected to the PL block of the zynq 7000. An ethernet switch is used to aggregate X ports.

DDR3 memory is connected to the dedicated DDR3 memory controller on the PL block of the zynq 7000.

PCIE 3 is connected to the dedicated PCIE3 controller on the PL block of the zynq 7000.

MIPI is connected to the PL block of the zynq 7000. Design based on the Xilinx MIPI IP.

HDMI is connected to the PL block of the zynq 7000. Design is based on the Xilinx HDMI IP.

CAN, I2C, SPI, RS232/UART, USB 2.0 is connected to the MP block of the zynq 7000.

TBD for fan

Power budget is TBD based on total expected wattage. Based on this, the power source based on current draw and voltage rating can be chosen. Based on core voltages, there will need to be a number of switching regulators necessary to power the different sections of the design. In addition different controllers will need different voltages. Since this a digital design, primarily all regulators will be switching regulators. There may need to be a boost regulator for the fan controller since it may need a 12V source. 

# Design

## Part Selection

### Power

### System on Chip

### NOR Flash

### EMMC

### SD Card

### DDR3 Memory

### JTAG

### SATA 

### Ethernet

### PCIE 

### MIPI 

### HDMI

### CAN

### USB 2.0

### I2C

### SPI

### RS232/UART

### RS484

## Schematic

## PCB 

### Stackup

### Rules 

### Placement

### Routing

### Review

### Manufacturing Documentation

# Testing

# Firmware