## Counter
## 1. Introduction
This project focuses on the complete RTL-to-GDSII implementation of a 4-bit synchronous up counter using Verilog HDL and open-source VLSI design tools. The main objective was to understand the digital ASIC design flow, starting from RTL development and functional verification to synthesis, floorplanning, placement, clock tree synthesis, routing, and final layout generation.

The project was developed in an Ubuntu Linux environment using Icarus Verilog, GTKWave, Yosys, OpenLane, OpenROAD, Magic, Netgen, and KLayout. The physical implementation was carried out using the Sky130 process design kit (PDK).

## 2. RTL Design and Functional Verification
The 4-bit synchronous up counter was designed using Verilog HDL. The counter operates on the positive edge of the clock and uses an active-high asynchronous reset. When reset is asserted, the counter output becomes zero. During normal operation, the counter increments from 0 to 15 and then returns to 0.

A Verilog testbench was developed to verify the functionality of the counter. The testbench generates clock and reset signals and monitors the counter output during simulation.

Functional simulation was performed using Icarus Verilog, and the generated VCD waveform was examined using GTKWave. The simulation results were collected to verify the counter's counting sequence and reset behavior.

## 3. RTL Synthesis Using Yosys

After functional simulation, the RTL design was synthesized using Yosys. The synthesis process converted the behavioral Verilog description into a gate-level representation consisting of flip-flops and combinational logic gates.

The generic synthesis report showed a total of 10 cells, including four flip-flops, two XOR gates, one XNOR gate, one AND gate, one NAND gate, and one NOT gate.

Yosys reported no design-check problems during synthesis. The synthesized netlist and circuit schematic were also generated and saved for further analysis.

## 4. Physical Design Using OpenLane

The physical implementation was performed using OpenLane 1.0.2 with the Sky130 PDK and the sky130_fd_sc_hd standard-cell library.

The Verilog design and configuration file were provided to OpenLane to execute the RTL-to-GDSII flow.

During the initial implementation, the power distribution network generation failed because the automatically generated core area was too small to accommodate the required power grid.

To resolve this issue, the floorplanning configuration was modified by increasing the die and core dimensions. After updating the configuration, the OpenLane flow completed successfully.

## 4.1 Floorplanning

Floorplanning was performed to define the physical boundaries of the design. The die area, core area, input/output pin locations, and power distribution network were established during this stage.

The floorplan was configured to provide sufficient space for standard-cell placement and power routing.

## 4.2 Placement

During placement, the synthesized standard cells were arranged within the defined core area.

The placement process included global placement, detailed placement, and optimization to improve cell positioning and support timing requirements.

Placement timing reports were generated to analyze the design after cells were positioned.

## 4.3 Clock Tree Synthesis

Clock Tree Synthesis (CTS) was performed to create a clock distribution network for the sequential elements.

The CTS stage generated reports for maximum and minimum timing paths, clock skew, power, and timing summary information.

These reports were collected to study the clock distribution characteristics of the implemented design.

## 4.4 Routing

After CTS, global and detailed routing were performed to establish physical connections between the standard cells.

The routing stage generated timing reports, power reports, routing information, and design rule checking data.

The routing results were collected for physical implementation analysis.

## 5. Static Timing Analysis and Power Analysis

Static Timing Analysis (STA) was performed at different stages of the OpenLane implementation flow.

Timing reports were generated after synthesis, placement, CTS, routing, and parasitic extraction.

The reports include maximum-delay analysis, minimum-delay analysis, clock skew information, and timing summaries.

Power reports were also generated during the implementation process.

These reports provide information for evaluating the timing and power characteristics of the physical design.

## 6. Physical Verification

Physical verification was performed during the signoff stage.

Design Rule Checking (DRC) was used to evaluate the layout against the technology's physical design rules.

Layout Versus Schematic (LVS) verification was performed to compare the extracted layout connectivity with the circuit netlist.

The OpenLane flow generated DRC, LVS, and additional signoff reports.

These reports were retained for verification and documentation of the final physical implementation.

## 7. GDSII Layout Generation

After completing the implementation flow, the final GDSII layout was generated.

The resulting counter.gds file was opened using KLayout to inspect the physical layout.

The layout displayed the implemented standard-cell design, routing connections, and physical layers associated with the Sky130 technology.

A screenshot of the layout was captured for project documentation and GitHub presentation.

## 8. Results and Discussion

The 4-bit synchronous counter was successfully implemented from RTL to GDSII using open-source VLSI design tools.

The RTL was synthesized successfully using Yosys, and the physical implementation was completed using OpenLane with Sky130 technology.

The project generated functional simulation waveforms, synthesis reports, floorplanning reports, placement reports, CTS reports, routing reports, signoff reports, and the final GDSII layout.

One of the important challenges encountered during implementation was the power distribution network error caused by insufficient floorplan dimensions. This issue was resolved by modifying the physical design configuration.

The project provided practical experience in identifying implementation errors, analyzing tool reports, and completing the physical design flow.

## 9. Conclusion

The RTL-to-GDSII implementation of a 4-bit synchronous up counter was successfully completed using Verilog HDL, Yosys, OpenLane, and the Sky130 PDK.

The project helped develop a practical understanding of the major stages involved in digital ASIC design, including RTL development, verification, synthesis, floorplanning, placement, clock tree synthesis, routing, physical verification, and GDSII generation.

It also provided experience in using open-source EDA tools, analyzing synthesis and physical design reports, and resolving implementation challenges.

The completed design and its supporting reports provide a foundation for future work involving more complex RTL modules and power, performance, and area optimization.
