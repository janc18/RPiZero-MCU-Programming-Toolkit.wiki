# Custom USB hub 

Because it is needed to make a certain arrangement of USB ports, and the need for a power delevery of 500mA for each port,
it's necesary to build a custom USB Hub

## Relevant concepts
ESD Protection
LDO Regulator to power the USB IC
Load Switch
USB IC Configuration
Filtering power Dc lines
Status led

### Diagram schematic recommendation
Add notations of pin configuration
Add part with "DNP" prefix when it's the case

### Pcb design recommendation

**Stack up**

- Front 	Signal-Power
- Inner 1	Ground
- Inner 2	Ground
- Bottom 	Signal-Power

Impedance calculation
Differential pair length
