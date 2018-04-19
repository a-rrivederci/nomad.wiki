# Welcome to the Firmware Wiki

This wiki contains the application structure and the interface used to control the current NOMAD hardware.

## Sturcture

The firmware program runs once power is supplied to the chip. The program is written across four files
1. `nomad-uno` - The entry point
2. `nomad-motion` - The functions for moving the connected motoes
3. `nomad-comms` - The functions for reading and writing commands to the program (API)
4. `nomad-sensors` - The functions for the attached sensor modules.

## Application Interface

| Command | Response |
| --- | --- |
| '1' | Accelerate Forward |
| '2' | Accelerate Backwards |
| '3' | Turn Right |
| '4' | Turn Left |
| '5' | Get bottom IR sensor value |
| Any key | Stop motors |

## IR Control

| Command | Response |
| --- | --- |
| &uarr; | Accelerate Forward |
| &darr; | Accelerate Backwards |
| &rarr; | Turn Right |
| &larr; | Turn Left |
| `*` | Get bottom IR sensor value |
| Any key | Stop motors |




