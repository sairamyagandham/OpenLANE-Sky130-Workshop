# Day 5 – Final Steps for RTL-to-GDSII using TritonRoute and OpenSTA | SKY130

## Overview

Day 5 focused on the final stages of the RTL-to-GDSII physical design flow using OpenLANE, TritonRoute and OpenSTA.

The sessions covered maze routing algorithms, routing topology optimization, power distribution network generation, global routing, detailed routing and post-route timing analysis.

The practical implementation involved working with the PicoRV32A design, generating the power distribution network, examining routing guides and analyzing timing paths using OpenSTA.

The main objective was to understand how physical interconnections are created between standard cells and how the final routed design is evaluated for timing and physical design requirements.

---

## 1. Introduction to Maze Routing

Routing is an important stage in VLSI physical design. It establishes electrical connections between different standard cells according to the connectivity information provided by the netlist.

Maze routing is a routing technique used to find a valid path between two terminals while avoiding obstacles.

The routing process considers available routing resources, blockages and design-rule constraints.

### Lee's Maze Routing Algorithm

Lee's algorithm is a grid-based routing algorithm used to find a path between a source and destination.

It uses a wave-expansion technique to explore possible routing paths.

### Steps Involved in Lee's Algorithm

1. Identify the source and destination points.
2. Mark the source point with an initial distance value.
3. Expand the search to neighboring grid locations.
4. Assign increasing distance values to reachable locations.
5. Continue expansion until the destination is reached.
6. Trace back through the distance labels to identify the routing path.
7. If the destination cannot be reached, report that no valid path exists under the current routing conditions.

### Advantages

- Systematic path-searching approach.
- Finds a shortest path in an unweighted grid when a path exists.
- Avoids blocked grid locations.
- Useful for understanding basic routing algorithms.

**Screenshot 01 – Maze Routing using Lee's Algorithm: Step 1**

<img width="870" height="663" alt="01_maze_routing_lee_algorithm_step1" src="https://github.com/user-attachments/assets/12292a27-c0ee-42db-a90e-951ecb8d6b1e" />


### Finding a Valid Routing Path

During wave expansion, the algorithm explores neighboring locations until it reaches the destination.

Once the destination is reached, the path can be reconstructed by tracing the distance labels backwards.

**Screenshot 02 – Maze Routing Path Found**

<img width="865" height="741" alt="02_maze_routing_path_found" src="https://github.com/user-attachments/assets/81c66084-ca01-4eb2-b69f-38158af3b469" />


### Handling Blocked Routing Paths

If an obstacle prevents the routing algorithm from reaching the destination, the current search cannot produce a valid connection.

The routing process must explore another available path or routing configuration.

**Screenshot 03 – Maze Routing Path Blocked and Retry**

<img width="865" height="741" alt="02_maze_routing_path_found" src="https://github.com/user-attachments/assets/0ecf8571-3b5a-4032-88a9-c01139f86d22" />


---

## 2. Physical Design Routing and Schematic

Physical design routing connects the different components of a circuit using metal interconnections.

The routing process follows the connectivity requirements defined by the synthesized netlist and physical design information.

### Important Routing Concepts

- Nets: Electrical connections between circuit terminals.
- Routing tracks: Predefined routing resources available on metal layers.
- Routing layers: Different metal layers used to establish interconnections.
- Vias: Connections between different metal layers.
- Blockages: Regions where routing is restricted.
- Design Rule Check (DRC): Verification of physical layout rules.

### Routing and Schematic Representation

The schematic represents the logical electrical connectivity, while the physical routing implementation establishes the actual metal connections between circuit elements.

**Screenshot 04 – Physical Design Routing and Schematic**

<img width="1457" height="687" alt="04_physical_design_routing_and_schematic" src="https://github.com/user-attachments/assets/a1ae1aac-bc42-41b5-9011-0a1e9db07e76" />


---

