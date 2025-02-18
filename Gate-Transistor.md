# Overview

![image](https://github.com/user-attachments/assets/09b997a7-df6b-4727-9ec1-e3504840619c)

# Functionality

## Description

The 2-Input Transistor performs the following function:
- **Function 1**: Acts as a switch that allows the signal to pass through only when the control input is on. If the control input is off, the signal is blocked.

## Usage

To use the `2-Input Transistor` in the simulator:
1. Connect the signal input to the first input of the transistor.
2. Connect the control signal to the second input of the transistor.
3. Click the simulate button to observe the output.

## Example Circuit

Here’s an example circuit using the `2-Input Transistor`:

![image](https://github.com/user-attachments/assets/b6950e76-d263-4cde-ac0e-04720e77fda3)

In this circuit:
- The `2-Input Transistor` is triggered by the control signal on the second input. If the control signal is on, the signal passes through to the output; if off, the output is blocked.

## Truth Table

| Signal Input (A) | Control Input (B) | S_Transistor (Output) |
|:-:|:-:|:-----------:|
| 0 | 0 |      0      |
| 0 | 1 |      0      |
| 1 | 0 |      0      |
| 1 | 1 |      1      |

**Equivalent Expression**: S_Transistor = A AND B
