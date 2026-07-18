# Audio Pre-Amplifier

This repository contains the design files and simulation for an Audio Pre-Amplifier project. 

## Project Overview
An audio pre-amplifier amplifies low-level signals from microphones or instruments to a line-level signal suitable for further processing or power amplification.

## Circuit and Design Choices
This circuit utilizes four OP07 operational amplifiers to amplify audio signals before feeding them into speakers. It features a built-in equalizer, allowing the user to selectively amplify specific frequency ranges using potentiometers.

**How It Works:**
1. **Input Stage:** The input audio signal is first fed into a voltage summing amplifier.
2. **Filtering & Buffering:** The signal then passes through an RC-based bandpass filter, followed by a voltage buffer that stabilizes the voltage and prevents loading effects.
3. **Tone Control (Bass & Treble):** The signal is split into two independent stages for Treble and Bass control.
   - The **Treble Stage** acts as a high-pass filter, allowing only frequencies above a certain threshold to pass.
   - The **Bass Stage** acts as a low-pass filter, allowing only frequencies below a specific threshold to pass.
   - Each stage features a potentiometer configured as a voltage divider. Turning the potentiometer adjusts the signal's amplitude for that specific frequency band, providing independent control over the bass and treble levels.
4. **Output Stage:** Finally, the signals from both the bass and treble stages are recombined using another voltage summing amplifier and delivered to the output.

## Documents and Schematics

**Schematic PDF**  
<object data="./Schematic.pdf" type="application/pdf" width="100%" height="500px">
  <p>Unable to display PDF file. <a href="./Schematic.pdf">Download Schematic PDF instead.</a></p>
</object>

**PCB Layout PDF**  
<object data="./PCB.pdf" type="application/pdf" width="100%" height="500px">
  <p>Unable to display PDF file. <a href="./PCB.pdf">Download PCB Layout PDF instead.</a></p>
</object>

## Files and Directory Structure

- **`Kicad Files/`**: This directory contains the complete KiCad project for the pre-amplifier, including the schematic (`.kicad_sch`) and the PCB layout (`.kicad_pcb`).
- **`LTSpice_Simulation_File.asc`**: An LTSpice simulation file used to verify the circuit design and frequency response before proceeding to physical design.
- **`Final_Printing_Files.zip`**: A compressed archive containing the generated files (likely Gerbers and drill files) ready to be sent to a PCB manufacturer.

## 3D Render of the PCB
![PCB 3D View](./PCB_3D_View_1.png)

## Tools Used
- **KiCad**: For schematic capture and PCB layout.
- **LTSpice**: For circuit simulation.
