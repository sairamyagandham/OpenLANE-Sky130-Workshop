# Day 4 – Pre-Layout Timing Analysis and Importance of a Good Clock Tree | SKY130

## Overview

Day 4 focused on understanding timing analysis, timing constraints, delay modelling and Clock Tree Synthesis (CTS) in the VLSI physical design flow.

The sessions covered timing modelling using delay tables, LEF and Liberty files, Static Timing Analysis (STA), setup and hold timing analysis, clock jitter, clock skew and clock tree implementation.

Practical sessions involved working with the SKY130 standard-cell library, configuring timing constraints for the PicoRV32A design and examining timing reports using OpenSTA.

The main objective was to understand how timing information is represented, analyzed and optimized before and during physical implementation.

---

## 1. Timing Modelling Using Delay Tables

Timing modelling is important for predicting the delay of standard cells and understanding their impact on circuit performance.

Standard-cell timing information is generally represented using lookup tables in Liberty (`.lib`) files.

These tables describe the timing characteristics of cells under different input transition times and output loads.

### Important Timing Parameters

- Cell delay: Time taken by a cell to respond to an input transition.
- Input transition: The rise or fall time of an input signal.
- Output load: The capacitive load connected to the output.
- Rise time: Time taken by a signal to transition from LOW to HIGH.
- Fall time: Time taken by a signal to transition from HIGH to LOW.

### Delay Table Representation

Delay tables are used by timing analysis tools to estimate the propagation delay of standard cells.

The delay depends on factors such as input slew and output capacitance.

**Screenshot 01 – SKY130 Inverter Layout**

<img width="1920" height="923" alt="01_magic_sky130_inv_layout" src="https://github.com/user-attachments/assets/d878c063-6e72-4e14-8eb5-94c92d9c5d33" />


---

## 2. LEF and Technology Information

LEF (Library Exchange Format) contains physical information about standard cells and technology layers.

It is used by physical design tools to understand the physical dimensions and placement requirements of cells.

### Important Information in LEF

- Metal layer definitions.
- Routing layer information.
- Standard-cell dimensions.
- Pin locations.
- Placement site definitions.
- Routing tracks.

### Routing Tracks

Routing tracks define the preferred locations and directions for routing interconnections across different metal layers.

Understanding the track information is important for physical placement and routing.

**Screenshot 02 – SKY130 Standard-Cell Track Information**

<img width="1920" height="923" alt="02_sky130_fd_sc_hd_tracks_info" src="https://github.com/user-attachments/assets/6e7e9897-6992-426c-afc6-471dd0e48b92" />


### Grid Configuration in MAGIC

The layout grid provides the coordinate reference used to position physical layout objects.

Correct grid configuration is important for maintaining alignment with the technology manufacturing rules.

**Screenshot 03 – MAGIC SKY130 Inverter Grid Configuration**

<img width="1920" height="923" alt="03_magic_sky130_inv_grid_configured" src="https://github.com/user-attachments/assets/11d6476f-7881-4a21-ae29-23ea3a3d968a" />


### Text and Port Labelling

Proper port labelling is important for identifying electrical connections in the layout.

Labels associate physical layout regions with logical signal names.

**Screenshot 04 – MAGIC Text and Port A Label**

<img width="1920" height="923" alt="04_magic_texthelper_port_A_label" src="https://github.com/user-attachments/assets/c5543542-be48-4a5e-bc78-fafb2f127a54" />


---

## 3. Standard-Cell LEF and Liberty File Generation

Standard-cell physical and timing information is required for physical design and timing analysis.

Two important file formats used in this process are LEF and Liberty.

### LEF Macro Definition

A LEF macro definition describes the physical properties of a standard cell.

It contains information such as:

- Cell name.
- Cell dimensions.
- Pin definitions.
- Pin directions.
- Physical layer information.
- Placement characteristics.

**Screenshot 05 – SKY130 Inverter LEF Macro Definition**

<img width="1920" height="923" alt="05_sky130_vsdinv_lef_macro_definition" src="https://github.com/user-attachments/assets/d137e366-73a5-486b-8bfc-33bcffbead5f" />


### Liberty File

The Liberty file (`.lib`) contains the electrical and timing characteristics of standard cells.

It provides information such as:

- Cell functionality.
- Timing arcs.
- Propagation delay.
- Setup and hold requirements.
- Input capacitance.
- Output characteristics.
- Power information.

