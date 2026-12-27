# Day 1 – Inception of Open-Source EDA, OpenLANE and Sky130 PDK

## 1. Introduction

Day 1 focused on understanding the fundamentals of Open-Source Electronic Design Automation (EDA), System-on-Chip (SoC) design, and the OpenLANE RTL-to-GDSII implementation flow.

The session introduced the open-source ASIC design ecosystem, Sky130 Process Design Kit (PDK), and the different stages involved in converting an RTL design into a physical chip layout.

Practical exploration was performed using the PicoRV32A design to understand the OpenLANE environment, design configuration files, synthesis outputs, and generated reports.

## 2. Introduction to Open-Source EDA

Electronic Design Automation (EDA) refers to software tools used for designing, simulating, synthesizing, verifying, and implementing electronic circuits.

Open-source EDA tools provide an accessible environment for learning and implementing semiconductor design workflows.

### Challenges in Open-Source EDA

Some important challenges discussed during the session include:

- **Tools Qualification:** Ensuring that EDA tools produce reliable and accurate results.
- **Tools Calibration:** Properly configuring tools for the required design flow.
- **Missing Tools:** Availability of all necessary tools required to complete the ASIC design process.

**Learning Outcome:**

Understood the importance of tool qualification, calibration, and availability when working with open-source EDA tools.

## 3. SoC Design and OpenLANE

### 3.1 Application Software and Hardware Layers

Studied the relationship between application software, system software, and hardware architecture.

Different software layers interact with the underlying hardware to execute applications and perform operations.

**Screenshot – Application System Software and Hardware Layers**

<img width="1305" height="707" alt="01_app_system_software_hardware_layers" src="https://github.com/user-attachments/assets/e5eeb878-d9d2-4d24-8974-9aafa3d56026" />


**Key Concepts:**

- Application Software
- System Software
- Hardware Architecture
- Software-Hardware Interaction

**Observation:**

Understood the relationship between software layers and hardware components in a computing system.

### 3.2 RTL-to-GDSII Design Flow

RTL-to-GDSII is the process of converting a Register Transfer Level (RTL) design into a physical layout suitable for semiconductor manufacturing.

**Screenshot – OpenLANE RTL-to-GDSII Flow**

<img width="798" height="537" alt="02_openlane_rtl_to_gdsii_flow" src="https://github.com/user-attachments/assets/0ee9d79c-d89c-47b4-8420-1c2aa16095a8" />


**Major Stages of the ASIC Design Flow:**

1. RTL Design
2. Synthesis
3. Floorplanning
4. Placement
5. Clock Tree Synthesis (CTS)
6. Routing
7. Physical Verification
8. GDSII Generation

**Understanding the Stages:**

- RTL Design describes the functionality of the digital hardware.
- Synthesis converts RTL into a gate-level netlist.
- Floorplanning defines the initial chip and core organization.
- Placement positions standard cells.
- CTS distributes the clock throughout the design.
- Routing establishes electrical connections between cells.
- Physical Verification checks the layout against applicable design rules.
- GDSII represents the final physical layout database.

**Observation:**

Gained an overview of the complete ASIC implementation process, from RTL description to physical layout generation.

### 3.3 Introduction to OpenLANE

OpenLANE is an open-source ASIC implementation flow that automates several stages of digital physical design.

It integrates different open-source EDA tools to implement RTL designs and generate physical layouts.

**Important Concepts:**

- Open-source ASIC implementation.
- RTL-to-GDSII automation.
- Standard-cell libraries.
- Technology-specific design configuration.
- Physical design and verification.

## 4. Getting Familiar with OpenLANE

This section involved exploring the OpenLANE environment, understanding its directory structure, and examining the files associated with the PicoRV32A design.

### 4.1 Exploring the OpenLANE Directory Structure

Linux commands are useful for navigating the working environment and examining design files.

**Commands:**

Check the current working directory:

```bash
pwd
```

