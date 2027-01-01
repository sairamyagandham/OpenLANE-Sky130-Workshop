# OpenLANE–Sky130 Workshop | Advanced Physical Design

\<p align="center">   \<img src="[https://img.shields.io/badge/PDK-SkyWater%20130nm-blue](https://img.shields.io/badge/PDK-SkyWater%20130nm-blue)" />   \<img src="[https://img.shields.io/badge/Flow-RTL%20to%20GDSII-green](https://img.shields.io/badge/Flow-RTL%20to%20GDSII-green)" />   \<img src="[https://img.shields.io/badge/EDA-Open%20Source-orange](https://img.shields.io/badge/EDA-Open%20Source-orange)" />   \<img src="[https://img.shields.io/badge/Workshop-5%20Days-purple](https://img.shields.io/badge/Workshop-5%20Days-purple)" /> \</p>

## Overview

This repository documents my hands-on learning and practical implementation of the **Advanced Physical Design using OpenLANE and Sky130 PDK** workshop.

The workshop focuses on understanding the ASIC physical design flow, exploring open-source EDA tools, and working through important stages of RTL-to-GDSII implementation.

Across five days, I explored the OpenLANE design environment, SkyWater 130nm Process Design Kit (PDK), chip floorplanning, standard-cell libraries, CMOS inverter design, timing analysis, clock tree synthesis, power distribution, routing, and physical design concepts.

The repository contains day-wise documentation, practical commands, terminal outputs, and screenshots captured during the exercises.

