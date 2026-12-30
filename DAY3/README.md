# Day 3 – Design Library Cell using MAGIC Layout and ngspice Characterization | SKY130

## Overview

Day 3 focused on understanding the design and characterization of standard cells using the SKY130 PDK.

The sessions covered CMOS fabrication concepts, the construction of a standard-cell layout using MAGIC, extraction of the layout into a SPICE netlist and simulation using ngspice.

The practical work involved studying a SKY130 CMOS inverter, understanding its physical layout and analyzing its electrical behavior through transient simulation.

The main objective was to understand the relationship between CMOS fabrication, physical layout, parasitic extraction and circuit-level simulation.

---

## 1. Introduction to CMOS Fabrication Process

CMOS (Complementary Metal-Oxide-Semiconductor) technology is widely used in modern integrated circuit design.

It uses both NMOS and PMOS transistors to implement digital logic circuits with low static power consumption.

The CMOS fabrication process involves multiple stages to create the transistor structures and interconnections required for an integrated circuit.

### Major CMOS Fabrication Steps

The fabrication process involves several important stages:

1. Creating active regions.
2. Formation of N-well and P-well regions.
3. Gate terminal formation.
4. Lightly Doped Drain (LDD) formation.
5. Source and drain formation.
6. Local interconnect formation.
7. Higher-level metal layer formation.

### 16-Mask CMOS Process

A multi-mask CMOS fabrication process uses different masks to define the structures and layers during manufacturing.

Each mask is used for a particular fabrication operation, helping create the required transistor regions and metal interconnections.

**Screenshot 01 – MAGIC Tap Cells View**

<img width="1920" height="923" alt="01_magic_tap_cells_view" src="https://github.com/user-attachments/assets/2dd02446-cd80-4dc4-91da-f73854224fde" />


**Screenshot 02 – SKY130 Inverter Layout**

<img width="1920" height="923" alt="02_magic_sky130_inv_layout" src="https://github.com/user-attachments/assets/41f9ac44-c661-49e9-bed3-78b24ffa6313" />


**Screenshot 03 – 16-Mask CMOS Process and Higher Metal Formation**

<img width="1352" height="672" alt="03_16mask_cmos_higher_metal_formation" src="https://github.com/user-attachments/assets/9a0dd04c-950b-48be-ac5a-c6c445551f23" />


---

## 2. Understanding Standard Cell Layout using MAGIC

MAGIC is a VLSI layout design and visualization tool used to create, inspect and manipulate integrated circuit layouts.

In this session, the SKY130 CMOS inverter layout was explored using MAGIC.

### Important Layout Components

- Active region: Defines the semiconductor region where transistor structures are formed.
- Polysilicon: Used to form the transistor gate.
- N-well: Provides the region required for PMOS transistor formation.
- Metal layers: Used to establish electrical connections.
- Contacts and vias: Provide electrical connections between different layers.
- Tap cells: Help establish well and substrate connections to the appropriate supply rails.

### SKY130 CMOS Inverter

A CMOS inverter is a fundamental digital logic circuit consisting of one PMOS and one NMOS transistor.

The PMOS transistor connects the output towards VDD, while the NMOS transistor connects the output towards ground.

Its operation is:

| Input | Output |
|---|---|
| LOW (0) | HIGH (1) |
| HIGH (1) | LOW (0) |

The inverter layout represents the physical implementation of these transistor connections.

### Opening the Layout using MAGIC

Navigate to the design directory:

```bash
cd ~/vsdstdcelldesign
```

Launch MAGIC with the SKY130 technology file:

```bash
magic -T sky130A.tech sky130_inv.mag
```

*Note: Use the actual directory and technology-file path from your installed SKY130 environment.*

The layout can then be inspected to understand the transistor placement, contacts, metal connections and overall physical structure.

---

## 3. Layout Extraction using MAGIC

After creating or opening the inverter layout, the next step is to extract its electrical connectivity and parasitic information.

Layout extraction converts the physical layout information into an extracted representation that can be used for circuit simulation.

### Extraction using TkCon

TkCon is the command console available within MAGIC.

The extraction process can be performed using the following commands in the MAGIC console:

```tcl
extract all
```

This extracts the electrical connectivity and relevant layout information.

Next, configure the extraction for SPICE-compatible output:

```tcl
ext2spice lvs
```

Generate the SPICE netlist:

```tcl
ext2spice
```

The extracted SPICE file contains the transistor connectivity and associated extracted information.

**Screenshot 04 – MAGIC TkCon ext2spice Extraction**

<img width="1920" height="923" alt="04_magic_tkcon_ext2spice_extraction" src="https://github.com/user-attachments/assets/57c28ce2-2923-42f8-a379-6ef4097c9057" />


---

## 4. Extracted SPICE Netlist

The extracted SPICE netlist describes the electrical representation of the physical inverter layout.

It contains information about:

- NMOS and PMOS transistor instances.
- Electrical node connections.
- Device parameters.
- Extracted parasitic components, where included by the extraction configuration.

The extracted netlist is an important link between the physical layout and circuit-level simulation.

