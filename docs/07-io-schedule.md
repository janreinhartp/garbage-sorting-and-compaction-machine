# 07 - I/O Schedule
## Garbage Sorting and Compaction Machine

**Document ID:** IO-001
**Version:** 0.1
**Status:** Proposal. Mapping approved by the owner (2026-12-06). Slave IDs TBD until wiring. Not verified on hardware.

## 1. Scope

This schedule maps the v1.4 digital inputs (DI-01 to DI-15) and digital outputs (DO-01 to DO-13) onto two N4D8B08 RS485 Modbus RTU modules. Signal definitions come from `04-hardware-design.md` sections 7 and 8. Hardwired signals (air pressure, E-stop, guards, drive healthy, motor overload) are not on this schedule.

## 2. Modules

| Module | Role | Slave ID | Source of slave ID |
|---|---|---|---|
| A | Outputs DO-01 to DO-08, inputs DI-01 to DI-08 | TBD (proposed 0x01) | DIP switches A0 to A5 at install |
| B | Outputs DO-09 to DO-13, inputs DI-09 to DI-15 | TBD (proposed 0x02) | DIP switches A0 to A5 at install |

- Slave IDs are set by DIP switches on the module. Record the final setting here after wiring.
- The firmware reads each slave ID from configuration (`io.modules.<name>.slave_id`). Do not hardcode an ID.
- The module has no documented way to read back its own slave ID. Confirm each ID by a bench read with only one module on the bus.
- Serial: 9600 8N1 (factory default, datasheet p1). Confirm before use.

## 3. Digital Inputs

Input registers: `0x0081` to `0x0088`, read with function 0x03. `0x0001` = on.

| Tag | Description | Module | Channel | Register | Normal state | Notes |
|---|---|---|---|---|---|---|
| DI-01 | Item present (camera station) | A | 1 | 0x0081 | Off, on when item present | Conveyor timing reference |
| DI-02 | Bin 1 full | A | 2 | 0x0082 | Off, on when full | Laser sensor |
| DI-03 | Bin 2 full | A | 3 | 0x0083 | Off, on when full | Laser sensor |
| DI-04 | Bin 3 full | A | 4 | 0x0084 | Off, on when full | Laser sensor |
| DI-05 | Carriage Home | A | 5 | 0x0085 | Per sensor type | Magnetic sensor |
| DI-06 | Carriage Bin 1 | A | 6 | 0x0086 | Per sensor type | Magnetic sensor |
| DI-07 | Carriage Bin 2 | A | 7 | 0x0087 | Per sensor type | Magnetic sensor |
| DI-08 | Carriage Bin 3 | A | 8 | 0x0088 | Per sensor type | Magnetic sensor |
| DI-09 | Press retracted | B | 1 | 0x0081 | Per sensor type | Critical feedback |
| DI-10 | Bin 1 plunger home | B | 2 | 0x0082 | Per sensor type | Return feedback |
| DI-11 | Bin 2 plunger home | B | 3 | 0x0083 | Per sensor type | Return feedback |
| DI-12 | Bin 3 plunger home | B | 4 | 0x0084 | Per sensor type | Return feedback |
| DI-13 | Bin 1 ejector home | B | 5 | 0x0085 | Per sensor type | Return and service feedback |
| DI-14 | Bin 2 ejector home | B | 6 | 0x0086 | Per sensor type | Return and service feedback |
| DI-15 | Bin 3 ejector home | B | 7 | 0x0087 | Per sensor type | Return and service feedback |

Module A inputs 1 to 8 are all used. Module B has input channel 8 spare.

Sensor type (NPN or PNP) and polarity are not yet selected. The N4D8B08 inputs are NPN. "Per sensor type" means the normal state is fixed after the sensor is chosen and tested.

## 4. Digital Outputs

Output registers: `0x0001` to `0x0008`, written with function 0x06 (channel command, datasheet p2). Module B outputs 1 to 5 use the same register numbers on its own slave ID.

| Tag | Description | Module | Channel | Register | Safe state (intended) | Notes |
|---|---|---|---|---|---|---|
| DO-01 | Bin 1 sorting valve | A | 1 | 0x0001 | De-energised | Extends Bin 1 plunger (spring return) |
| DO-02 | Bin 2 sorting valve | A | 2 | 0x0002 | De-energised | Extends Bin 2 plunger |
| DO-03 | Bin 3 sorting valve | A | 3 | 0x0003 | De-energised | Extends Bin 3 plunger |
| DO-04 | Press valve | A | 4 | 0x0004 | De-energised | Extends press |
| DO-05 | Bin 1 ejector valve | A | 5 | 0x0005 | De-energised | Extends Bin 1 ejector |
| DO-06 | Bin 2 ejector valve | A | 6 | 0x0006 | De-energised | Extends Bin 2 ejector |
| DO-07 | Bin 3 ejector valve | A | 7 | 0x0007 | De-energised | Extends Bin 3 ejector |
| DO-08 | Conveyor run | A | 8 | 0x0008 | Off (stopped) | Command to motor starter or drive |
| DO-09 | Carriage forward | B | 1 | 0x0001 | Off | Must be interlocked in hardware with DO-10 |
| DO-10 | Carriage reverse | B | 2 | 0x0002 | Off | Must be interlocked in hardware with DO-09 |
| DO-11 | Alarm lamp | B | 3 | 0x0003 | Per indication design | Fault indication |
| DO-12 | Buzzer | B | 4 | 0x0004 | Off | Audible alarm |
| DO-13 | Ready lamp | B | 5 | 0x0005 | Off | Machine ready |

Module B outputs 6 to 8 are spare.

Rules for the outputs:

- A relay output is not a safety function. Carriage direction, press motion, and conveyor motion must be blocked by hardware interlocks that do not depend on Modbus (`04` section 5.2 and section 11).
- The module's power-up output state is not documented. Verify it on the bench before any valve or motor is connected.
- The module's behaviour when the link drops is not documented. Treat the outputs as holding their last state. The firmware must not rely on the module to drop them.
- Use only function 0x06 for channel commands and function 0x10 on registers 0x0001 to 0x0008 (datasheet p1 and p2). Do not use function 0x0F. The fish-shredder firmware uses 0x0F, and that is not a basis for this project.
- Before wiring the buttons, set the input-to-output relationship (register 0x00FD) to unrelated (0x0000). The factory default is self-locking.

## 5. Unverified Items

- Supply voltage and current draw of each module.
- Relay contact ratings, contact type (NO or NC for each channel), and coil ratings of the loads they drive.
- Power-up output state.
- Behaviour on loss of communication, including any timeout or fail-safe state.
- Relay response time.
- Whether the module accepts 0x10 writes as the datasheet says (bench test).
- Mapping of "Open" and "Close" commands to the physical contact state (bench test with a meter).
- Input voltage threshold of the NPN inputs.

## 6. Bench Checks Before Connection

Follow `Knowledge/Components/N4D8B08-rs485-io-module.md` section "Bench checks before the machine is connected". Record results in this document, not as datasheet facts.
