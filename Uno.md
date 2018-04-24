# NOMAD Uno

Welcome to the Firmware Wiki. This wiki contains the application structure and the interface used to control the current NOMAD hardware.

## Sturcture

The firmware program runs once power is supplied to the chip. The program is written across four files
1. `nomad-uno` - The entry point
2. `nomad-motion` - The functions for moving the connected motoes
3. `nomad-comms` - The functions for reading and writing commands to the program (API)
4. `nomad-sensors` - The functions for the attached sensor modules.

## Application Interface
### Serial control table

| Command | Response |
| --- | --- |
| `A` | Stop motors |
| `B` | Accelerate Forward |
| `C` | Accelerate Backwards |
| `D` | Turn Right |
| `E` | Turn Left |
| `F` | Get all sensor values |

### Communincation Protocol

Each command is sent as a string of command followed by a newline character. After which it is ended with a `~`.

#### Example 

```text
NOMAD Uno v2.0.0
~
> A\n
Asserted
~
```




