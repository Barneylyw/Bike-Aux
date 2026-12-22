### BMS (used in both Power Distribution Board and Charger Board)
BMS requirements:
- OVP: 4.2V
- UVP: 2.8V


[BQ297xx](https://www.ti.com/lit/ds/symlink/bq2972.pdf) family is chosen for its small BOM size and low shutdown current, I chose BQ29737 because it is the closest one that matches my requirements
following their design procedure with max load discharge current = 5A (headroom from 4A) 20mΩ is needed across both FET and V_gs=3.5, so CSD16406Q3 is likely going to work as the charging and discharging FETs

following the Typical Application from the datasheet, I created the schematic for BMS
<p align="center"><img width="50%" alt="image" src="https://github.com/user-attachments/assets/f174c445-50bc-4645-91af-d2046e05c874" /></p>
Image 6: schematic of BMS system with BQ29737DSER as the BMS IC and CSD16406Q3 as the external charging and discharging FETs as the typical application have instructed