The timing engine uses this information to perform timing analysis.

**Screenshot 06 – SKY130 Standard-Cell Liberty File**

<img width="1920" height="923" alt="06_sky130_fd_sc_hd_tt_025C_1v80_lib" src="https://github.com/user-attachments/assets/e3cd2ff9-c528-424b-97a5-3edf79f056b7" />


### Technology LEF Site Definitions

Technology LEF describes the physical technology information required by implementation tools.

Site definitions specify the standard placement sites used for positioning standard cells.

**Screenshot 07 – SKY130 Technology LEF Site Definitions**

<img width="1920" height="923" alt="07_sky130_tech_lef_site_definitions" src="https://github.com/user-attachments/assets/0f4c055e-e9d9-452e-85d9-97f3fb44ebb8" />


---

## 4. Understanding Placement and Pre-Layout Timing Analysis

Placement determines the physical locations of standard cells within the core region.

The physical positions of cells influence interconnection lengths, parasitic capacitance and resistance, which can affect timing performance.

### PicoRV32A Placement Layout

The PicoRV32A design was examined to understand the physical arrangement of standard cells.

The placement layout provides a view of the distribution of cells within the core region.

**Screenshot 08 – MAGIC PicoRV32A Placement Layout**

<img width="1920" height="923" alt="08_magic_picorv32a_placement_layout" src="https://github.com/user-attachments/assets/e42a832b-178a-44b4-8d88-d3ff718ff9c0" />


### Static Timing Analysis

Static Timing Analysis (STA) verifies whether a digital circuit satisfies its timing requirements.

It analyzes timing paths without applying functional input vectors.

STA examines:

- Startpoints and endpoints.
- Data arrival time.
- Required arrival time.
- Cell delays.
- Net delays.
- Setup and hold requirements.
- Timing slack.

### Pre-STA Configuration

Before running timing analysis, the timing environment must be configured with the required design and technology information.

The pre-STA configuration includes the required library files, synthesized netlist and timing constraints.

**Screenshot 09 – OpenSTA Pre-STA Configuration Script**

<img width="1920" height="923" alt="09_opensta_pre_sta_conf_script" src="https://github.com/user-attachments/assets/b6993983-9f3a-4df0-89fa-6bba7c6ad78d" />


---

## 5. Timing Constraints using SDC

SDC (Synopsys Design Constraints) is used to specify the timing requirements of a digital design.

These constraints guide synthesis, placement, clock implementation and timing analysis.

### Important SDC Constraints

- Clock definition.
- Clock period.
- Input delay.
- Output delay.
- Input transition.
- Output load.
- Clock uncertainty.
- False paths and multicycle paths, where applicable.

### Creating a Clock Constraint

A basic SDC clock definition is:

```tcl
create_clock -name core_clk -period 10.0 [get_ports clk]
```

Here:
- `core_clk` is the clock name.
- `10.0` represents the clock period in nanoseconds.
- `clk` is the clock input port.

### Input and Output Delay Constraints

```tcl
set_input_delay 1.0 -clock core_clk [all_inputs]
```

```tcl
set_output_delay 1.0 -clock core_clk [all_outputs]
```

These are illustrative constraint examples. Actual constraints should be applied to the appropriate ports and should exclude clock ports where necessary.

**Screenshot 10 – PicoRV32A Base SDC Timing Constraints**

<img width="1920" height="923" alt="10_picorv32a_my_base_sdc_constraints png" src="https://github.com/user-attachments/assets/d5af99b2-81f8-411c-9b06-bdd27f1b72cf" />


### Clock Uncertainty

Clock uncertainty accounts for timing variations such as clock jitter and other uncertainties in clock arrival.

Example:

```tcl
set_clock_uncertainty 0.2 [get_clocks core_clk]
```

**Screenshot 11 – PicoRV32A SDC Constraint Configuration**

<img width="1920" height="923" alt="11_picorv32a_my_base_sdc_constraints_vim" src="https://github.com/user-attachments/assets/5b2b9531-d5fc-4f89-904a-ccc64688afa6" />


---

## 6. Timing Slack Analysis using OpenSTA

Timing slack indicates the difference between the required arrival time and actual arrival time of a signal.

\[
Slack = Required\ Arrival\ Time - Actual\ Arrival\ Time
\]

### Types of Timing Slack

**Positive Slack**

The signal arrives before the required timing limit. The timing requirement is satisfied for that path.

**Negative Slack**

