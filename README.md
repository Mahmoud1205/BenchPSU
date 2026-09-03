# Bench PSU

[![View PCB on KiCanvas](https://hack.club/pcb-badge)](https://kicanvas.org/?repo=https://github.com/Mahmoud1205/BenchPSU/tree/main/PCB)

A DIY bench power supply with variable voltage and protection features.

## Implementation Details
It takes input from a 24V wall adapter or laptop charger, and steps it down to the user's target voltage, from 1.25V to ~19V using the XL4016 IC. The circuit contains many protection features to make it safe, including fuses on the input and output, a reverse polarity diode, and a temperature sensor with a cooling fan.

## Why I made this project?
I made this project because I really want a bench PSU in my home for electronics work, but they're too expensive. And it's cheaper to make my own.