**Repository:** [OpenLANE-Sky130-Workshop](https://github.com/sairamyagandham/OpenLANE-Sky130-Workshop)

---

## Table of Contents

1. [Objectives](#objectives)
2. [Technology Stack](#technology-stack)
3. [Understanding the RTL-to-GDSII Flow](#understanding-the-rtl-to-gdsii-flow)
4. [Workshop Structure](#workshop-structure)
5. [Day 1 – Introduction to Open-Source EDA, OpenLANE and Sky130 PDK](#day-1--introduction-to-open-source-eda-openlane-and-sky130-pdk)
6. [Day 2 – Floorplanning and Standard-Cell Libraries](#day-2--floorplanning-and-standard-cell-libraries)
7. [Day 3 – CMOS Inverter Design and Characterization](#day-3--cmos-inverter-design-and-characterization)
8. [Day 4 – Timing Analysis and Clock Tree Synthesis](#day-4--timing-analysis-and-clock-tree-synthesis)
9. [Day 5 – Power Distribution, Routing and Timing Analysis](#day-5--power-distribution-routing-and-timing-analysis)
10. [Key Learnings](#key-learnings)
11. [Repository Structure](#repository-structure)
12. [References](#references)
13. [Acknowledgements](#acknowledgements)

---

## Objectives

- Understand the fundamentals of ASIC design and physical implementation.
- Explore the OpenLANE RTL-to-GDSII automation flow.
- Become familiar with the SkyWater 130nm PDK and its technology files.
- Understand floorplanning, placement, and power planning.
- Study standard-cell design and characterization.
- Perform CMOS inverter layout exploration using Magic.
- Understand SPICE netlist extraction and circuit simulation using ngspice.
- Explore static timing analysis and clock tree synthesis.
- Understand power distribution network generation and routing.
- Interpret physical design outputs, routing guides, and timing reports.

---

## Technology Stack

| Technology / Tool   | Purpose                                     |
| ------------------- | ------------------------------------------- |
| OpenLANE            | Automated RTL-to-GDSII implementation flow  |
| SkyWater SKY130 PDK | Open-source 130nm process design kit        |
| Yosys               | RTL synthesis                               |
| ABC                 | Logic optimization and technology mapping   |
| OpenROAD            | Physical design implementation              |
| OpenSTA             | Static timing analysis                      |
| Magic               | Layout editing and physical verification    |
| ngspice             | Circuit-level simulation                    |
| TritonCTS           | Clock tree synthesis                        |
| TritonRoute         | Detailed routing                            |
| Netgen              | Layout-versus-schematic verification        |
| Linux / Ubuntu      | Development environment                     |
| Tcl                 | OpenLANE interactive commands and scripting |

---

## Understanding the RTL-to-GDSII Flow

RTL-to-GDSII is the process of transforming a behavioral or structural RTL description into a physical layout that can be used for semiconductor fabrication.

The major stages include:

1. **RTL Design:** Describes the digital circuit functionality using Verilog or another hardware description language.
2. **Synthesis:** Converts RTL into a gate-level netlist.
3. **Floorplanning:** Defines the core and die dimensions, aspect ratio, utilization, and placement constraints.
4. **Placement:** Determines the physical locations of standard cells.
5. **Clock Tree Synthesis:** Builds the clock distribution network.
6. **Power Distribution Network:** Creates the power and ground network.
7. **Routing:** Establishes physical interconnections between design components.
8. **Parasitic Extraction and Timing Analysis:** Evaluates the impact of interconnect parasitics on circuit timing.
9. **Physical Verification:** Checks design-rule compliance and connectivity.
10. **GDSII Generation:** Produces the final layout database.

### RTL-to-GDSII flow overview

```text
             RTL Design
                 |
                 v
              Synthesis
                 |
                 v
             Floorplanning
                 |
                 v
              Placement
                 |
                 v
        Clock Tree Synthesis
                 |
                 v
          Power Distribution
                 |
                 v
               Routing
                 |
                 v
        Parasitic Extraction
                 |
                 v
          Timing Analysis
                 |
                 v
         Physical Verification
                 |
                 v
             GDSII Output
```

OpenLANE automates several of these implementation stages by integrating open-source EDA tools and flow scripts.

---

## Workshop Structure

The workshop is organized into five practical learning modules.

| Day   | Focus Area                                                    |
| ----- | ------------------------------------------------------------- |
| Day 1 | Introduction to open-source EDA, OpenLANE and Sky130 PDK      |
| Day 2 | Good vs. bad floorplanning and standard-cell libraries        |
| Day 3 | CMOS inverter design using Magic and ngspice characterization |
| Day 4 | Pre-layout timing analysis and clock tree synthesis           |
| Day 5 | Power distribution, routing, and timing analysis              |

---

## Day 1 – Introduction to Open-Source EDA, OpenLANE and Sky130 PDK

### Objective

To understand the open-source EDA ecosystem, become familiar with the OpenLANE framework, and explore the SkyWater 130nm PDK.

### Topics Covered

- Introduction to semiconductor design and SoC architecture.
- Overview of the RTL-to-GDSII implementation flow.
- Introduction to open-source EDA tools.
- Understanding the SkyWater 130nm PDK.
- Exploring the PDK directory structure.
- Understanding the OpenLANE environment.
- Invoking OpenLANE in interactive mode.
- Preparing a design for synthesis.
- Exploring synthesis outputs and reports.

### Important Concepts

**OpenLANE**

OpenLANE is an automated RTL-to-GDSII implementation flow that integrates tools such as Yosys, OpenROAD, Magic, Netgen, and other utilities.

**SkyWater SKY130 PDK**

The SKY130 PDK provides the technology information required for designing and implementing integrated circuits using the SkyWater 130nm process.

The `sky130_fd_sc_hd` library is a high-density standard-cell library used in the workshop environment.

### Practical Commands

Navigate to the OpenLANE directory:

```bash
cd ~/Desktop/work/tools/openlane_working_dir/openlane
```

Start OpenLANE in interactive mode:

```bash
./flow.tcl -interactive
```

Inside the OpenLANE Tcl prompt, load the package:

```tcl
package require openlane 0.9
```

Prepare the reference design:

```tcl
prep -design picorv32a
```

Run synthesis:

```tcl
run_synthesis
```

*Note: These commands illustrate the interactive flow. The exact package version and command availability depend on the installed OpenLANE environment.*

### Practical Work

The Day 1 exercises focus on exploring the tool environment, understanding the PDK structure, preparing the reference design, and examining synthesis results.

**Screenshots and terminal outputs:** Refer to the [DAY1 folder](DAY1/).

---

## Day 2 – Floorplanning and Standard-Cell Libraries

### Objective

To understand the importance of floorplanning and explore the role of standard-cell libraries in physical design.

### Topics Covered

- Chip floorplanning fundamentals.
- Die area and core area.
- Aspect ratio and utilization factor.
- Pre-placed cells and macros.
- Decoupling capacitors.
- Power planning.
- I/O pin placement.
- Introduction to standard-cell libraries.
- Cell design and characterization flow.

### Important Concepts

**Floorplanning**

Floorplanning is the stage where the overall physical organization of a chip is planned. It defines the core and die dimensions and establishes the initial arrangement of major design components.

**Aspect Ratio**

Aspect ratio represents the relationship between the height and width of the core.

[
\text{Aspect Ratio}=\frac{\text{Height}}{\text{Width}}
]

**Utilization Factor**

Utilization indicates how much of the core area is occupied by standard cells.

[
\text{Utilization}=
\frac{\text{Standard Cell Area}}{\text{Core Area}}
\times 100
]

**Decoupling Capacitors**

Decoupling capacitors help reduce local power-supply noise by providing charge during transient current demand.

**Standard-Cell Libraries**

Standard-cell libraries contain reusable logic cells such as inverters, buffers, NAND gates, NOR gates, and flip-flops. Their physical and timing characteristics are represented through technology files and Liberty models.

### Practical Work

The Day 2 exercises focus on understanding floorplan parameters, examining physical design layouts, and exploring standard-cell library information.

**Screenshots and terminal outputs:** Refer to the [DAY2 folder](DAY2/).

---

## Day 3 – CMOS Inverter Design and Characterization

### Objective

To understand the CMOS inverter design flow, create a layout using Magic, and explore circuit simulation and characterization using ngspice.

### Topics Covered

- CMOS fabrication process.
- NMOS and PMOS transistor operation.
- CMOS inverter architecture.
- Layout design using Magic.
- Design-rule constraints.
- SPICE netlist extraction.
- Transient response analysis using ngspice.
- Delay and output waveform characterization.

### Important Concepts

**CMOS Inverter**

A CMOS inverter consists of a PMOS transistor and an NMOS transistor connected to form an inverting logic stage.

When the input is LOW, the output is HIGH. When the input is HIGH, the output is LOW.

**Layout Design**

The physical layout represents the geometrical implementation of the circuit using the layers defined by the PDK.

**SPICE Netlist**

A SPICE netlist describes the circuit components, their connections, model information, and simulation parameters.

**Transient Analysis**

Transient analysis evaluates how circuit voltages and currents change over time.

### Practical Work

The Day 3 exercises focus on CMOS inverter layout exploration, extraction of circuit information, and simulation-based characterization.

**Screenshots and terminal outputs:** Refer to the [DAY3 folder](DAY3/).

---

## Day 4 – Timing Analysis and Clock Tree Synthesis

### Objective

To understand timing analysis, delay modeling, and the importance of clock distribution in synchronous digital designs.

### Topics Covered

- Timing constraints and timing paths.
- Setup time and hold time.
- Clock period and clock frequency.
- Timing analysis using OpenSTA.
- Ideal clock assumptions.
- Clock tree synthesis.
- Clock skew and clock latency.
- Pre-layout timing analysis.
- Timing analysis with a real clock network.

### Important Concepts

**Static Timing Analysis**

Static Timing Analysis (STA) checks whether timing requirements are satisfied by analyzing timing paths without applying functional input test vectors.

**Setup Time**

Setup time is the minimum duration for which data must remain stable before the active clock edge.

**Hold Time**

Hold time is the minimum duration for which data must remain stable after the active clock edge.

**Clock Tree Synthesis**

Clock Tree Synthesis (CTS) builds a clock distribution network to deliver the clock signal to sequential elements while managing clock latency and skew.

**Clock Skew**

Clock skew is the difference in clock arrival times at different sequential elements.

### Practical Work

The Day 4 exercises focus on timing constraints, timing reports, clock distribution, and the role of CTS in physical implementation.

**Screenshots and terminal outputs:** Refer to the [DAY4 folder](DAY4/).

---

## Day 5 – Power Distribution, Routing and Timing Analysis

### Objective

To understand power distribution network generation, routing algorithms, routing guides, and timing analysis in the physical design flow.

### Topics Covered

- Power distribution network generation.
- Understanding power and ground connections.
- Routing fundamentals.
- Lee's maze-routing algorithm.
- Global routing and detailed routing.
- TritonRoute.
- Routing guides and topology.
- OpenLANE interactive commands.
- OpenSTA timing reports.
- Timing-path analysis.

### 1. Maze Routing – Lee's Algorithm

Lee's algorithm is a grid-based maze-routing algorithm used to find a valid path between a source and a destination.

The algorithm explores possible paths through a routing grid and identifies a connected path while avoiding blocked locations.

The exercises demonstrate:

- Initializing the routing grid.
- Exploring possible paths.
- Finding a valid route.
- Handling blocked paths.
- Searching for alternative routes.

**Step 1 – Maze-routing exploration**



**Step 2 – Valid path found**



**Step 3 – Blocked path and retry**



### 2. Physical Design Routing and Chip Layout

Routing establishes the physical interconnections between standard cells, macros, and I/O terminals.

The physical layout combines the placement of cells, routing tracks, power structures, and other implementation details.



### 3. Chip Floorplan, Power Grid and Padframe

The power distribution network provides power and ground connections throughout the design.

The PDN consists of power structures such as rings, straps, and rails that distribute supply connections across the chip.



### 4. Generating the Power Distribution Network

In the OpenLANE interactive environment, the following command is used to generate the power distribution network:

```tcl
gen_pdn
```

The command invokes the PDN generation stage using the design configuration and technology information.

**Practical execution**



### 5. Routing Flow

Routing is generally divided into two major stages:

**Global Routing**

Global routing determines approximate routing paths and generates routing guides while considering routing resources and congestion.

**Detailed Routing**

Detailed routing implements the actual interconnections using routing tracks and metal layers while satisfying physical design constraints.

In the OpenLANE flow, TritonRoute is used for detailed routing.

### 6. Routing Guides and Topology

Routing guides provide information about the approximate regions and layers through which nets should be routed.

Routing topology represents the interconnection structure between terminals and connected components.







### 7. Timing Analysis Using OpenSTA

OpenSTA is used to perform static timing analysis and evaluate timing paths in the design.

A timing report provides information about path delays, arrival times, required times, and slack.

**Slack**

Slack indicates the difference between the required arrival time and the actual arrival time.

- Positive slack indicates that the timing requirement is met.
- Negative slack indicates a timing violation.

The following screenshot shows a maximum timing-path report.



### Day 5 Practical Summary

The Day 5 exercises connect physical implementation concepts with routing and timing analysis. They provide practical exposure to maze routing, power distribution, routing guides, and the interpretation of timing reports.

---

## Key Learnings

Through this five-day workshop, I developed an understanding of the following areas:

- Open-source EDA tools and the ASIC implementation ecosystem.
- OpenLANE flow architecture and the Sky130 PDK.
- RTL synthesis and design preparation.
- Chip floorplanning and placement fundamentals.
- Standard-cell libraries and characterization.
- CMOS inverter layout and SPICE simulation concepts.
- Static timing analysis and timing constraints.
- Clock tree synthesis and clock distribution.
- Power distribution network generation.
- Global routing, detailed routing, and routing guides.
- Physical design outputs and timing report interpretation.

---

## Repository Structure

```text
OpenLANE-Sky130-Workshop/
│
├── DAY1/
│   └── Day 1 practical work and screenshots
│
├── DAY2/
│   └── Day 2 practical work and screenshots
│
├── DAY3/
│   └── Day 3 practical work and screenshots
│
├── DAY4/
│   └── Day 4 practical work and screenshots
│
├── DAY5/
│   └── Day 5 practical work and screenshots
│
└── README.md
```

Each day-wise folder contains the corresponding practical documentation and captured outputs.

---

## References

- [OpenLANE Documentation](https://openlane.readthedocs.io/)
- [SkyWater SKY130 PDK](https://github.com/google/skywater-pdk)
- [OpenROAD Documentation](https://openroad.readthedocs.io/)
- [Yosys Documentation](https://yosyshq.readthedocs.io/)
- [OpenSTA](https://github.com/The-OpenROAD-Project/OpenSTA)
- [Magic VLSI](http://opencircuitdesign.com/magic/)
- [ngspice](https://ngspice.sourceforge.io/)

---

## Acknowledgements

I would like to express my sincere gratitude to **VLSI System Design (VSD)** and the workshop mentors for providing the opportunity to learn and explore the open-source ASIC physical design flow.

I am thankful for the practical exercises and technical guidance that helped me strengthen my understanding of OpenLANE, Sky130 PDK, and the different stages of physical design implementation.

---

\<p align="center">
&#x20; \*\*Learning by doing | Exploring Open-Source VLSI | Understanding Physical Design\*\*
\</p>

\<p align="center">
&#x20; \<i>Documenting my hands-on journey through the OpenLANE and Sky130 workshop.\</i>
\</p>