## 3. Chip Floorplan, Power Grid and Padframe

Before routing, the chip requires a properly organized physical structure and power distribution network.

### Chip Floorplan

The floorplan defines the physical arrangement of the chip, including:

- Die area.
- Core area.
- Standard-cell placement region.
- Input/output pads.
- Power distribution structures.

### Power Grid

The power grid distributes the supply voltage and ground connections throughout the chip.

It provides electrical connections between the power source and standard cells.

### Padframe

The padframe contains input/output and power-related pads around the chip boundary.

These pads provide the interface between the internal chip circuitry and external connections.

### Importance of Power Distribution

A properly designed power distribution network helps:

1. Deliver stable supply voltage.
2. Reduce excessive voltage drop.
3. Support switching current requirements.
4. Improve power integrity.
5. Maintain reliable operation of the design.

**Screenshot 05 – Chip Floorplan, Power Grid and Padframe**

<img width="815" height="538" alt="05_chip_floorplan_power_grid_and_padframe" src="https://github.com/user-attachments/assets/bcab692b-1699-4571-8d43-b9dd3d6ad49c" />


---

## 4. Power Distribution Network Generation using OpenLANE

A Power Distribution Network (PDN) is responsible for distributing power and ground throughout the physical design.

The PDN consists of power connections, straps, rings and other structures that connect the power supply to the standard cells.

### PDN Generation

OpenLANE provides a power distribution generation stage to create the power network based on the technology and design configuration.

The power distribution network connects the supply nets, typically VDD and VSS, to the appropriate physical structures.

### Generating PDN for PicoRV32A

The interactive OpenLANE flow can be started using:

```bash
cd ~/Desktop/work/tools/openlane_working_dir/openlane
```

```bash
./flow.tcl -interactive
```

Load the OpenLANE package:

```tcl
package require openlane 0.9
```

Prepare the PicoRV32A design:

```tcl
prep -design picorv32a
```

Generate the power distribution network at the appropriate stage:

```tcl
gen_pdn
```

The generated PDN can be inspected using the physical design database and layout files.

**Screenshot 06 – OpenLANE Interactive PicoRV32A PDN Generation**

<img width="1920" height="923" alt="06_openlane_interactive_picorv32a_gen_pdn" src="https://github.com/user-attachments/assets/2d676670-56cc-466b-be9e-91235adaef8b" />


*Note: Run the PDN generation command after the required floorplanning and design preparation stages. Follow the stage sequence supported by your installed OpenLANE version.*

---

## 5. Global Routing and Detailed Routing

Routing is generally divided into two major stages: Global Routing and Detailed Routing.

### Global Routing

Global routing determines the approximate paths that nets should follow through the available routing regions.

It assigns routing resources and generates routing guides for subsequent detailed routing.

The main objectives are:

- Estimate routing paths.
- Allocate routing resources.
- Reduce routing congestion.
- Identify routing bottlenecks.
- Generate routing guides.

### Detailed Routing

Detailed routing converts the routing guides into actual physical metal connections.

It determines the exact routing geometry, including:

- Metal wire locations.
- Via placement.
- Layer transitions.
- Design-rule-compliant connections.

### Difference Between Global and Detailed Routing

| Global Routing | Detailed Routing |
|---|---|
| Determines approximate routing paths | Creates actual routing geometry |
| Uses routing resources and guides | Uses detailed metal and via placement |
| Focuses on congestion and resource allocation | Focuses on physical connectivity and DRC |
| Precedes detailed routing | Follows global routing |

### Routing Guides

Routing guides provide the approximate regions and routing resources through which the detailed router should establish connections.

They help guide the detailed routing process and reduce unnecessary routing searches.

**Screenshot 08 – Preprocessed Route Guides**

<img width="986" height="645" alt="08_preprocessed_route_guides" src="https://github.com/user-attachments/assets/dbefb64b-dc83-498a-b903-784d82216e65" />


