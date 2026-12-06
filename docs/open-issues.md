# Open Issues Register
## Garbage Sorting and Compaction Machine

Ranked by risk. Update the status as evidence arrives.

| ID | Risk | Issue | Evidence required | Status |
|---|---|---|---|---|
| OI-01 | High | Safety architecture not designed: no safety relay, E-stop circuit, or guard design chosen. | Machine risk assessment; safety circuit schematic | Open |
| OI-02 | High | Carriage motor and reversing starter not selected. Forward and reverse need a hardware interlock. | Motor nameplate; starter datasheet; interlock schematic | Open |
| OI-03 | High | N4D8B08 not bench-verified: supply voltage, contact ratings, power-up state, comms-loss behaviour, function 0x10. | Vendor manual; bench test record | Open |
| OI-04 | High | Conveyor drive not characterised. Milestone 5 and automatic sorting are blocked. | Drive nameplate and datasheet; repeatability test record | Deferred (D-003) |
| OI-05 | Medium | Cylinder bore, stroke, force, and mounting not selected. Valve models and coil voltages not selected. | Mechanical drawing; valve datasheets | Open |
| OI-06 | Medium | Sensor models and NPN or PNP type not selected. | Sensor datasheets | Open |
| OI-07 | Medium | Laser full sensor model not selected. Mounting margin not confirmed. | Sensor datasheet; mounting trial | Open |
| OI-08 | Medium | Compactor motor nameplate and lead-screw travel not confirmed. Four carriage position sensors not located. | Mechanical drawing; motor nameplate | Open |
| OI-09 | Medium | Compaction force limit not calculated. | Mechanical calculation | Open |
| OI-10 | Medium | Slave IDs for modules A and B not set. | Wiring record; DIP switch setting | Open (D-006) |
| OI-11 | Medium | Webcam model and lighting not selected. | Webcam datasheet; lighting plan | Open |
| OI-12 | Medium | Classifier performance on the Pi not benchmarked. | Milestone 6 benchmark | Open |
| OI-13 | Low | Pressure monitoring: none in v1.4. The recovered plan asked for it. Owner to confirm. | Owner decision | Open |
| OI-14 | Low | Press extension is not sensed. Accepted risk in v1.4. Review in commissioning. | Commissioning comparison | Accepted risk (D-011) |
| OI-15 | Low | Acceptance criteria not approved by the owner. | Owner approval | Open |
| OI-16 | Low | Raspberry Pi OS 64-bit compatibility with `tflite-runtime` not tested. | Install test on the Pi | Open |
| OI-17 | Low | Unread OneDrive file `Documents/Code for Garbage Sepparator.txt`. It may hold older code. | Owner to copy the file | Open |
| OI-18 | Closed | Documents labelled "Final" while the BOM was open. | Status updated to "Design baseline (BOM open)" | Closed |
| OI-19 | Closed | Classifier choice: YOLO and NCNN in the recovered plan versus TFLite in v1.4. | Owner chose v1.4 (D-001) | Closed |
| OI-20 | Closed | I/O module choice: "16-channel module" in the README. | Two N4D8B08 selected (D-004) | Closed |
