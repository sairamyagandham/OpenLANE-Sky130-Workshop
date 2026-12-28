# Day 2 – Floorplanning and Placement using OpenLANE | SKY130

## Overview

Day 2 focused on understanding the physical design stages of the RTL-to-GDSII flow using the SKY130 PDK and OpenLANE.

The sessions covered the fundamentals of chip floorplanning, power planning, library binding, standard-cell placement and timing concepts. Practical implementation was performed using the PicoRV32A design.

The main objective was to understand how a synthesized netlist is transformed into a physically organized layout before proceeding towards routing.

---

## 1. Understanding Switching Current and Power Distribution

The first part of the session introduced the importance of power distribution in digital VLSI circuits.

When multiple logic gates switch simultaneously, they draw transient current from the power supply. This can cause voltage fluctuations and affect circuit performance.

### Switching Current and IR Drop

IR drop is the voltage drop caused by resistance in the power distribution network when current flows through it.

\[
V_{drop}=I\times R
\]

- Higher current increases the voltage drop.
- Resistance in power distribution lines affects the available supply voltage.
- Excessive IR drop can cause timing and functional issues.

**Screenshot 01 – Switching Current and IR Drop Diagram**

<img width="1517" height="703" alt="01_switching_current_ir_drop_diagram" src="https://github.com/user-attachments/assets/d5690fca-ffde-41f2-a1bf-032ce3a64053" />


### Decoupling Capacitors

Decoupling capacitors help maintain a stable supply voltage by providing additional charge during sudden switching activity.

They reduce voltage fluctuations and help minimize the impact of transient current demand.

**Screenshot 02 – Decoupling Capacitor Solution**

<img width="1470" height="692" alt="02_decoupling_capacitor_solution" src="https://github.com/user-attachments/assets/54d705a4-5936-479d-aabc-3291538f8a2e" />


### Ground Bounce

Ground bounce occurs when switching activity causes fluctuations in the ground voltage due to parasitic inductance and resistance in the ground network.

It can affect signal integrity and circuit reliability.

**Screenshot 03 – Ground Bounce Diagram**

<img width="1195" height="650" alt="03_ground_bounce_diagram" src="https://github.com/user-attachments/assets/00a77c36-8785-44e7-a2c8-b09dbc158d3b" />


---

## 2. Floorplanning in Physical Design

Floorplanning is one of the initial stages of physical design.

It defines the overall structure and arrangement of the chip, including the core area, die area, placement regions, input/output pins and power distribution requirements.

### Important Floorplanning Concepts

- Die Area: The total physical area of the chip.
- Core Area: The region inside the die where standard cells and other design elements are placed.
- Utilization Factor: The percentage of the core area occupied by standard cells.
- Aspect Ratio: The ratio between the height and width of the core.
- Core Margins: The spacing between the core boundary and die boundary.

### Utilization Factor

\[
Utilization=\frac{Area\ occupied\ by\ cells}{Total\ core\ area}\times100
\]

Proper utilization is important because excessive utilization can create congestion, while very low utilization may lead to inefficient area usage.

### Pre-placed Cells

Pre-placed cells are physical cells positioned at predefined locations before or during the placement process.

These include cells such as:

- Tap cells
- Endcap cells
- Decoupling cells
- Other physical-only cells

### Power Planning

Power planning establishes the power distribution network that delivers VDD and VSS to the standard cells.

It involves creating power connections and ensuring that the supply reaches different regions of the chip reliably.

---

## 3. OpenLANE Floorplanning – PicoRV32A

The practical session involved examining the OpenLANE configuration and understanding the floorplanning process for the PicoRV32A design.

### Design Configuration

The design configuration file contains the parameters required by OpenLANE to execute the physical design flow.

It includes information related to the design name, clock configuration, floorplanning parameters, utilization and other implementation settings.

**Screenshot 04 – PicoRV32A Design Configuration (TCL)**

<img width="1920" height="923" alt="04_picorv32a_design_config_tcl" src="https://github.com/user-attachments/assets/48b6bc68-796e-4778-9e59-f39fe4bc86c3" />


### OpenLANE Default Floorplan Configuration

The default floorplanning configuration provides the initial parameters used to define the floorplan.

These settings influence the core dimensions, utilization, aspect ratio and placement arrangement.

**Screenshot 05 – OpenLANE Floorplan Default Configuration**

<img width="1920" height="923" alt="05_openlane_floorplan_default_config" src="https://github.com/user-attachments/assets/4bbafa3b-8c17-448a-80c4-129a79051de9" />


### Floorplan DEF and Rows

DEF (Design Exchange Format) represents the physical information of the design.

The floorplan DEF contains information about the die boundary, core region, rows and other physical structures.

Standard-cell rows define the regions where standard cells can be placed.

**Screenshot 06 – PicoRV32A Floorplan DEF Rows**