### Routing Guide Coordinates

Routing guide coordinates describe the physical regions allocated for routing connections.

They help understand how routing resources are distributed across the chip.

**Screenshot 10 – PicoRV32A Routing Guide Coordinates**

<img width="1920" height="923" alt="10_picorv32a_routing_guide_coordinates" src="https://github.com/user-attachments/assets/4bf4c730-8b8e-4648-b7b4-382b8cfddd0f" />


---

## 6. TritonRoute – Detailed Routing Engine

TritonRoute is an open-source detailed routing engine used in the OpenROAD physical design flow.

It performs detailed routing while considering connectivity requirements and manufacturing design rules.

### Important TritonRoute Features

1. **Pin Access Analysis**

   Determines accessible locations for connecting routing pins.

2. **Track Assignment**

   Assigns routing connections to available routing tracks.

3. **Initial Detailed Routing**

   Establishes initial physical routes based on the routing guides.

4. **Search and Repair**

   Identifies and repairs routing violations and connectivity issues.

5. **Design Rule Checking**

   Checks routing geometry against physical design rules.

### Routing Process

The detailed routing process uses the routing guides generated during global routing to establish actual connections.

The router considers the available metal layers, vias, blockages and design-rule requirements.

---

## 7. Routing Topology Optimization Algorithm

Routing topology optimization aims to improve the connectivity structure used for routing multiple terminals of a net.

For a net with multiple connection points, an efficient routing topology can reduce unnecessary wirelength and routing resource usage.

### Minimum Spanning Tree (MST)

A Minimum Spanning Tree is a tree that connects all given vertices with the minimum possible total edge weight without forming cycles.

In routing topology optimization, the connection points can be represented as vertices, and the distances between them can be used as edge weights.

The MST helps identify an efficient initial connectivity structure.

### Basic Optimization Process

1. Identify the connection points.
2. Calculate distances between the connection points.
3. Construct a graph using the available connections.
4. Calculate the Minimum Spanning Tree.
5. Select the connections that form the optimized topology.
6. Use the resulting topology as a basis for routing.

**Screenshot 09 – Routing Topology Optimization Algorithm**

<img width="752" height="375" alt="09_routing_topology_optimization_algorithm" src="https://github.com/user-attachments/assets/d967a9a9-d5a5-4630-8b60-548d6660b99b" />


---

## 8. OpenSTA – Post-Route Timing Analysis

After routing, timing analysis is performed to evaluate the impact of physical interconnections on the timing performance of the design.

OpenSTA is an open-source Static Timing Analysis tool used to analyze timing paths in digital circuits.

### Why is Post-Route Timing Analysis Important?

Before routing, timing analysis relies on estimated interconnect information.

After routing, the physical interconnections provide more accurate parasitic information, including resistance and capacitance.

These parasitics affect signal propagation delay.

Post-route timing analysis helps evaluate the actual timing performance of the routed design.

### Important Timing Parameters

- Arrival Time: Time at which a signal reaches a destination.
- Required Time: Latest acceptable arrival time for a signal.
- Slack: Difference between required and actual arrival times.
- Setup Time: Minimum time data must be stable before the active clock edge.
- Hold Time: Minimum time data must remain stable after the active clock edge.

### Setup Slack

\[
Setup\ Slack = Required\ Time - Arrival\ Time
\]

Positive setup slack indicates that the data arrives within the required timing limit.

Negative setup slack indicates a setup timing violation.

### Maximum Delay Timing Analysis

Maximum path analysis is used to examine setup timing.

The following OpenSTA command reports maximum-delay timing paths:

```tcl
report_checks -path_delay max
```

Other useful commands:

```tcl
report_wns
```

```tcl
report_tns
```

```tcl
report_checks
```

### Understanding WNS and TNS

**Worst Negative Slack (WNS)**

WNS represents the worst slack among the analyzed timing paths.