The signal arrives later than the required timing limit. The path violates its timing requirement.

### Setup Timing Analysis

Setup analysis checks whether the data reaches the destination flip-flop sufficiently before the active clock edge.

A setup violation occurs when the data arrives too late.

### Hold Timing Analysis

Hold analysis checks whether the data remains stable for the required time after the active clock edge.

A hold violation occurs when the data changes too early.

### OpenSTA Timing Reports

OpenSTA can be used to examine timing paths and identify violations.

Useful commands include:

```tcl
report_checks
```

```tcl
report_checks -path_delay max
```

```tcl
report_checks -path_delay min
```

```tcl
report_wns
```

```tcl
report_tns
```

Where:

- WNS: Worst Negative Slack.
- TNS: Total Negative Slack.
- Maximum path analysis: Used for setup timing.
- Minimum path analysis: Used for hold timing.

**Screenshot 12 – OpenSTA Timing Slack and Net Report**

<img width="1920" height="923" alt="12_opensta_timing_slack_and_report_net_12207" src="https://github.com/user-attachments/assets/f66fce45-a1ea-4877-af19-dc4e409aea59" />


### Post-ECO Timing Analysis

ECO (Engineering Change Order) involves modifying the implementation to address design issues without restarting the entire design process.

Timing analysis after an ECO helps evaluate whether the modifications have improved timing performance.

**Screenshot 13 – OpenSTA Post-ECO Timing Slack, TNS and WNS**

<img width="1920" height="923" alt="13_opensta_post_eco_timing_slack_tns_wns" src="https://github.com/user-attachments/assets/c46c79f7-53f6-479b-8ba1-7d2d98336f8b" />

---

## 7. PicoRV32A Synthesis Netlist Analysis

The synthesized netlist represents the logical implementation of the RTL design using standard-cell instances.

It provides the structural information required for subsequent physical design and timing analysis.

### Understanding Netlist Ports

The netlist contains input and output ports that define the external connections of the design.

Inspecting the netlist helps understand the design hierarchy, cell instances and connectivity.

**Screenshot 14 – PicoRV32A Synthesis Netlist Ports**

<img width="1920" height="923" alt="14_picorv32a_synthesis_netlist_ports" src="https://github.com/user-attachments/assets/a9b83562-003d-4878-84c2-216833413c66" />


### Netlist Directory Structure

The generated synthesis files are stored in the OpenLANE run directory.

These files are used in later physical design and timing analysis stages.

**Screenshot 15 – PicoRV32A Synthesis Netlist Directory**

<img width="1920" height="923" alt="15_picorv32a_synthesis_results_directory png" src="https://github.com/user-attachments/assets/1fa4c647-9bba-4cad-b3fe-0cde7a029be4" />

---

## 8. Clock Tree Synthesis (CTS)

Clock Tree Synthesis is an important stage in physical design.

The primary objective of CTS is to distribute the clock signal from its source to all sequential elements while controlling clock skew and insertion delay.

### Why is Clock Tree Synthesis Required?

A clock signal must reach multiple sequential elements across the chip.

Without a properly designed clock distribution network, different registers may receive the clock at different times.

CTS introduces clock buffers and organizes the clock network to achieve more balanced clock distribution.

### Important CTS Concepts

**Clock Skew**

Clock skew is the difference in clock arrival times at different sequential elements.

**Clock Latency**

Clock latency is the time taken by the clock signal to travel from its source to a destination.

**Clock Insertion Delay**

Clock insertion delay represents the delay introduced by the clock distribution network.

**Clock Jitter**

Clock jitter refers to variations in the timing of clock edges from their expected positions.

**Clock Buffering**

Clock buffers are inserted to improve clock signal distribution and drive the clock loads.

### Simple Clock Tree Representation

```text
                 Clock Source
                      |
                 Clock Buffer
                  /       \
             Buffer      Buffer
              /  \        /  \
            FF1  FF2    FF3  FF4
```

### Clock Tree Configuration

Clock tree configuration involves specifying implementation parameters such as clock buffers, clock routing and other CTS-related settings.

A basic OpenLANE interactive flow command for the CTS stage is:

```tcl
run_cts
```

The actual CTS settings depend on the design configuration and available clock buffer cells.

**Screenshot 16 – OpenLANE Tcl Commands for Core Dimensions and CTS**