List files and directories:

```bash
ls
```

Display detailed file information:

```bash
ls -l
```

Display files in time-based order:

```bash
ls -ltr
```

Explore the directory structure:

```bash
find . -maxdepth 2 -type d
```

**Observation:**

These commands help identify the working directory and understand the organization of the OpenLANE environment.

### 4.2 PicoRV32A Design Configuration – config.tcl

The PicoRV32A design configuration was explored to understand the parameters used by OpenLANE during the implementation process.

The `config.tcl` file contains design-specific configuration parameters required by the flow.

**Commands:**

```bash
pwd
ls -l
cat config.tcl
```

To inspect the file page by page:

```bash
less config.tcl
```

**Screenshot – PicoRV32A Design Configuration**

<img width="1920" height="923" alt="03_picorv32a_design_config_tcl" src="https://github.com/user-attachments/assets/e9f18036-aeba-419a-b23a-7c192370e79d" />


**Observation:**

Understood the role of the design configuration file and how design-specific parameters are organized for OpenLANE.

### 4.3 Timing Constraints – SDC Configuration

SDC stands for Synopsys Design Constraints.

It is used to specify timing requirements and constraints for the digital design.

These constraints are important for timing analysis and implementation.

**Commands:**

Locate SDC files:

```bash
find . -type f -name "*.sdc"
```

Inspect the SDC file:

```bash
cat config.sdc
```

Alternatively:

```bash
less config.sdc
```

**Screenshot – PicoRV32A SCL Configuration**

<img width="1920" height="923" alt="04_picorv32a_scl_config_tcl" src="https://github.com/user-attachments/assets/4936f0cf-b3b5-4fde-943f-cf08812d4257" />


**Observation:**

Understood the importance of timing constraints in defining the required timing conditions of a digital design.

### 4.4 Merged LEF File

LEF stands for Library Exchange Format.

It contains physical information about standard cells, including their physical dimensions and layout-related information required during physical implementation.

**Command to locate LEF files:**

```bash
find . -type f -name "*.lef"
```

**Screenshot – PicoRV32A Merged LEF File**

<img width="1920" height="923" alt="05_picorv32a_merged_lef_file" src="https://github.com/user-attachments/assets/28d7613b-ff96-4439-9a67-5ef922ebe94b" />


**Observation:**

Understood the role of LEF files in providing physical library information required by physical design tools.

### 4.5 OpenLANE Run Configuration

Explored the run configuration file and its role in managing the design implementation process.

Tcl configuration files are used to define parameters and configure the OpenLANE environment.

**Commands:**

Locate Tcl configuration files:

```bash
find . -type f -name "*.tcl"
```

Inspect a configuration file:

```bash
cat <configuration_file>.tcl
```

**Screenshot – PicoRV32A Run Configuration**

<img width="1920" height="923" alt="06_picorv32a_run_config_tcl" src="https://github.com/user-attachments/assets/e8ff36fd-3fea-4cbd-896e-9af5ee62eec2" />


**Observation:**

Gained an understanding of how configuration files are organized and used within the OpenLANE environment.

## 5. Synthesis and Generated Outputs

Synthesis converts an RTL description into a gate-level representation using the target standard-cell library.

The PicoRV32A synthesis outputs were explored to understand the generated netlist, cell statistics, and timing reports.

### 5.1 Synthesized Verilog Netlist

The synthesized netlist represents the digital design using logic cells and their interconnections.

It provides a gate-level representation of the original RTL design.

**Command to locate Verilog files:**

```bash
find . -type f -name "*.v"
```

Inspect a particular netlist:

```bash
less <netlist_file>.v
```

**Screenshot – PicoRV32A Synthesis Netlist**

<img width="1920" height="923" alt="07_picorv32a_synthesis_netlist_verilog" src="https://github.com/user-attachments/assets/91cd884f-504f-4809-b15f-63ca3ee1f9f1" />


**Observation:**

