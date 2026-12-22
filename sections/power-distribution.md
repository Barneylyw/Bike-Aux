### Power Distribution Board
This might be the most complex system in this project... many things can (and probably will) go wrong here...
<p align="center"><img width="50%" alt="PDB" src="https://github.com/user-attachments/assets/2775d804-fbe9-40b7-a745-857b54bb4ca7" /></p>
Image 7: rough visualization of what the power distribution board consists of, blue arrows indicates power input/output ports

#### Voltage Regulator
Thr original idea is to use an LDO as it is the simplist, but since the li-ion battery doesn't have constant voltage, it can only regulate when the V_batt is high enough, so I decided to use a switching regulator

Voltage regulator requirement:
- be able to supply 5V with 4A max
I input my requirements into TI's Webench tool and it returned TPS61089 with this configuration is able to reach 5V 4A max
<p align="center"><img width="50%" alt="TPS61089RNRR 5V4A" src="https://github.com/user-attachments/assets/eb53ff0f-be8e-4a7d-8cbf-de164c09f408" /></p>
Image 8: how TPS61089 should be configured according to Webench

I then copied it to my schematic document in Altium
<p align="center"><img width="50%" alt="VR in Altium" src="https://github.com/user-attachments/assets/88727eeb-1d1d-4f12-ae2c-954ea3767128" />
</p>
image 9: my schematic of TPS61089 without some of the input capacitors

#### Front LED (Headlight) driver
Front LED driver requirements:
- be able to supply 2A, 3.5V(V_fled)
- easy to use
[LED2000](https://www.st.com/content/ccc/resource/technical/document/datasheet/0f/92/f3/d6/fb/2e/49/ef/DM00060040.pdf/files/DM00060040.pdf/jcr:content/translations/en.DM00060040.pdf) is able to supply 2A and 3.5V with this configuration according ST's eDesignSuite, so I copied it to my schematic document in Altium
<p align="center"><img width="50%" alt="Front driver config according to ST" src="https://github.com/user-attachments/assets/99b18fa2-6722-4579-9160-2bd0162dc3ef" /></p>
Image 10: how LED2000 should be configured according to eDesignSuite
<p align="center"><img width="50%" alt="Front driver in Altium" src="https://github.com/user-attachments/assets/f54594e3-7554-4be3-9c47-6388247863ac" /></p>
image 11: my schematic of LED2000

#### 1 Hz oscillator
The original plan was to either use a 555timer or dividing a crystal signal, but then i found the [SIT1534AC-J5-DCC-00.001E](https://www.digikey.ca/en/products/detail/sitime/SIT1534AC-J5-DCC-00-001E/7793956) can produce a 1 Hz signal, so I opted for the easy solution as this is not the focus of this project and I don't need the timer to be 100% accurate, just ~1 Hz

The footprint I downloaded from Ultra Librarian doesn't specificify which pin is which while the symbol does, so I guessed the layout, so it might not work as intended(i.e. the taillight won't blink)

I have since realized that it is a crystal oscillator, which is an absolute overkill. I might go for the 555timer solution since I still don't know what the pin layout is

#### Rear LED (taillight) driver
Rear LED driver requirements:
- able to supply >250mA
- consist of an enable pin
- 5V input
- easy to use


I was debating between [NCP3066](https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/1149/NCP%2CNCV3066.pdf) and [Pam2804](https://www.diodes.com/assets/Datasheets/PAM2804.pdf)
<table>
  <tr>
    <th></th>
    <th>NCP3066</th>
    <th>PAM2804</th>
  </tr>
  <tr>
    <td>Max current supply</td>
    <td>1.5A</td>
    <td>1A</td>
  </tr>
  <tr>
    <td>External parts</td>
    <td>7</td>
    <td>4</td>
  </tr>
  <tr>
    <td>Input voltage</td>
    <td>0-42V</td>
    <td>2.5-6V</td>
  </tr>  
  <tr>
   <td>How to determine components</td>
   <td>9 equations</td>
   <td>I_led = 0.1/Rs</td>
  </tr>
</table>
Table 1: a table I made for myself to compare which one is the better option, both matches the requirements, but PAM2804 is easier to use, therefore PAM2804 is chosen as the rear led driver

To determine Rs, I used the provided equation : I_led = 0.25A = 0.1/Rs -> 0.4Ω and created the schematic accordingly
<p align="center"><img width="50%" alt="Rear LED driver in Altium" src="https://github.com/user-attachments/assets/dde34d7a-1c5f-4211-b2c2-166e8cd96fb7" /></p>
Image 12: schematic of the rear led driver with R9 = 0.4Ω to set the I_led = 0.25A

#### Board layout
requirements for TPS61089:
- Minimize length and area connected to SW pin
- Capacitors should be as close to their respectful pins as possible
- Vout path should be as short as possible
- Current carrying paths should be wider
requirements for LED2000:
- FB connections be far from high current paths
- FB -> R_sense path be as short as possible
- 2 GND plans connected at Cout (C6 in my schematic)
-  - Signal GND: AGND(Pin6), R3, C7
   - PWR GND: Cout(C6), Cin(C3), GND(Pin7), PWR GND(Pin2)
Personal requirements:
- section by section so that it's easier to separate parts
- test points (at Vin,Vout,CLK_out,I_fled,I_rled)
- raw 3.7V input port for testing
- smaller than 10cm x 5cm

to determine the trace width, I used the [digikey trace width calculator](https://www.digikey.ca/en/resources/conversion-calculators/conversion-calculator-pcb-trace-width) to determine the width at different traces while assuming 10C rise:
<table style="width:100%; border-collapse: collapse; border: 1px solid #ddd;">
  <tr style="background-color: #2196F3; color: white;">
    <th style="border: 1px solid #ddd; padding: 12px;">Input Current (A)</th>
    <th style="border: 1px solid #ddd; padding: 12px;">External Trace Width (mm)</th>
  </tr>
  <tr>
    <td style="border: 1px solid #ddd; padding: 12px;">6</td>
    <td style="border: 1px solid #ddd; padding: 12px;">3.55</td>
  </tr>
  <tr style="background-color: #f9f9f9;">
    <td style="border: 1px solid #ddd; padding: 12px;">4</td>
    <td style="border: 1px solid #ddd; padding: 12px;">2.03</td>
  </tr>
  <tr>
    <td style="border: 1px solid #ddd; padding: 12px;">2</td>
    <td style="border: 1px solid #ddd; padding: 12px;">0.78</td>
  </tr>
  <tr style="background-color: #f9f9f9;">
    <td style="border: 1px solid #ddd; padding: 12px;">0.25</td>
    <td style="border: 1px solid #ddd; padding: 12px;">0.0444</td>
  </tr>
</table>
table 2: how wide should the trace be depending on the current with temperature rise = 10C, only external width matter since I am only designing a 2 layer PCB
<p align="center"><img width="50%" alt="PDB" src="https://github.com/user-attachments/assets/a84dc339-ae24-42e3-88dc-4307fb76ea9f" /></p>
image 13: final design of the PDB with all the design requirements followed as closely as possible. includes 1 input port, 3 output port, 1 test input port, mounting holes, and words to indicate what is what.

Since the LED 2000 requires an AGND and PWG GND, but I don't know how they should be connected to the rest of the grounds, I separated them from circuit ground, which might be a bad design decision...