<img width="1920" height="923" alt="16_openlane_tcl_commands_set_core_dims_simple_cts" src="https://github.com/user-attachments/assets/c14c0f72-4dbc-4144-aef6-d96f5188fba2" />


### Setup Timing Analysis with a Single Clock

Setup timing analysis evaluates the data path between sequential elements under the defined clock conditions.

**Screenshot 17 – Setup Timing Analysis Single Clock Diagram**

<img width="1302" height="722" alt="17_setup_analysis_single_clock_diagram" src="https://github.com/user-attachments/assets/37b8022d-2a30-4b9b-8f01-854d38ef6b19" />


---

## 9. CTS Timing Analysis and Clock Buffer Inspection

After CTS, the clock distribution network can be examined to understand the inserted clock buffers and their effect on timing.

### Clock Tree Verification

Clock tree verification helps check whether the clock network has been implemented correctly.

Important parameters include:

- Clock insertion delay.
- Clock skew.
- Clock buffer count.
- Clock distribution paths.
- Setup and hold timing.
- Clock network connectivity.

### Post-CTS Timing Slack

After CTS, timing analysis is performed again to understand the impact of the clock distribution network on the timing paths.

**Screenshot 18 – OpenSTA CTS Slack and Clock Buffer List**

<img width="1920" height="923" alt="18_opensta_cts_slack_and_clk_buffer_list" src="https://github.com/user-attachments/assets/df26107c-113e-43f8-879c-49ff31625060" />


### Clock Skew and Buffer List

Clock skew analysis helps identify differences in clock arrival times at different endpoints.

The clock buffer list provides information about the buffers used in the clock distribution network.

**Screenshot 19 – OpenSTA Clock Skew and Buffer List Update**

<img width="1920" height="923" alt="19_opensta_report_clock_skew_and_buffer_list_update" src="https://github.com/user-attachments/assets/be6c592a-7bd0-4463-addb-f443588c7fde" />


---

## 10. Useful Commands Summary

### Navigate to the OpenLANE Working Directory

```bash
cd ~/Desktop/work/tools/openlane_working_dir/openlane
```

### Locate Design Files

```bash
find designs/picorv32a -type f
```

### Locate Liberty Files

```bash
find . -type f -name "*.lib"
```

### Locate LEF Files

```bash
find . -type f -name "*.lef"
```

### Locate SDC Files

```bash
find designs/picorv32a -type f -name "*.sdc"
```

### Locate Synthesis Netlists

```bash
find designs/picorv32a/runs -type f -name "*.v"
```

### Locate Timing Reports

```bash
find designs/picorv32a/runs -type f | grep -E 'sta|timing|cts'
```

### OpenSTA Timing Commands

```tcl
report_checks
report_wns
report_tns
```

### OpenLANE Physical Design Commands

```tcl
run_placement
run_cts
```

*Note: The OpenLANE commands above are interactive flow commands. The OpenSTA reporting commands must be executed in a properly initialized OpenSTA session. File locations and command availability depend on the installed flow version.*

---

## 11. Key Learnings

Through Day 4 of the SKY130 workshop, I gained an understanding of:

1. Timing modelling using standard-cell delay tables.
2. Physical information represented in LEF files.
3. Liberty files and standard-cell timing characteristics.
4. Routing tracks and technology site definitions.
5. Standard-cell macro definitions.
6. Static Timing Analysis and timing constraints.
7. Setup and hold timing analysis.
8. Clock period, clock uncertainty and clock jitter.
9. Timing slack, WNS and TNS.
10. PicoRV32A synthesis netlist inspection.
11. Clock Tree Synthesis and clock distribution.
12. Clock skew, clock latency and clock insertion delay.
13. Post-CTS timing analysis and clock buffer inspection.

---

## Conclusion

Day 4 provided practical exposure to timing analysis and clock distribution in the digital physical design flow.

Understanding timing models, LEF and Liberty files, SDC constraints and OpenSTA reports helped establish the importance of timing verification in ASIC implementation.

The sessions on setup and hold analysis, clock jitter, clock skew and Clock Tree Synthesis provided valuable insight into how clock distribution affects the overall timing performance of a digital design.

The practical exploration of the PicoRV32A design helped connect synthesis, physical implementation and timing analysis.

**Continuing the journey towards understanding the complete RTL-to-GDSII flow using SKY130 and OpenLANE.**

---

**Tools and Technologies:** SKY130 PDK | OpenLANE | OpenSTA | MAGIC | Tcl | LEF | Liberty | SDC | Linux
