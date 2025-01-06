## Using the 3 Contacts of a Potentiostat

A potentiostat is an essential instrument in electrochemistry, used to control and measure the electric potential between two electrodes. The standard configuration of a potentiostat involves three electrodes: **Working Electrode (WE)**, **Reference Electrode (RE)**, and **Counter Electrode (CE)**. Each of these contacts has a specific role in the operation of the system.

### 1. Working Electrode (WE)
The working electrode is the primary electrode where the electrochemical reaction takes place. This electrode experiences changes in potential and current during the experiment. For example, in an oxidation or reduction reaction, the WE will either lose or gain electrons, generating a measurable current.

### 2. Reference Electrode (RE)
The reference electrode serves as a stable comparison point for the electrochemical potential. It maintains a constant and stable potential, allowing for precise measurement of potential variations at the working electrode. The RE does not participate in electrochemical reactions; instead, it provides a stable reference for controlling the potential applied to the WE.

### 3. Counter Electrode (CE)
The counter electrode is used to complete the electrical circuit and allow current to flow between the WE and CE. It handles the electrons that are transferred in and out of the electrochemical cell, ensuring that reactions at the WE occur efficiently. The CE is typically made from an inert material, such as graphite or platinum, to minimize interference with the electrochemical reactions.

![](https://github.com/NCMST/PulsGenerator-on-ESP32/blob/master/IMG/Electrode%20schematic.png?raw=true)

## Components Used
- **TDA2050A**: In perspective to use TDA7294, what is a 12-32V 85W Audio Power Amplifier. A monolithic integrated circuit designed for audio amplification, capable of delivering up to **35 W** true RMS power into a 4-ohm load. It features low distortion and includes protection mechanisms like short-circuit protection and thermal shutdown, making it suitable for high-fidelity audio applications.

- **INA219**: A high-side current shunt monitor with an I2C interface. It measures both current and voltage, providing power calculations for various applications, especially in battery management systems and energy monitoring.

- **MCP4725**: A 12-bit digital-to-analog converter (DAC) that communicates via I2C. It allows for precise voltage output control, making it ideal for generating analog signals from digital sources.

- **Resistors (10W)**: High-power resistors rated at 10 watts are used to handle significant power levels without overheating. These resistors are essential for managing current flow and ensuring stable operation within the circuit.

