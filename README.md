# 4-bit Digital Combination Lock

## Overview
A digital electronics project that unlocks only when the correct 4-bit combination is entered. It demonstrates how logic gates can be used to compare an input code against a preset code and control an output.

## Tools / Components
- Digital logic gates / logic ICs
- Input switches
- LED and/or buzzer output indicators
- Breadboard, connecting wires, and a regulated DC power supply

## What I Did
- Designed the logic for checking a 4-bit input combination
- Built and wired the circuit on a breadboard
- Tested correct and incorrect combinations and verified the output response
- Documented the working principle as part of my digital electronics coursework at Daffodil International University

## Concepts Used
Boolean algebra, logic gates, combinational circuits, and truth-table based design.
## How It Works

1. The user sets a 4-bit code using the input switches.
2. Logic gates compare each input bit with the preset combination.
3. Only when all four bits match does the output activate, indicating the lock is open.
4. Any incorrect bit keeps the output off, so the lock stays closed.

## Future Improvements

- Add a keypad input and a display for easier code entry
- Add an alarm output after repeated incorrect attempts

## Testing Checklist

- Verify the preset combination activates the output indicator.
- Change one input bit at a time and confirm the lock stays closed for every incorrect combination.
- Check for loose breadboard connections and confirm the regulated supply voltage before blaming the logic.
- Record the tested combinations in a truth table when demonstrating the project.
