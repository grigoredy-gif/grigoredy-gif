## Hi, I'm Edy 👋

Second-year Electrical Engineering student at the **University of Twente** (Netherlands). I like taking
electronics from an idea to a board that actually gets made: requirements, simulation, schematic, layout,
review, ordering, and then finding out why it doesn't work yet.

### My website

<a href="https://grigoredy-gif.github.io/"><img src="img/website.jpg" alt="The home page of my website in an old-style window, next to a phone that shows the antenna calculator"></a>

All my projects in one place, with pictures: **[grigoredy-gif.github.io](https://grigoredy-gif.github.io/)**

Two things there work right in your browser: a [calculator for QFH antennas](https://grigoredy-gif.github.io/calculator.html),
based on John Coppens' formulas, and the [LED heart](https://grigoredy-gif.github.io/led-heart.html) with the timing and
the buttons of the real firmware.

### Projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/grigoredy-gif/VanMoof-S2-ECU"><img src="img/ecu-s2.jpg" alt="The assembled ECU S2 board"></a>
<br><b><a href="https://github.com/grigoredy-gif/VanMoof-S2-ECU">ECU S2: a new main controller for the VanMoof S2</a></b>
<br><sub>Work for Segreto E-Bikes NL · built, in the bike</sub>
<br><br>VanMoof went bankrupt in 2023, and the S2's electronics have no spare parts. My board takes over: an ESP32-S3 on the
36 V battery that runs a standard motor controller, the lights, the speaker, the lock and the original LED display, which I
reverse-engineered, repaired and reprogrammed.
</td>
<td width="50%" valign="top">
<a href="https://github.com/grigoredy-gif/qfh-weather-satellite-station-"><img src="img/qfh-receiver.jpg" alt="The built satellite receiver board on the bench"></a>
<br><b><a href="https://github.com/grigoredy-gif/qfh-weather-satellite-station-">QFH weather-satellite station</a></b>
<br><sub>Open source · built and measured</sub>
<br><br>My own 137 MHz antenna, and an FM receiver with <b>no chips in the signal path</b>: double conversion, 38 transistors,
252 parts, nothing to tune. Recorded NOAA passes played into it come out as weather pictures, and most bench
measurements match the simulation.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/grigoredy-gif/fpga-nn-processor"><img src="img/fpga-speedup.svg" alt="Bar chart: the same network layer takes 94,168, 47,128 and 7,978 clock cycles on the three versions of the processor"></a>
<br><b><a href="https://github.com/grigoredy-gif/fpga-nn-processor">Neural-network processor on FPGA</a></b>
<br><sub>University team project · I led the processor</sub>
<br><br>A processor with its own instruction set, in Verilog on a Spartan-7. It classifies all 10,000 Fashion-MNIST test
images at 90.24 %, bit-exact with the reference model. One streaming instruction made it 12× faster.
</td>
<td width="50%" valign="top">
<a href="https://github.com/grigoredy-gif/LED-Heart"><img src="img/led-heart.jpg" alt="The LED heart in its 3D-printed box, lit"></a>
<br><b><a href="https://github.com/grigoredy-gif/LED-Heart">LED Heart</a></b>
<br><sub>Open source · built, with everything to make your own</sub>
<br><br>72 LEDs, an STM8 microcontroller and three AA cells in a 3D-printed box, with firmware in C. Five assembled boards
cost about $22.50: the assembler's price list was part of the design.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/grigoredy-gif/VanMoof-S1-ECU"><img src="img/ecu-s1.jpg" alt="The assembled ECU S1 board next to the ECU S2 board"></a>
<br><b><a href="https://github.com/grigoredy-gif/VanMoof-S1-ECU">ECU S1: the same job for the older VanMoof S1</a></b>
<br><sub>Work for Segreto E-Bikes NL · built, works on the bench</sub>
<br><br>An older bike with almost nothing in common inside. 57 parts in a sealed box, measured with a ruler, photos and a
3D-printed plate. One requirement shaped it: the lock must open from a USB power bank when the battery is dead.
</td>
<td width="50%" valign="top">
<a href="https://github.com/grigoredy-gif/VanMoof-S1-BMS"><img src="img/s1-bms.jpg" alt="3D view of the S1 BMS board"></a>
<br><b><a href="https://github.com/grigoredy-gif/VanMoof-S1-BMS">S1 BMS: a battery board I chose not to order</a></b>
<br><sub>Work for Segreto E-Bikes NL · designed, not built</sub>
<br><br>A battery management board, finished down to the production files. Then I stopped: a BMS needs more proof than a
clean rule check, and an accredited one was for sale. The story is about knowing when to buy.
</td>
</tr>
</table>

**On the drawing board:** [our own motor controller](https://github.com/grigoredy-gif/VanMoof-S1-ECU/blob/main/docs/motor-controller.md)
for both VanMoofs. The first layout and the first heat simulation are done; nothing has been built yet.

The satellite station and the LED heart are open source. The VanMoof repositories tell the story; their design files
stay private.

### Toolbox

- **Hardware:** KiCad (also driven by Python scripts), LTspice, 4nec2/NEC2, analogue and RF design, PCB layout,
  design for assembly
- **Digital and embedded:** Verilog, AMD Vivado, ESP32, STM8, Microchip PIC, C/C++
- **Software:** MATLAB, Python (also for heat simulations of circuit boards), Git
- **Lab:** vector network analyser, ADALM-Pluto SDR, SatDump, oscilloscope, soldering, board bring-up

### Also

Teaching assistant for Circuit Analysis 2 and its labs at the University of Twente, and electrical engineer
(freelance) at Segreto E-Bikes NL.

📫 [LinkedIn](https://www.linkedin.com/in/edy-grigore-73a3a5441/) · 🌐 [My website](https://grigoredy-gif.github.io/)
