# Pocket Tool For Engineers

A **C++** engineering calculation utility designed to assist with circuit analysis, digital number conversions, and error-checking operations. Built with modular source files (`Back End.cpp` and `GUI.cpp`) and standard C++ data structures (`vector`, arrays, and stack logic), the tool provides a menu-driven workflow and result history tracking.

## Key Features

- **Number System Conversion:** Converts between decimal and binary representations using recursive logic.
- **Resistor Network Transformations:** Performs Delta-to-Wye ($\Delta \to \text{Y}$) and Wye-to-Delta ($\text{Y} \to \Delta$) resistor conversions for circuit simplification.
- **Resistor Color Code Lookup:** Calculates resistance values and tolerances from color bands.
- **Circuit Equivalents:** Computes Thévenin and Norton equivalent circuits for electrical network analysis.
- **Error Detection & Correction:** Generates and checks Hamming codes for data integrity.
- **Menu Interface & History Log:** Offers an interactive menu-driven console interface with saved calculation history for quick reference.

## Repository Contents

- `Back End.cpp` — Core calculation and data-processing routines.
- `GUI.cpp` — Menu-driven user interface and interaction flow.
