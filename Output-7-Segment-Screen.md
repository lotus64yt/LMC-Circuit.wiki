# Overview

![image](https://github.com/user-attachments/assets/e297eac1-fc68-45d6-b70b-6a66e48341c6)

# Functionality

## Description

The 7-Segment Display Component visually represents numerical values using segments that can be individually activated. It includes a dot that can also be turned on or off. This component is useful for displaying digits and simple indicators in your circuit.

## Segment Activation

The 7 segments are managed through an array of boolean inputs, where each index corresponds to a specific segment. The segments are activated as follows:

- **Segment A** (First Left): Top horizontal segment
- **Segment B** (Second Left): Upper right vertical segment
- **Segment C** (Third Left): Lower right vertical segment
- **Segment D** (Fourth Left): Bottom horizontal segment
- **Segment E** (First Right): Lower left vertical segment
- **Segment F** (Second Right): Upper left vertical segment
- **Segment G** (Third Right): Middle horizontal segment
- **Dot** (Fourth Right): The dot at the bottom right of the display

## Usage

To use the `7-Segment Display Component` in the simulator:
1. Place the display in your circuit.
2. Connect the inputs to the desired components to control each segment and the dot.
3. Click the simulate button to observe the display's output.

## Example Circuit

Here’s an example circuit using the `7-Segment Display Component`:
> This circuit show the number 7

![image](https://github.com/user-attachments/assets/36c11318-4651-4b65-879c-1f1da526af2c)

In this circuit:
- The segments illuminate based on the active inputs, showing the corresponding numerical value.