# Overview

![image](https://github.com/user-attachments/assets/21d2064e-be65-481b-881c-3a3d4e92901f)

# Functionality

## Description

The **8×8 LED Matrix** component displays a grid of 64 LEDs that can be individually controlled to create patterns, animations, or visual feedback in your circuit. The grid is managed by two sets of boolean inputs:

- **Columns (Inputs 1 to 8 at the left)**: Each input controls one column.
- **Rows (Inputs 9 to 16 at the right)**: Each input controls one row.

A specific LED at position (row, column) is activated if both the corresponding column input (`inputs[col]`) and row input (`inputs[8 + row]`) are active.

## Usage

To use the `8×8 LED Matrix` in the simulator:
1. Place the LED matrix component in your circuit.
2. Connect the first 8 inputs to the column control signals.
3. Connect the next 8 inputs to the row control signals.
4. Click the simulate button to see which LEDs light up based on your inputs.

## Example Circuit

Here’s an example circuit using the `8×8 LED Matrix`:

![image](https://github.com/user-attachments/assets/e78f770d-792b-42c6-b2f3-5fb95edac000)

In this circuit:
- The LED matrix displays a pattern determined by the combination of active column and row inputs.