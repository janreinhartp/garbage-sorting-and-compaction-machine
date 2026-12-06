# Assumptions Register
## Garbage Sorting and Compaction Machine

Each assumption lists its risk and how it will be verified. Status: Open, Deferred, or Closed.

| ID | Assumption | Risk if wrong | Verification | Status |
|---|---|---|---|---|
| A-01 | The conveyor motor and drive are already chosen (v1.4 `04` section 4). | Timed positioning fails the Milestone 5 gate. | Nameplate and datasheet. Characterise stop repeatability. | Deferred (D-003) |
| A-02 | The carriage motor and reversing interface can be chosen with a hardware interlock. | Unsafe reversal or damage to the carriage. | BOM selection and interlock review in the risk assessment. | Open |
| A-03 | The N4D8B08 relay contacts can switch the valve and starter coils, or interposing relays will be added. | Coil overload or contact failure. | Contact rating from the vendor, and a bench test with the real loads. | Open |
| A-04 | The N4D8B08 holds its last output state when the Modbus link drops. | An energised output stays on after a comms fault. | Bench test in Milestone 2. Do not rely on the module to drop outputs. | Open |
| A-05 | The N4D8B08 power-up output state is safe. | Actuators move at power-up. | Bench test with the loads disconnected. | Open |
| A-06 | The N4D8B08 accepts function 0x10 writes on registers 0x0001 to 0x0008 as the datasheet says. | Outputs do not change, or change wrongly. | Bench test in Milestone 2. | Open |
| A-07 | The sensors can be NPN, or can be conditioned to suit the NPN inputs. | Sensors cannot drive the inputs. | Choose sensors and test them with the module. | Open |
| A-08 | The initial timeouts and settings in `README` section 8 are safe starting values. | Timeouts too short or too long. | Commissioning review. These are not validated operating limits. | Open |
| A-09 | Spring-return cylinders return reliably under the real load. | A jam or a stuck plunger. | Force calculation and a manual actuator test in Milestone 3. | Open |
| A-10 | Laser full sensors give enough margin for one more item after they trigger. | Overfilled bin. | Mounting trial in Milestone 8. | Open |
| A-11 | The compaction press force is enough for the hardest category that can be assigned. | Incomplete compaction or mechanical damage. | Mechanical calculation and commissioning review. | Open |
| A-12 | The press completes its stroke within the configured extend time (3 s) when only the retracted sensor is used. | Incomplete compaction goes undetected. | Commissioning comparison of records against the physical result. | Open |
| A-13 | The Raspberry Pi 4B can run the TFLite classifier within the timing budget. | Slow sorting cycle. | Benchmark in Milestone 6. | Open |
| A-14 | The classifier reaches 90% correct on a held-out test set for every label. | Wrong bin. | Milestone 6 evaluation report. | Open |
| A-15 | The image-retention limits (2048 MB and 30 days) are adequate for the SD card. | Disk full. | Disk monitoring in Milestone 1. | Open |
| A-16 | Power supplies and protective earth are available and suitable. | Equipment or personnel hazard. | Electrical design in `04` section 9 and commissioning. | Open |