**Total Negative Slack (TNS)**

TNS represents the sum of negative slack values across violating timing paths.

These parameters help evaluate the timing quality of a physical design.

**Screenshot 07 – OpenSTA Maximum Timing Path Report**

<img width="1920" height="923" alt="07_opensta_timing_path_max_report" src="https://github.com/user-attachments/assets/a9b35996-ad1c-4331-b523-3245c6c2060e" />


---

## 9. Running the Routing Stage in OpenLANE

The OpenLANE flow integrates physical design stages, including placement, clock tree synthesis and routing.

For the PicoRV32A design, the routing stage can be executed through the interactive flow.

### Start the OpenLANE Flow

```bash
cd ~/Desktop/work/tools/openlane_working_dir/openlane
```

```bash
./flow.tcl -interactive
```

### Prepare the Design

```tcl
package require openlane 0.9
```

```tcl
prep -design picorv32a
```

### Run the Physical Design Stages

```tcl
run_synthesis
```

```tcl
run_floorplan
```

```tcl
run_placement
```

```tcl
run_cts
```

```tcl
run_routing
```

*These commands represent the main interactive flow stages. For a fresh run, execute them in the required order and use the configuration and stage handling supported by your installed OpenLANE version.*

### Inspect Generated DEF Files

```bash
find designs/picorv32a/runs -type f -name "*.def"
```

### Inspect Routing-Related Reports

```bash
find designs/picorv32a/runs -type f | grep -Ei 'route|drc|antenna|sta|timing'
```

### Inspect Generated GDS Files

```bash
find designs/picorv32a/runs -type f -name "*.gds"
```

---

## 10. Post-Route Physical Verification

After detailed routing, the design should be evaluated to ensure that the physical implementation satisfies the required connectivity and manufacturing constraints.

### Important Verification Checks

**Design Rule Check (DRC)**

Checks whether the layout follows the technology-specific manufacturing rules.

**Antenna Check**

Identifies potential antenna-related issues caused by charge accumulation during fabrication.

**Layout Versus Schematic (LVS)**

Checks whether the physical layout connectivity matches the intended circuit netlist.

**Timing Verification**

Checks whether the routed design satisfies its timing constraints.

These checks are important for evaluating the quality and correctness of the final physical implementation.

---

## 11. Key Learnings

Through Day 5 of the SKY130 workshop, I gained an understanding of:

1. Maze routing and Lee's routing algorithm.
2. Routing path generation and obstacle avoidance.
3. Physical design routing and schematic connectivity.
4. Chip floorplan, power grid and padframe.
5. Power Distribution Network generation using OpenLANE.
6. Global routing and detailed routing.
7. Routing guides and their importance in detailed routing.
8. TritonRoute detailed routing features.
9. Routing topology optimization using Minimum Spanning Tree concepts.
10. PicoRV32A routing guide coordinates.
11. Post-route Static Timing Analysis using OpenSTA.
12. Maximum-delay timing paths and setup slack.
13. WNS and TNS analysis.
14. Post-route physical verification.

---

## Conclusion

Day 5 provided practical exposure to the final stages of the RTL-to-GDSII physical design flow using OpenLANE, TritonRoute and OpenSTA.

Understanding maze routing, power distribution, global routing, detailed routing and routing topology optimization helped establish how electrical connections are physically implemented in an ASIC design.

The practical exploration of the PicoRV32A design provided insight into PDN generation, routing guides and post-route timing analysis.

This session completed the five-day SKY130 workshop learning journey, covering the major stages of the ASIC physical design flow from initial design preparation to routing and timing verification.

**Continuing to explore and strengthen practical knowledge of RTL-to-GDSII implementation using open-source EDA tools.**

---

**Tools and Technologies:** SKY130 PDK | OpenLANE | TritonRoute | OpenSTA | OpenROAD | MAGIC | Tcl | SDC | DEF | Linux