### Inspecting the Extracted SPICE File

The generated SPICE file can be inspected using:

```bash
ls -l *.spice
```

To view the extracted netlist:

```bash
cat sky130_inv.spice
```

Alternatively, use:

```bash
less sky130_inv.spice
```

**Screenshot 05 – SKY130 Inverter Extracted SPICE Netlist**

<img width="1920" height="923" alt="05_sky130_inv_extracted_spice_raw" src="https://github.com/user-attachments/assets/73fa1069-6d29-4c7f-8d6b-5397486c7e56" />


---

## 5. Creating the SPICE Testbench

A SPICE testbench is used to evaluate the electrical behavior of a circuit under specified input and supply conditions.

For the CMOS inverter, the testbench provides the required supply voltage and input signal to observe the output response.

### Important Testbench Parameters

- Supply voltage (VDD): Provides power to the CMOS inverter.
- Input voltage (VIN): Applied to the inverter input.
- Input pulse: Used to generate switching transitions.
- Simulation time: Defines the duration of the simulation.
- Transient analysis: Observes the circuit response over time.

### Transient Analysis

Transient analysis is used to study how the output voltage changes with time when the input signal switches.

A typical SPICE transient analysis statement is:

```spice
.tran 1p 20n
```

Here:

- `1p` represents the simulation time step.
- `20n` represents the total simulation duration.

**Screenshot 06 – SKY130 Inverter SPICE Testbench**

<img width="1920" height="923" alt="06_sky130_inv_spice_testbench_nano" src="https://github.com/user-attachments/assets/4bc6a0de-a4cc-4b16-8f80-f849c72136f9" />


---

## 6. Circuit Simulation using ngspice

ngspice is an open-source circuit simulator used to analyze the electrical characteristics of electronic circuits.

The extracted inverter netlist and testbench are used to perform simulation and examine the inverter's input-output response.

### Running ngspice

Launch the simulator using:

```bash
ngspice sky130_inv.spice
```

If the testbench is available as a separate file, load the appropriate combined simulation file or use the corresponding testbench filename.

Inside the ngspice environment, the following commands can be used:

```spice
run
```

To display the available signals:

```spice
display
```

To plot the input and output waveforms:

```spice
plot V(in) V(out)
```

*The actual node names should match the names defined in your extracted netlist and testbench.*

### Understanding Simulation Results

The transient simulation helps observe:

1. Input voltage transitions.
2. Corresponding output voltage transitions.
3. Inverting behavior of the CMOS circuit.
4. Rise and fall behavior.
5. Switching characteristics of the inverter.

**Screenshot 07 – ngspice SKY130 Inverter Simulation Log**

<img width="1920" height="923" alt="07_ngspice_sky130_inv_simulation_log" src="https://github.com/user-attachments/assets/69179a21-ab60-410e-9431-e120ae57408e" />


**Screenshot 08 – ngspice SKY130 Inverter Transient Waveform**

<img width="1920" height="923" alt="08_ngspice_sky130_inv_transient_waveform" src="https://github.com/user-attachments/assets/7b2f87ea-a674-4c0d-ab9c-af3d5490d26b" />

---

## 7. Useful Commands Summary

The following commands were useful for exploring the layout, extracting the circuit and running simulations.

### Linux Commands

```bash
cd ~/vsdstdcelldesign
```

```bash
ls -l
```

```bash
find . -name "*.mag"
```

```bash
find . -name "*.spice"
```

### MAGIC Commands

```bash
magic -T sky130A.tech sky130_inv.mag
```

Inside TkCon:

```tcl
extract all
ext2spice lvs
ext2spice
```

### ngspice Commands

```bash
ngspice sky130_inv.spice
```

Inside ngspice:

```spice
run
display
plot V(in) V(out)
```

---

## 8. Key Learnings

Through Day 3 of the SKY130 workshop, I gained an understanding of:

1. CMOS fabrication fundamentals and the multi-mask process.
2. Formation of active regions, wells and transistor terminals.
3. Physical structure of CMOS standard cells.
4. SKY130 inverter layout using MAGIC.
5. Role of contacts, vias and metal interconnections.
6. Layout extraction using MAGIC and TkCon.
7. Conversion of physical layout information into a SPICE netlist.
8. Creation and understanding of a SPICE testbench.
9. Circuit simulation using ngspice.
10. Transient response analysis of a CMOS inverter.

---

## Conclusion

Day 3 provided practical exposure to standard-cell layout design and circuit characterization using the SKY130 technology.

Understanding the CMOS fabrication process, inverter layout, SPICE extraction and ngspice simulation helped establish the connection between transistor-level design and physical implementation.

The hands-on work with MAGIC and ngspice provided valuable insight into how a physical standard-cell layout can be translated into an electrical model and analyzed through circuit simulation.

**Continuing the journey towards understanding standard-cell design, characterization and the complete RTL-to-GDSII flow using SKY130.**

---

**Tools and Technologies:** SKY130 PDK | MAGIC | TkCon | ngspice | SPICE | Linux
