## Assembly and testing

This section covers how I assemble and test different boards

Note: I am documenting my testing day of (or a few days) after I conducted the tests, so from here on it will be more of a log than anything. I apologize for the causal wording.

### Buzzer Board
I spread the solder paste onto the board and placed the parts where they are supposed to go according to the design, and used hot-air reflow to solder everything in place.

<p align="center"><img width="50%" alt="boards out of factory" src="https://github.com/user-attachments/assets/a6c05bde-4513-4d24-8a8e-98491a0361e0" /></p>
Image 17: unassembled buzzer boards

<p align="center"><img width="50%" alt="assembled buzzer board" src="https://github.com/user-attachments/assets/caaa8202-f1a3-4a8e-b1e6-37bbd19b7c1d" /></p>
Image 18: buzzer board after I soldered the components and pins on it

To test the functionality of the board, I used Analog Discovery 2's (AD2) `scope` and `source` functions to input 5V (output from the power distribution) and see if the output is 4kHz with the following connections:

V+ -> input

1+ -> output

GND -> GND

<p align="center"><img width="50%" alt="testing CKT" src="https://github.com/user-attachments/assets/713efbfe-24b1-4b67-a37b-c1df453ac9ab" /></p>
Image 19: how the board is tested with AD2, showing all connections in and out of the board

With this setup, the board can reach the desired frequency of 4kHz 

<p align="center"><img width="50%" alt="Oscillator LTC4990 test" src="https://github.com/user-attachments/assets/4b24ebe6-cbe6-4dbd-bd57-86c39df09559" /></p>
Image 20: test results in AD2's software, waveform, showing input = 5V (Ch1), oscillilating output at 4kHz (Ch2)

Knowing the oscillator can reach 4kHz, I proceeded to connect the output to the buzzer to test if it is compatible with the buzzer. The buzzer made a loud, high-pitched noise that annoyed me, so I know it works

I then connected the button in the middle to test the full buzzer system to see if it activates with a press of a button

https://github.com/user-attachments/assets/9203218f-8cd7-4593-b8c7-8493a15fe9b1

Video 1: me testing the buzzer system, showing the buzzer turns on when the button is pressed; the buzzer is facing down as it won't be as loud

### Power Distribution Board
Since there are many subsystems in the power distribution board, I decided to solder and test the board subsystem by subsystem, starting with the voltage regulator

I have completed soldering the board except for the crystal oscillator since it is too hard to put solder paste on; I will need to redesign that part of the board in the future

#### Voltage Regulator
Soldered the voltage regulator and its related components onto the board (took a few tries just because I haven't soldered QFN packages before, and they are hard to solder)

I used the wavegen function to simulate the battery discharging from ~4.2V to ~2.5V even though the 2.5V case should never happen with a BMS, but i want to make sure it will cutt off its regulation.

the results showed that it is able to regulate the voltage at 5V across all Vin untill 2.5V, which was expected. This test is successful.

the below image is the input and output waveform, C2 is the input, C1 is the output.

<p align="center"><img width="50%" alt="Voltage Regulator test" src="https://github.com/user-attachments/assets/e7bf9bfa-402f-4601-b4d4-b7930d3e7b80" />

#### Front LED driver

I first checked the polarities on the LED, then connected it to the board

Nothing is working, so I multi-metered and used the `scope` in AD2 for the pins on the LED2000 and found:
- LED+ and LED- pins are both outputting ~4.7V
- all the grounds (AGND & PWG GND) are ~4.6V
which leads me to think it's because my grounds are not connected to circuit ground. This is because when I was designing it, I didn't know what to do with the grounds, so I separated them from circuit ground

I soldered a 3.6Ω resistor to bridge the PCB GND to the PWR GND, and now LED+ is at ~4.8V while LED- is 0V. It should work in theory, but I don't have a power supply other than the AD2, so I cannot verify if it can deliver 2A.

#### Rear LED driver
Since the oscillator isn't connected, I manually used a jumper wire to connect 5V to the EN pin to enable the driver

I then made sure the LED polarities are correct and connected the LED to the respective pins and turned on the power supply from AD2, LED lit up, it works! :)

https://github.com/user-attachments/assets/d2f4da75-583c-456d-983e-1b7f2b622fab

Video 2: testing the rear led, it lights up after I turn on the power from AD2 

### BMS circuit testing
Since I used the same BMS circuit for my power distribution and charger board, I am only testing the circuit on the PD board

The plan: 
1. Use AD2 as my 'battery' (so that I don't blow up my actual Li-ion battery and have my landlord on my rear end)
2. Use the ammeter (in current mode) to connect Pack+ and GND with a series resistor (10Ω) to see if current is flowing
3. Change the voltage input setting on AD2 from <2.8V-4.2V and see if it shuts off (no ammeter reading) when it's lower than 2.8V

I tested the circuit according to my plan, but it was only conducting ~4 mA, which does not make sense with Vin = ~3.5 V and a 10Ω resistor (should be getting ~280 mA)

Next, I decided to test the common Drain pin across the two FETs. However, I don't have a test point there, so I scraped off the solder mask to test the drain pin. (Probing without a test point is a pain)

Verified D_out goes low when V_Batt+ < 2.8V, so the IC is working :)

New evening, new brain

I decided to check the FET.  V_drain = 1.1V when V_Batt+ = 2.5V

I then tried to test continuity between source (Batt-) and drain (PCB GND) with an ammeter;  it reads ~9 µA @ V_Batt+ = 2.5V (good news?) but = -0.3 μA @ V_Batt+ = 3.5 V (basically nothing... not good...)

Here is the question: does V_drain being at a different voltage than V_batt- prove its discontinuity, and why is I_SD -0.3 μA @ V_Batt+ = 3.5 V? 

Maybe my new evening brain isn't working that well... 

Answer to my previous question: No, it can just be a resistance; no clue why I_SD is so low.

I made an LTspice simulation around the FET just to make sure I'm not going crazy, and then I probed PCB GND and measured the current from a dummy load (100Ω)

<img width="50%" alt="BMS FET testingr" src="https://github.com/user-attachments/assets/9da83cfc-7411-4c98-9f7c-efebc3ae6a27" />

From the simulation, I know what I'm supposed to get, but I'm not getting any of the expected results from the same tests

## Test Results

| Test / Parameter      | Expected Results       | My Results            | Status |
|------------------------|------------------------|------------------------|----------------|
| Continuity from D to S    | non-zero current at V_Batt+ = 3.5V    | -0.3 μA   @ 3.5V           | not good|
| Voltage at PCB GND | 0 @ V_Batt+ > 2.7V / non-zero  @ V_Batt+ < 2.7V           | 1.1V  @ V_Batt+ < 2.7V               |  OK|
| BMS UVP cutoff    | 0 mA @  V_Batt+ < 2.7 V       | current didn't drop to 0 |  not good|

I'll call this unsuccessful and have to redesign (at least add more test points)

