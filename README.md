## Hi, I'm Edy 👋

Second-year Electrical Engineering student at the **University of Twente** (Netherlands). I like taking
electronics from an idea to a board that actually gets made: requirements, simulation, schematic, layout,
review, ordering, and then finding out why it doesn't work yet.

### Projects

**[ECU S2: a new main controller for the VanMoof S2](https://github.com/grigoredy-gif/VanMoof-S2-ECU)** *(Segreto E-Bikes NL)*
VanMoof went bankrupt in 2023, and the S2's own electronics have no spare parts. My board replaces its main
controller: an ESP32-S3 running from the 36 V battery that drives a standard motor controller, the lights,
the speaker, the kick lock and the bike's original LED-matrix display, which I reverse-engineered, repaired
and reprogrammed. Built, tested on the bench and in the bike, and working; it draws about 2 mA asleep. The
repository is a showcase of the story and the lessons; the design files stay private.

**[QFH weather-satellite station](https://github.com/grigoredy-gif/qfh-weather-satellite-station-)**
My own 137 MHz QFH antenna (designed in MATLAB, simulated in 4nec2, built and measured with a VNA) and an
FM receiver with **no ICs in the signal path**. I recorded Meteor-M satellite passes with an ADALM-Pluto and
SatDump, and wrote MATLAB tools to find out why they wouldn't decode. Receiver version 2, a 252-part
double-conversion board (137.9 → 12.9 → 1.418 MHz), is built and tested: recorded NOAA passes played into it
come out as weather pictures, and most bench measurements match the simulation.

**[Neural-network processor on FPGA](https://github.com/grigoredy-gif/fpga-nn-processor)**
University team project: I led the processor and instruction-set design. A custom processor in Verilog on a
Spartan-7 that classifies all 10,000 Fashion-MNIST test images at 90.24 %, bit-exact with the reference model.
A streaming multiply-accumulate instruction made it 12× faster.

**[LED-Heart](https://github.com/grigoredy-gif/LED-Heart)**
A 72-LED matrix board with an STM8 microcontroller and a shift register, designed to a €15 budget for two
assembled boards. Built and working in its 3D-printed box, with animations and scrolling text written in C.

### Toolbox

- **Hardware:** KiCad, LTspice, 4nec2/NEC2, analogue and RF design, PCB layout
- **Digital and embedded:** Verilog, AMD Vivado, ESP32, STM8, Microchip PIC, C/C++
- **Software:** MATLAB, Python, Git
- **Lab:** vector network analyser, ADALM-Pluto SDR, SatDump, oscilloscope, soldering

### Also

Teaching assistant for Circuit Analysis 2 at the University of Twente, and electrical engineer (freelance)
at Segreto E-Bikes NL.

📫 [LinkedIn](https://www.linkedin.com/in/edy-grigore-73a3a5441/)
