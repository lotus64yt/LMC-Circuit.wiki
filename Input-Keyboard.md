# Overview

![image](https://github.com/user-attachments/assets/15545d54-7cfa-4253-91c0-5c9a17783577)

# Functionality

## Description

The Keyboard Input Component allows the simulation to respond to specific key presses on the keyboard. The key that triggers the action can be configured in the component's settings.

## Usage

To use the `Keyboard Input Component` in the simulator:
1. Place the keyboard input in your circuit.
2. Configure the desired key in the component's settings.
3. Press the configured key on your keyboard to trigger the output.

## Example Circuit

Here’s an example circuit using the `Keyboard Input Component`:

![image](https://github.com/user-attachments/assets/1ea88936-b4fa-403d-878a-5beb38922871)

In this circuit:
- The keyboard input is configured to respond to a specific key press, which triggers the connected components.

## Truth Table

| Key Pressed | S (Output) |
|:-----------:|:-----------:|
| Not Pressed |      0      |
| Pressed     |      1      |

**Note**: The specific key that triggers the output can be set in the component's parameters. Access by right-clicking on the component