<img width="1920" height="923" alt="06_picorv32a_floorplan_def_rows" src="https://github.com/user-attachments/assets/b1a361c9-c1ac-4587-b964-75f850df40de" />


### Floorplan Visualization using MAGIC

MAGIC was used to inspect the generated floorplan and understand the physical arrangement of the design.

The floorplan view helps visualize the core region and the physical organization of the layout.

**Screenshot 07 – MAGIC Floorplan View**

<img width="1920" height="923" alt="07_magic_floorplan_view" src="https://github.com/user-attachments/assets/41178f60-e651-44da-a98c-33ebdf6c6fea" />


---

## 4. Library Binding and Placement Optimization

Library binding connects the logical cells in the synthesized netlist with the corresponding physical standard cells available in the technology library.

The technology library provides information such as cell functionality, area, timing and electrical characteristics.

### Placement Optimization

Placement optimization determines suitable physical locations for standard cells within the core area.

The main objectives are:

- Reduce wirelength.
- Improve timing performance.
- Minimize congestion.
- Maintain legal placement.
- Improve overall physical design quality.

### Congestion-Aware Placement

Congestion-aware placement considers the availability of routing resources while positioning standard cells.

It helps avoid overcrowded regions and improves the quality of the physical implementation.

**Screenshot 08 – Placement Optimization Sliders**

<img width="1366" height="707" alt="08_optimize_placement_repeaters_slide" src="https://github.com/user-attachments/assets/982ca93d-1fb4-41a5-991f-790223008d9d" />


### Full-Chip Placement View

After placement, the standard cells are distributed across the core region according to the placement requirements.

The physical layout can be examined using MAGIC to understand the overall cell distribution.

**Screenshot 09 – MAGIC Placement Full-Chip View**

<img width="1920" height="923" alt="09_magic_placement_full_chip_view" src="https://github.com/user-attachments/assets/9db116b5-98d4-432d-a98f-d9bce0eabb37" />


### Zoomed View of Placed Cells

A zoomed-in view helps examine the individual standard cells and their physical arrangement within the placement region.

**Screenshot 10 – MAGIC Placement Zoomed Cells**

<img width="1920" height="923" alt="10_magic_placement_zoomed_cells" src="https://github.com/user-attachments/assets/4fb358bc-1533-42a5-bf6b-13951e08a201" />


---

## 5. Useful OpenLANE Commands

The following commands are useful for exploring the design configuration, floorplan files and physical implementation results.

### Navigate to the OpenLANE Directory

```bash
cd ~/Desktop/work/tools/openlane_working_dir/openlane
```

### Start the OpenLANE Flow

```bash
./flow.tcl -interactive
```

### Load the OpenLANE Package

```tcl
package require openlane 0.9
```

### Prepare the PicoRV32A Design

```tcl
prep -design picorv32a
```

### Run Synthesis

```tcl
run_synthesis
```

### Run Floorplanning

```tcl
run_floorplan
```

### Run Placement

```tcl
run_placement
```

*Note: These are the interactive OpenLANE flow commands. Run the stages in sequence when starting a fresh flow; use the existing run directory appropriately when inspecting previously generated results.*

### Explore Design Files

To locate the floorplan DEF files:

```bash
find designs/picorv32a/runs -type f -name "*.def"
```

To locate configuration files:

```bash
find designs/picorv32a -type f -name "*.tcl"
```

To locate generated reports:

```bash
find designs/picorv32a/runs -type d -name "reports"
```

To inspect the floorplan DEF file:

```bash
less path/to/floorplan.def
```

To inspect the generated design files:

```bash
find designs/picorv32a/runs -type f
```

---

## 6. Key Learnings

Through Day 2 of the SKY130 workshop, I gained an understanding of:

1. Switching current, IR drop and their impact on power distribution.
2. The purpose of decoupling capacitors in reducing supply voltage fluctuations.
3. Ground bounce and its effect on signal integrity.
4. Core area, die area, utilization factor and aspect ratio.
5. The importance of pre-placed cells and power planning.
6. OpenLANE floorplanning configuration and DEF file structure.
7. Standard-cell library binding and placement optimization.
8. Congestion-aware placement and physical layout visualization using MAGIC.

---

## Conclusion

Day 2 provided practical exposure to the physical design stages of the RTL-to-GDSII flow.

Understanding floorplanning, power distribution, library binding and placement optimization helped establish the connection between the synthesized netlist and its physical implementation.

The hands-on exploration of OpenLANE configuration files, DEF files and MAGIC layout views provided a better understanding of how standard cells are organized within a chip.

**Continuing the journey towards understanding the complete RTL-to-GDSII flow using SKY130 and OpenLANE.**

---

**Tools and Technologies:** SKY130 PDK | OpenLANE | MAGIC | Tcl | DEF | Linux
