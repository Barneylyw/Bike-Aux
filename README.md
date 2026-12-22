
# Bike Auxiliary System




To power a buzzer, head lights, and tail lights with one (or more) rechargeable Li-ion battery.
 
<p align="center"><img width="50%" alt="bike aux" src="https://github.com/user-attachments/assets/766c6112-1625-423f-9183-f2460c320e6b" /></p>
Diagram 1: Rough image visualization of how the system will behave
Where the buzzer will act as a bell which will be activated by a button. The head lights and tail lights will be activated with one switch.

--Overall design Considerations--
- as small as possible
- minimize the number of re-order PCBs due to non-design related issues
- ICs should be as cheap as possible

(All blue texts are links to component datasheet)

## Table of Contents

- [Project Status](sections/project-status.md)
- [Known Issues](sections/known-issues.md)
- [Buzzer Sub-system](sections/buzzer.md)
- [Headlight](sections/headlight.md)
  - [Headlight Board](sections/headlight.md#headlight-board)
- [Taillight](sections/taillight.md)
  - [Taillight Board](sections/taillight.md#taillight-board)
- [BMS (used in both Power Distribution Board and Charger Board)](sections/bms.md)
- [Power Distribution Board](sections/power-distribution.md)
  - [Voltage Regulator](sections/power-distribution.md#voltage-regulator)
  - [Front LED (Headlight) driver](sections/power-distribution.md#front-led-headlight-driver)
  - [1 Hz oscillator](sections/power-distribution.md#1-hz-oscillator)
  - [Rear LED (taillight) driver](sections/power-distribution.md#rear-led-taillight-driver)
  - [Board layout](sections/power-distribution.md#board-layout)
- [Charger Board](sections/charger.md)
- [PCB and parts](sections/pcb-and-parts.md)
- [Assembly and testing](sections/assembly-and-testing.md)
  - [Buzzer Board](sections/assembly-and-testing.md#buzzer-board)
  - [Power Distribution Board](sections/assembly-and-testing.md#power-distribution-board)
    - [Voltage Regulator](sections/assembly-and-testing.md#voltage-regulator)
    - [Front LED driver](sections/assembly-and-testing.md#front-led-driver)
    - [Rear LED driver](sections/assembly-and-testing.md#rear-led-driver)
  - [BMS circuit testing](sections/assembly-and-testing.md#bms-circuit-testing)
    - [Test Results](sections/assembly-and-testing.md#test-results)
- [Mechanical integration](sections/mechanical-integration.md)
  - [Buzzer subsystem](sections/mechanical-integration.md#buzzer-subsystem)
- [Current status](sections/current-status.md)
- [Changes for V2](sections/changes-for-v2.md)
