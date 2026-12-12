# Raspberry Pi to Arduino | I²C LED prototype

SIT210 Task 8.1D · Python SMBus · Arduino Wire

The Raspberry Pi sends a one-byte command to a microcontroller at I²C address `0x08`. The receiver handles incoming bytes using a Wire callback.

| Component | Responsibility |
| --- | --- |
| [Python controller](i2c.py) | Read a console choice and send an on or off command |
| [Microcontroller sketch](i2c.ino) | Receive the command and change the LED output |

## Prototype status

The Python script defines `bus` but refers to `bus_` in the write calls. These references must match before testing. Check both commands against the receiver and confirm the LED changes state in each direction.
