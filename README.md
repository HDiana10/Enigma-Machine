# Enigma Machine - SystemVerilog Implementation

**Status:** Contest Prototype  
**Language:** SystemVerilog

## 📄 Project Overview
This repository contains a digital hardware design of the famous WWII Enigma Machine. The project models the electromechanical logic of the cipher device (rotors, reflectors, and plugboard) using **SystemVerilog**.

This project was developed as a team entry during a coding competition.

## ⚠️ Context & Constraints
**Note to Reviewers:**
The code in this repository represents the snapshot of our work at the end of the contest. Due to strict competition rules:
* **Time Limit:** The project was built under significant time pressure.
* **Structure:** A flat file structure was required for the submission system (no complex folder hierarchies allowed).

As such, the code prioritizes functionality and logic correctness over architectural perfection.

## 🛠 System Architecture
The design replicates the physical data path of the Enigma machine using digital logic modules:

* **Plugboard:** Swaps input character pairs before they enter the rotors.
* **Rotors:** Implements the substitution logic. The module handles the character shifting based on the current position of the rotor and the stepping mechanism after each encryption.
* **Reflector:** "Bounces" the signal back through the rotors for the second pass of encryption.
* **Controller:** Manages the signal flow through the components.
* **Board:** Allows the user to set the initial position for each rotor and displays it in the 7-segment Display.

## 📝 Future Improvements
If developed further, the next steps for this project would be:
* Implementing the plugboard
* Finish to integrate all the modules so that the user can customize the rotors number, rotors type and the plugboard.
* Adding a complete UVM testbench for automated verification.
* Configure a visual interface (VGA and Serial) which allows the user to configure the machine and to encrypt/decrypt text messages.