Understood how RTL functionality is represented through technology-mapped logic cells in the synthesized Verilog netlist.

### 5.2 Synthesis Cell Statistics

Cell statistics provide information about the standard cells used in the synthesized design.

They help understand the composition and complexity of the synthesized circuit.

**Important Parameters:**

- Total number of synthesized cells.
- Types of standard cells used.
- Distribution of logic cells.
- Hardware resource utilization.

**Screenshot – PicoRV32A Synthesis Cell Statistics**

<img width="1920" height="923" alt="08_picorv32a_synthesis_cell_stats" src="https://github.com/user-attachments/assets/37091a7c-3d4f-4505-8ac4-e72f9ac283b9" />


**Observation:**

Learned how synthesis cell statistics provide an overview of the hardware resources used in the design.

### 5.3 Synthesis Timing Report

Timing analysis is an important part of digital ASIC design.

The synthesis timing report provides information about the timing characteristics of the synthesized circuit.

**Important Timing Parameters:**

- Clock Period
- Data Arrival Time
- Data Required Time
- Setup Timing
- Slack

**Screenshot – PicoRV32A Synthesis Timing Report**

<img width="1920" height="923" alt="09_picorv32a_synthesis_timing_report" src="https://github.com/user-attachments/assets/3b99fe18-d6dd-4b51-82ad-305d8d6851a2" />


**Observation:**

Understood the importance of timing reports in evaluating whether a design satisfies its specified timing constraints.

### 5.4 OpenLANE Run Results and Reports

OpenLANE organizes generated outputs into different directories during the implementation process.

The run directories contain reports, intermediate outputs, and other files generated during the design flow.

**Commands:**

Locate run directories:

```bash
find . -type d -name "runs"
```

List directory contents:

```bash
ls -ltr
```

Explore the directory structure:

```bash
find . -maxdepth 4 -type d
```

**Screenshot – OpenLANE Run Results and Reports Directories**

<img width="1920" height="923" alt="10_openlane_run_results_reports_dirs" src="https://github.com/user-attachments/assets/2518ba53-fc42-46a5-acad-b1265cc865f3" />


**Observation:**

Explored the organization of OpenLANE run directories and understood where generated implementation results and reports are stored.

## 6. Important Linux Commands – Day 1

| Command | Purpose |
|---|---|
| `pwd` | Display current working directory |
| `ls` | List files and directories |
| `ls -l` | Display detailed file information |
| `ls -ltr` | List files by modification time |
| `cd` | Change directory |
| `mkdir` | Create a directory |
| `cat` | Display file contents |
| `less` | Read files page by page |
| `find` | Search for files and directories |
| `grep` | Search for matching text |
| `tree` | Display directory structure (if installed) |

## 7. Key Learnings

Through Day 1, I gained an understanding of:

- Fundamentals of open-source EDA tools.
- Software and hardware architectural layers.
- System-on-Chip design concepts.
- RTL-to-GDSII implementation flow.
- Introduction to OpenLANE and Sky130 PDK.
- OpenLANE directory structure and design preparation.
- PicoRV32A design configuration files.
- SDC timing constraints.
- LEF physical library information.
- Synthesized Verilog netlists.
- Standard-cell statistics and timing reports.
- Organization of OpenLANE run directories.

## 8. Conclusion

Day 1 established the foundation for understanding the open-source ASIC design ecosystem and the RTL-to-GDSII implementation process.

The combination of theoretical concepts and practical exploration of the PicoRV32A design provided initial exposure to OpenLANE configuration files, synthesis outputs, and design reports.

This session provided a starting point for further exploration of digital ASIC implementation using the Sky130 PDK and open-source EDA tools.

---

**Workshop:** OpenLANE Sky130 Workshop

**Day:** 01

**Focus:** Inception of Open-Source EDA, OpenLANE and Sky130 PDK

**Technology:** Sky130 PDK

**Design Explored:** PicoRV32A
